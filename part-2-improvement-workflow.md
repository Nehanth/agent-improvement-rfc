---
start_date: 2026-07-28
mlflow_issue:
rfc_pr:
---

# Agent Improvement Workflow

# Summary

Part 1 gives MLflow the ability to send a signal when an agent degrades. This RFC proposes what acts on that signal: an **Improve** tab in the experiment UI where the user connects the agent's repository, reads a diagnosis of what went wrong and where in the code it points, and approves a fix that arrives as a pull request.

The fix is written by a coding agent, not by MLflow itself. MLflow bundles [OpenCode](https://github.com/sst/opencode), an open-source coding agent, as the default harness so the workflow works out of the box — and the harness is pluggable, so teams that already use Claude Code, Codex, or their own tooling can point the workflow at that instead. Inference always runs on the user's own model access, through an AI Gateway endpoint or their provider keys. MLflow never runs managed inference for fixes, and nothing merges without a human review.

The building blocks are things MLflow already has: [automatic issue detection](https://mlflow.org/docs/latest/genai/eval-monitor/ai-insights/detect-issues/) produces the diagnoses, Part 1's events provide the trigger, the job executor framework (RFC-0002) provides the execution model, the prompt registry and `optimize_prompts()` cover prompt fixes, and evaluation datasets turn fixed failures into regression tests.

# Basic example

```python
import mlflow

# One-time setup: connect the agent's repository to the experiment
mlflow.genai.connect_repo(
    experiment_id="12345",
    repo_url="https://github.com/acme/support-agent",
    token_secret="github-pat",   # stored via MLflow secret handling
)

# Suggestions come from automatic issue detection, which the workflow
# runs when Part 1's events fire; list the open ones and apply one
suggestions = mlflow.genai.list_improvements(experiment_id="12345", status="open")
job = mlflow.genai.apply_improvement(
    suggestion_id=suggestions[0].id,
    harness="opencode",          # the bundled default; any configured harness works
)
print(job.pr_url)                # pull request opened by the coding agent
```

In the UI, the same flow is the Improve tab: a queue of diagnoses sorted by severity, each expanding to show the affected traces and the target file, with an **Apply fix** button that shows what will happen before anything runs.

## Motivation

### The problem

When MLflow detects a problem today, the user is on their own for everything that follows. Issue detection can report "tool call failures in `search_documents`, 14 traces affected, severity high" — and then the user must find the cause in their code, write the fix, remember to test against the traces that failed, and hope the same regression does not return silently. Every step is manual, and none of the context MLflow holds (the traces, the issue, the root-cause summary) travels with the user into their editor.

The industry is converging on closing this loop. LangSmith Engine diagnoses issues against connected source code and proposes fixes as pull requests, but it is closed source, runs only on LangChain-managed inference, and is metered per scan. Other competitors ship "self-healing" loops that feed the customer's own coding agent over MCP. No open-source platform ships this end to end. MLflow has nearly every piece already and can be first.

### Who benefits

- **Teams running agents in production** go from "issue detected" to "PR open for review" in minutes, with the evidence attached.
- **Small teams without platform engineers** get a working fix loop with zero harness setup, because a default is bundled.
- **Teams with an existing coding-agent workflow** keep it: the harness is a pluggable slot, not a prescription.

### Out of scope

- Auto-merging. Every fix ends as a pull request that a human reviews.
- Managed inference. MLflow never proxies fix generation through its own model access.
- CI/CD beyond the pull request: deployment, rollback, and release management stay with the team's existing tooling.
- New detection capabilities. This RFC consumes issue detection and the Part 1 events; it does not extend them.

## Detailed design

### The Improve tab

A new tab in the experiment view with three areas:

- **Connection.** Repository URL, platform, and token (stored through MLflow's existing secret handling), plus the harness configuration and an optional detection schedule. Shows connection state and the configured harness.
- **Queue.** Open diagnoses sorted by severity, each showing the issue title, affected trace count, first-seen time, and the file or prompt it points at. Expanding one shows the full diagnosis, links to the traces, and the actions: **Apply fix**, **Copy prompt** (a ready-made prompt for the user's own coding agent, for teams that prefer to drive the fix themselves), and **Dismiss**.
- **History.** Applied and dismissed diagnoses, each linking to its pull request and showing whether the PR is open, merged, or closed.

### Where diagnoses come from

A diagnosis is an issue that has been pinned to code. Once a repository is connected, the pipeline runs without anyone pressing a button:

1. **A trigger fires.** Part 1's events start the pipeline — a threshold breach, a burst of `trace.errored`, or `trace_issue.created` from a detection run someone started. The user can also trigger it manually from the tab, or set a schedule in the Improve tab — an interval or cron expression of their choosing (hourly, nightly, whatever fits their traffic) — so detection runs periodically over the traces that arrived since the last run, whether or not any event fired. Scheduled runs execute through the same job framework as everything else.
2. **The workflow runs issue detection itself.** [Automatic issue detection](https://mlflow.org/docs/latest/genai/eval-monitor/ai-insights/detect-issues/) today is started from a button in the UI, but the button just calls a server endpoint that runs detection as a job — so the workflow invokes the same run programmatically, scoped to the traces implicated by the trigger. A threshold breach runs detection over the recent low-scoring traces; an error burst runs it over the failing ones. The existing five-stage pipeline does what it already does — categorize, cluster, summarize root cause — and this RFC adds nothing to it. Because detection runs cost judge inference, automatic runs are bounded: scoped to the triggering traces, rate-limited per experiment, and subject to the same cooldown thinking as Part 1's events. (This depends on the issue endpoints being stabilized — they exist today as internal UI APIs.)
3. **The finding is resolved against the repository.** An analysis job clones the connected repo and locates what the issue points at: the file containing a failing tool's configuration, the prompt whose content the traces contradict, the dependency named in an error message. The output is a `Diagnosis`:

```python
@dataclass
class Diagnosis:
    id: str
    experiment_id: str
    issue_id: str              # the issue detection finding this came from
    severity: str              # inherited from the issue
    title: str
    summary: str               # what broke, when it started, how many traces
    target: str                # "code" | "prompt"
    target_ref: str            # file path, or prompt registry URI
    trace_ids: list[str]
    status: str                # open | applied | dismissed
    pr_url: str | None
```

Nothing has touched the repository at this point beyond a read. No agent has run and no branch exists until the user applies the fix.

### Applying a fix: the coding harness

When the user applies a diagnosis, a fix job runs through the job executor framework ([RFC-0002](https://github.com/mlflow/rfcs/blob/main/rfcs/0002-job-executor-plugins/0002-job-executor-plugins.md)). The job clones the repository into an isolated workspace, runs the configured harness, and opens the pull request from whatever the harness changed.

The harness contract is deliberately small. The harness is invoked in the workspace with the diagnosis as structured input, edits files, and exits:

```
cwd:    /workspace/repo          # already cloned, checked out on branch mlflow-improve/{diagnosis-id}
input:  /workspace/diagnosis.json
env:    MLFLOW_GATEWAY_URI       # model access for LLM-based harnesses, pointing at
                                 # the user's AI Gateway endpoint — never MLflow-managed inference
exit:   0 = fix applied (modified files are committed and pushed by MLflow, not the harness)
        nonzero = failure; stderr is recorded on the fix job and shown in the tab
```

```json
// /workspace/diagnosis.json
{
    "diagnosis": {
        "id": "diag-7f3a",
        "title": "Model identifier 'gpt-4o-mini' is deprecated",
        "summary": "All requests failing since 02:14 UTC. 20 consecutive traces show the same error.",
        "severity": "high",
        "target": "code",
        "target_ref": "agent/config.py"
    },
    "traces": [
        {"trace_id": "tr-abc123", "error": "The model 'gpt-4o-mini' does not exist", "excerpt": "..."}
    ]
}
```

The harness never touches git or the platform API: it edits files and exits, and MLflow handles the branch, the commit, the push, and the pull request. That keeps write credentials out of the harness process entirely — the only secret a harness sees is its own model access.

**The bundled default is OpenCode.** OpenCode is an MIT-licensed, open-source coding agent that works with any model provider — both properties are what make it bundleable. The permissive license means MLflow can ship the integration without licensing friction, and the provider-agnostic design means model access comes from the user — an AI Gateway endpoint or their own provider key, the same way judges are configured for automatic evaluations. A team that has configured nothing beyond the repo connection and a Gateway endpoint gets a working fix loop.

**The harness is a slot, not a commitment.** The configuration accepts any command that fulfills the contract:

| Harness | How it runs |
|---|---|
| OpenCode (bundled) | Ships with MLflow; model access via Gateway endpoint or provider key |
| Claude Code | Non-interactive invocation; also reachable interactively through the [MLflow Assistant](https://mlflow.org/docs/latest/genai/getting-started/try-assistant/), which supports it today |
| Codex, Gemini CLI, others | Same contract; the Assistant lists these integrations as in progress |
| Custom script | For mechanical fixes (bump a version, change a config value) — no model calls at all |

Where the fix job executes follows RFC-0002: the local executor initially, and the [Docker and Kubernetes executors](https://github.com/mlflow/rfcs/pull/3) once they land — which is also the right isolation boundary for running a coding agent server-side. Until remote executors are available, fix jobs can also be run developer-side through the Assistant, which is how the workflow operates against today's beta.

### Everything runs on the job framework

The workflow adds no execution machinery of its own. Every moving piece is a job under [RFC-0002](https://github.com/mlflow/rfcs/blob/main/rfcs/0002-job-executor-plugins/0002-job-executor-plugins.md): the scheduled detection runs, the analysis that pins issues to code, and the fix jobs that run the harness. Piggybacking on that framework buys, for free, everything this workflow would otherwise have to build — routing to an execution backend, lifecycle tracking, retries on transient failures, recovery after a server restart, and, once the [Docker and Kubernetes executors](https://github.com/mlflow/rfcs/pull/3) land, isolation. Isolation matters most for the fix job: running a coding agent like OpenCode means executing model-directed changes in a workspace that holds a repository checkout, which is exactly the kind of workload those remote executors exist to contain. The workflow inherits each executor as it ships instead of building its own runners.

Sketched in RFC-0002's terms, the workflow contributes three job definitions:

```python
from mlflow.server.jobs import job

@job(name="improvement_detection", max_workers=2)
def run_detection(experiment_id: str, trace_ids: list[str], categories: list[str]):
    """Invoke automatic issue detection over the implicated traces."""

@job(name="improvement_analysis", max_workers=2)
def run_analysis(experiment_id: str, issue_id: str):
    """Clone the connected repo read-only and pin the issue to code; writes a Diagnosis."""

@job(name="improvement_fix", exclusive=True, resource_requests={"isolation": "preferred"})
def run_fix(diagnosis_id: str, harness: str):
    """Run the harness in a workspace; on success MLflow commits, pushes, and opens the PR."""
```

`improvement_fix` is marked exclusive so two fix jobs never race on the same repository, and it declares a preference for isolated executors — required once server-side execution is enabled by default, preferred during the opt-in period.

### The pull request

The fix job pushes a branch named `mlflow-improve/{diagnosis-id}` and opens a pull request whose body is generated from the diagnosis: what was detected, what the change does, and links to every affected trace so the reviewer can verify the evidence without leaving the PR. PR state is synced back by polling the platform API; a merged PR resolves the underlying issue in MLflow, a closed PR reopens the diagnosis. GitHub is the initial platform, behind a small interface so GitLab and Bitbucket can follow.

The loop does not have to end when the PR opens. If the team opts in, the workflow also monitors the pull request for review feedback: when a reviewer requests changes or leaves comments, the harness is re-invoked with the original diagnosis plus the review comments, and it pushes a follow-up commit to the same branch. Rounds are capped so an unsatisfiable review does not turn into an inference loop, and merging remains a human decision throughout — the agent responds to review, it never concludes it. Review monitoring is also the strongest argument for accepting inbound platform webhooks instead of polling (open question 3).

### Prompt fixes take a shortcut

When the diagnosis targets a prompt rather than code (`target: "prompt"`), the workflow uses machinery that already ships instead of a coding agent. The low-scoring traces become the evaluation set for [`optimize_prompts()`](https://mlflow.org/docs/latest/genai/prompt-registry/optimize-prompts/), which rewrites the prompt against those evals and registers the improved version in the prompt registry, with before-and-after scores shown in the diagnosis. If the agent loads its prompt from the registry, shipping the fix is an alias update and rollback is the same pointer moved back. If the prompt lives in the source tree, the new version goes through the coding harness as a normal pull request.

The same shortcut extends beyond prompts as the registries land. A skill is, like a prompt, mostly instructions as text — so a diagnosis rooted in a skill's instructions can become a new skill version registered through the Skill Registry, evaluated against the failing traces the same way, and rolled out or rolled back through the registry's own versioning. Agent definitions in bundles follow the same pattern. Anything that is registered, versioned text can be fixed through its registry rather than through a pull request, and the coding harness is reserved for what actually is code.

### The failure becomes a test

When a fix is applied, the traces that exposed the failure are added to an evaluation dataset — [`merge_records()`](https://mlflow.org/docs/latest/genai/datasets/) accepts traces directly — so the failure joins the regression suite. A fix that later regresses shows up in evaluation, not in production.

### Closing the loop through the registries

A production agent is really several components: its own code, the MCP servers it calls, the skills it loads. An issue seen in a trace can originate in any of them, and today the user has to know which one — the repository connection points at a single repo.

MLflow's governance work is building the metadata that removes that limitation. The [MCP Registry (RFC-0004)](https://github.com/mlflow/rfcs/blob/main/rfcs/0004-mcp-registry/0004-mcp-registry.md) makes MCP server definitions versioned, first-class objects; the [Skill Registry (PR #26)](https://github.com/mlflow/rfcs/pull/26) and [Extended Skill Bundles (PR #27)](https://github.com/mlflow/rfcs/pull/27) do the same for skills and for bundles that include agents, hooks, and MCP references. As an agent registry emerges from that line of work, MLflow will know an agent's full composition and where each component's source lives.

With that in place, this workflow stops asking where the code is and starts answering it — and its fixes become registry updates, not just pull requests. A tool call failing inside a specific MCP server produces a fix against that server's source and an updated definition in the MCP Registry. An issue rooted in a skill's instructions produces a new skill version, registered through the Skill Registry's own versioning — which propagates the fix to every agent that uses the skill, with the registry's review and rollback semantics rather than ad-hoc edits. The diagnosis names the component and version, and the fix lands where the component actually lives. None of this blocks the current design: the workflow starts with one connected repository and gains this precision as each registry ships.

### API surface

```python
mlflow.genai.connect_repo(experiment_id, repo_url, token_secret, platform="github")
mlflow.genai.disconnect_repo(experiment_id)
mlflow.genai.list_improvements(experiment_id, status=None, severity=None)
mlflow.genai.get_improvement(diagnosis_id)
mlflow.genai.apply_improvement(diagnosis_id, harness=None)   # None = configured default
mlflow.genai.dismiss_improvement(diagnosis_id)
```

REST endpoints mirror the SDK one-to-one:

```
POST   /api/3.0/mlflow/experiments/{id}/improvements/connect-repo
DELETE /api/3.0/mlflow/experiments/{id}/improvements/connect-repo
GET    /api/3.0/mlflow/experiments/{id}/improvements
GET    /api/3.0/mlflow/improvements/{diagnosis_id}
POST   /api/3.0/mlflow/improvements/{diagnosis_id}/apply
POST   /api/3.0/mlflow/improvements/{diagnosis_id}/dismiss
```

The exact shapes are expected to move during review; the surface is intentionally small, and the trigger wiring is internal — the workflow hooks the same emission points that deliver Part 1's webhooks, so no HTTP round trip through a user-configured webhook is involved.

## Drawbacks

Bundling OpenCode means MLflow takes on an integration with a fast-moving external project. The harness contract keeps the coupling thin — MLflow invokes a command, it does not embed the agent's internals — but version drift and breakage are real maintenance costs that land on MLflow.

Running a coding agent server-side is a security commitment. It executes model-directed code changes in a workspace holding a repository checkout and a write-capable token. The RFC-0002 isolation executors are the mitigation, and they are not merged yet; until they are, server-side fix execution should not be enabled by default.

Repository write tokens are a new class of secret for MLflow to hold, sharper than anything the tracking server stores today. Scoping guidance (fine-grained tokens limited to the connected repo) belongs in the documentation, and token handling deserves its own review pass.

Fixes cost model inference, and a bad diagnosis costs it for nothing. The preview step and per-diagnosis approval keep spend user-initiated, but cost estimation before applying a fix is an open problem.

This is the largest expansion of MLflow's surface in this proposal pair: a new tab, new entities, new APIs, and a bundled external tool. Users who only want observability should be able to ignore it entirely — the feature is flagged off by default.

# Alternatives

### 1. No bundled harness — bring your own only

The earlier draft of this proposal. Cleaner for MLflow, but the out-of-box experience is an empty slot: a team that has not already adopted a coding agent gets a workflow that does nothing until they go choose one. Bundling an open-source default with pluggable override serves both audiences. Rejected in favor of bundling.

### 2. Hand the user a prompt instead of running the fix

The diagnosis could simply generate a ready-made prompt — the issue, the trace evidence, the target file — for the user to paste into whatever coding agent they use, or to open through the Assistant, which already reaches traces over the MCP server. This works today and costs almost nothing to build, which is why the workflow includes it: every diagnosis exposes a **Copy prompt** action alongside **Apply fix**. As the whole story, though, it falls short — nothing happens unless a person sits down and asks, and the point of the workflow is that the loop runs from the production signal. Kept as a feature and as the near-term operating mode while server-side execution matures, not as the end state.

# Adoption strategy

Everything ships behind a feature flag, in stages that each stand alone:

1. **Diagnoses only.** The Improve tab, repo connection, and the analysis pipeline — read-only. Users see what would be fixed and where. No harness, no writes.
2. **Prompt fixes.** The `optimize_prompts()` path, since it uses machinery that already ships.
3. **Developer-initiated code fixes.** Apply a diagnosis through the Assistant on the developer's machine.
4. **Server-side fixes with the bundled harness.** Enabled once the RFC-0002 remote executors provide isolation.

Dependencies, stated plainly: Part 1's events (trigger), stabilizing the issue endpoints that exist today as internal UI APIs (input), Assistant remote-server support (stage 3 against a remote deployment), and the remote executors (stage 4).

# Open questions

1. Should the harness contract be formally specified (input schema, exit codes, capability declaration), or stay a documented convention until a second harness integration forces the question?
2. How should fix cost be estimated and shown before the user applies a diagnosis?
3. PR state sync: is polling enough, or should MLflow accept inbound platform webhooks for lower latency?
4. Diagnosis deduplication: the same underlying problem can be re-detected across analysis runs. Issue detection's clustering helps, but the mapping from recurring issues to a single open diagnosis needs a rule.
5. Which OpenCode version does MLflow pin, and what is the upgrade policy for a bundled external tool?
# Appendix: the loop in one diagram

```mermaid
flowchart TD
    A[Agent serving traffic] -->|logs traces| T[Traces in MLflow]

    T --> AE[Automatic evaluations<br/>LLM judges score sampled traces]
    AE -->|score saved, rule trips| E1[Event: threshold breached]
    T -->|run failed| E2[Event: trace errored]

    E1 --> TRG{Trigger}
    E2 --> TRG
    SCH[User-set schedule or cron] --> TRG
    MAN[Manual: Analyze in Improve tab] --> TRG

    E1 -.-> WH[Part 1 webhooks:<br/>Slack, PagerDuty, CI]
    E2 -.-> WH

    TRG --> ID[Issue detection run<br/>existing pipeline, as a job]
    ID -->|new issues| AN[Analysis job:<br/>pin issue to connected repo]
    AN --> DG[Diagnosis in the Improve tab]

    DG -->|Apply fix| FX[Fix job in isolated executor<br/>harness: OpenCode by default]
    DG -->|Copy prompt| OWN[User drives their own coding agent]

    FX -->|harness edits files,<br/>MLflow commits and pushes| PR[Pull request with trace links]
    PR --> HR[Human review]
    HR -->|review comments, capped rounds| FX
    HR -->|merge| RES[Issue resolved in MLflow]
    RES --> DS[Failing traces become<br/>a regression dataset]
```

Dotted lines are Part 1's webhook consumers, which work with or without this workflow. Everything from the trigger down is this RFC.
