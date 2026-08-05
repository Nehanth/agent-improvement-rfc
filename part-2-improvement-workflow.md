---
start_date: 2026-07-28
mlflow_issue:
rfc_pr:
---

# Agent Improvement Workflow

# Summary

Part 1 gives MLflow the ability to send a signal when an agent degrades. This RFC proposes what acts on that signal: an **Improve** tab in the experiment UI where the user connects the agent's repository, reads a diagnosis of what went wrong and where in the code it points, and approves a fix that arrives as a pull request.

The fix is written by a coding agent, not by MLflow itself. MLflow bundles [OpenCode](https://github.com/sst/opencode), an MIT-licensed open-source coding agent, as the default harness so the workflow works out of the box — and the harness is pluggable, so teams that already use Claude Code, Codex, or their own tooling can point the workflow at that instead. Inference always runs on the user's own model access, through an AI Gateway endpoint or their provider keys. MLflow never runs managed inference for fixes, and nothing merges without a human review.

The building blocks are things MLflow already has: [automatic issue detection](https://mlflow.org/docs/latest/genai/eval-monitor/ai-insights/detect-issues/) produces the findings, Part 1's events provide the trigger, the job executor framework ([RFC-0002](https://github.com/mlflow/rfcs/blob/main/rfcs/0002-job-executor-plugins/0002-job-executor-plugins.md)) provides the execution model, the prompt registry and `optimize_prompts()` cover prompt fixes, and evaluation datasets turn fixed failures into regression tests.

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

## Motivation

### The problem

When MLflow detects a problem today, the user is on their own for everything that follows. Issue detection can report "tool call failures in `search_documents`, 14 traces affected, severity high" — and then the user must find the cause in their code, write the fix, remember to test against the traces that failed, and hope the same regression does not return silently. Every step is manual, and none of the context MLflow holds (the traces, the issue, the root-cause summary) travels with the user into their editor.

The industry is converging on closing this loop. LangSmith Engine diagnoses issues against connected source code and proposes fixes as pull requests, but it is closed source, runs only on LangChain-managed inference, and is metered per scan. Other competitors ship "self-healing" loops that feed the customer's own coding agent over MCP. No open-source platform ships this end to end. MLflow has nearly every piece already and can be first.

### User journeys

#### From failing traces to a reviewed fix

A team runs a support agent traced to MLflow. A provider deprecates the model identifier the agent has hardcoded, and every request starts failing.

1. In the experiment's **Improve** tab, the team has already connected their repository: URL and an access token, stored through MLflow's existing secret handling, plus the harness choice. This is one-time setup.

2. The `trace.errored` events (Part 1) trigger the workflow. It runs automatic issue detection scoped to the failing traces — detection today is started from a button in the UI, but the button just calls a server endpoint that runs detection as a job, so the workflow invokes the same run programmatically. Because detection costs judge inference, automatic runs are scoped to the triggering traces and rate-limited.

3. The finding is matched against the connected code, and a diagnosis appears in the queue:

   ```
   [HIGH] Model identifier 'gpt-4o-mini' is deprecated
   All requests failing since 02:14 UTC — 20 consecutive traces, same error.
   Points at: agent/config.py
   ```

   Nothing has touched the repository at this point beyond a read. No agent has run and no branch exists.

4. The user reviews the diagnosis and chooses:
   - **Apply fix:** the coding agent receives the diagnosis and the failing traces, changes the identifier, and opens a pull request whose description links every affected trace so the reviewer can verify the evidence without leaving GitHub.
   - **Copy prompt:** a ready-made prompt containing the diagnosis and evidence, for teams that prefer to paste it into whatever coding agent they already drive themselves.

5. The pull request goes through normal review. If the reviewer leaves comments, the coding agent responds with follow-up commits on the same branch — rounds are capped, and merging always remains the human's decision.

6. On merge, the issue is resolved in MLflow, and the traces that exposed the failure are added to an evaluation dataset ([`merge_records()`](https://mlflow.org/docs/latest/genai/datasets/) accepts traces directly) — the failure is now a regression test.

   **UI path:** Improve tab → queue sorted by severity → expand a diagnosis for trace links and actions → history view links each past diagnosis to its pull request and shows whether it merged.

The same journey covers any failure with a consistent error signature: a renamed tool, a dead endpoint in an MCP server's configuration, a dependency that changed its API.

#### Fix prompt drift without touching code

A sales assistant's correctness average slides from 0.9 to 0.7 over three weeks. Nothing errors — the prompt references product information that went stale, and the agent fills the gaps by guessing.

1. The threshold event fires on the rolling average and triggers the workflow. The diagnosis points at the prompt rather than the code.
2. Because MLflow already has a prompt registry and [prompt optimization](https://mlflow.org/docs/latest/genai/prompt-registry/optimize-prompts/), the fix path needs no coding agent: the low-scoring traces become the evaluation set, `optimize_prompts()` rewrites the prompt against them, and the improved version is registered with before-and-after scores shown in the diagnosis.
3. If the agent loads its prompt from the registry, shipping the fix is an alias update — and rollback is the same pointer moved back. If the prompt lives in the source tree, the new version goes through a pull request like any code fix.

The same shortcut extends beyond prompts as the registries land: a skill is, like a prompt, mostly instructions as text, so a diagnosis rooted in a skill's instructions can become a new skill version registered through the Skill Registry and rolled out or back through the registry's own versioning. The coding harness is reserved for what actually is code.

#### Keep detection running on a schedule

A team wants findings to accumulate even when no alert fires.

1. In the Improve tab, set a detection schedule — an interval or cron expression fitting their traffic (hourly, nightly).
2. Detection runs periodically over the traces that arrived since the last run, and new findings appear in the queue with no one pressing a button. Scheduled runs execute through the same job framework as everything else.

#### Fix the component, not just the repo (future)

A production agent is really several components: its own code, the MCP servers it calls, the skills it loads. As MLflow's registry work lands — the [MCP Registry (RFC-0004)](https://github.com/mlflow/rfcs/blob/main/rfcs/0004-mcp-registry/0004-mcp-registry.md), the [Skill Registry (PR #26)](https://github.com/mlflow/rfcs/pull/26), and [Extended Skill Bundles (PR #27)](https://github.com/mlflow/rfcs/pull/27) — MLflow will know an agent's composition and where each component's source lives. A diagnosis can then name the component, and fixes become registry updates, not just pull requests: a failing tool call produces a fix against that MCP server's source and an updated registry definition; a broken skill produces a new registered version, propagated to every agent that uses it with the registry's review and rollback semantics. The workflow starts with one connected repository and gains this precision as each registry ships.

### How it works

**The harness contract is small.** When a fix is applied, MLflow clones the repository into a workspace on a new branch and invokes the configured harness there with the diagnosis as structured input. The harness edits files and exits; MLflow handles the branch, the commit, the push, and the pull request. The harness never touches git or the platform API, so the only secret it ever sees is its own model access (`MLFLOW_GATEWAY_URI` for LLM-based harnesses) — never the repository write token. For mechanical fixes, a plain script fulfills the contract with no model calls at all.

**Everything runs on the job framework.** Scheduled detection, the analysis that pins issues to code, and the fix jobs are all jobs under RFC-0002, inheriting its routing, lifecycle tracking, retries, and recovery. Whether a job runs inside the server process or, once the [Docker and Kubernetes executors](https://github.com/mlflow/rfcs/pull/3) land, in its own container, is an executor decision — and isolation matters most for the fix job, since it executes model-directed changes against a repository checkout. Until remote executors are available, server-side fix execution stays opt-in, and the Copy-prompt path covers teams who want the loop today.

### Out of scope

- **Auto-merging.** Every fix ends as a pull request that a human reviews.
- **Managed inference.** MLflow never proxies detection or fix generation through its own model access.
- **CI/CD beyond the pull request:** deployment, rollback, and release management stay with the team's existing tooling.
- **New detection capabilities.** This RFC consumes issue detection and the Part 1 events; it does not extend them.

# Open questions

1. How should the cost of detection runs and fix generation be estimated and shown before the user commits to them?
2. When the same underlying problem is detected again in a later run, should the user see one ongoing diagnosis or a new entry each time?
3. How many rounds of review-comment response should the coding agent attempt before the workflow requires a human to take over?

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
