```
start_date: 2026-07-27
mlflow_issue: <TBD>
rfc_pr:
```

# Phase 2: Built-in Improvement Workflow

## Summary

Add an optional guided improvement workflow to MLflow that analyzes agent traces, surfaces actionable suggestions, and can trigger a code agent to produce fixes. This builds on Phase 1's webhook events and the existing issue detection system, using the job executor framework (RFC-0002) for scalable async execution.

The workflow is accessible from both the MLflow UI (as an "Improve" tab within experiments) and the SDK. It is framework-agnostic — it works with any agent that produces MLflow traces, regardless of which SDK or framework built it.

## Basic example

### SDK usage

```python
import mlflow

# Analyze recent traces for an experiment
results = mlflow.genai.analyze_for_improvements(
    experiment_id="12345",
    source_repo="https://github.com/org/my-agent",
    analysis_mode="statistical",  # or "llm" for deeper analysis at higher cost
)

# Review suggestions before acting
for suggestion in results.suggestions:
    print(f"[{suggestion.severity}] {suggestion.title}")
    print(f"  {suggestion.description}")
    print(f"  Preview: {suggestion.proposed_fix_preview}")
    print()

# Trigger a fix for a specific suggestion
job = mlflow.genai.submit_improvement_job(
    suggestion_id=suggestion.id,
    executor="kubernetes",  # uses RFC-0002 job executor
)
```

### UI workflow

1. Navigate to an experiment's "Improve" tab
2. Connect a source repository (owner/repo format)
3. Click "Analyze" or configure scheduled analysis
4. Review suggestions in the queue — each shows severity, category, affected traces, and a preview of what the fix would do
5. Click "Fix it" to trigger a code agent that produces a pull request
6. Review and merge the PR through your normal code review process

## Motivation

Phase 1 gives users the ability to know when something is wrong via webhooks. Phase 2 gives users a guided path to fix it.

The gap today is that even when a user sees an issue in the MLflow UI — through issue detection, through low scorer values, through error traces — the next steps are entirely manual. They must:

1. Diagnose the root cause from trace data
2. Figure out which part of their code is responsible
3. Determine the right fix
4. Implement and test it
5. Deploy and verify

For many common categories of issues — prompt drift, tool call errors, deprecated dependencies, configuration problems — steps 1-4 can be partially automated. The improvement workflow does this by combining MLflow's existing analysis primitives (issue detection, scorers, trace data) with source code analysis and code agent integration.

This is not about replacing engineers. The system produces pull requests that engineers review and merge. It's about reducing the time between "quality dropped" and "here's a PR that addresses it" from hours or days to minutes.

### Why built-in and not external-only

Webhooks (Phase 1) let users build this externally. But:

- Most users don't have a remediation pipeline and won't build one
- The analysis step benefits from deep integration with MLflow's trace data and issue detection — an external system would need to re-query all of this
- Competitors are building this in (Raindrop.ai, LangSmith Engine)
- Databricks maintainers have expressed interest in providing guided hand-holding for users who have traces but need help improving

The built-in workflow provides a "batteries included" experience. Users who want full control still have webhooks.

### Out of scope

- **New scorer types or automated scorer creation.** This RFC assumes the existing scorer infrastructure.
- **Agent registry.** The design is forward-compatible with RFC-0008 (Skill Registry) and RFC-0009 (Extended Skill Bundles), but does not depend on them. When a registry exists, repository metadata can be pulled from it instead of requiring manual configuration.
- **CI/CD integration beyond PR creation.** The system produces pull requests. It does not manage merging, deployment, or rollback.
- **Custom scorer creation from within the improvement workflow.** Potential future enhancement, not part of this proposal.

## Use cases

The following use cases walk through the improvement workflow end-to-end. Each one is a real scenario that the system handles — from the moment something goes wrong, through analysis, to a fix landing in the engineer's GitHub pull request queue.

### Use case 1: Broken dependency crashes the agent

**What happened:** A team deploys a customer support agent that uses MLflow tracing. On Tuesday, an OpenAI SDK update deprecates the model string `gpt-4o-mini` in favor of `gpt-4o-mini-2025-07-18`. The agent starts throwing errors on every request. Traces pile up in MLflow, all marked as failed.

**How the improvement workflow handles it:**

The error hook fires immediately when the first trace completes with an error. The system pulls the 20 most recent traces and sees that 100% of them are failing with the same root cause: `Error: The model 'gpt-4o-mini' does not exist or you do not have access to it.`

The statistical analyzer (Stage 2) detects this as a critical error — error rate jumped from 0% to 100% in the last hour. The system cross-references the error message against the connected GitHub repository, finds the model string hardcoded in `agent/config.py` on line 14, and creates a suggestion:

```
[CRITICAL] Model identifier 'gpt-4o-mini' is deprecated

The agent is failing on every request because the model string 'gpt-4o-mini'
is no longer valid. This was detected from 20 consecutive failed traces, all
with the same error: "The model 'gpt-4o-mini' does not exist."

Source: agent/config.py, line 14
Proposed fix: Update the model string to 'gpt-4o-mini-2025-07-18'
Affected traces: 20 (100% failure rate in the last hour)
```

The engineer clicks "Preview" and sees exactly what the fix would change — one line in `agent/config.py`. They click "Fix it." The coding harness clones the repo, makes the change, and opens a pull request. The PR description includes links back to the affected traces in MLflow so the reviewer can see exactly what went wrong and verify the fix addresses it.

Total time from error to PR: under 2 minutes.

### Use case 2: Gradual quality degradation from prompt drift

**What happened:** A sales assistant agent has been running for three weeks. Its correctness scores have been slowly declining — from an average of 0.92 down to 0.71. No single trace is catastrophically wrong, but the trend is clear. The agent is starting to hallucinate product features that don't exist.

**How the improvement workflow handles it:**

The scheduled analyzer runs every hour. Stage 2 (statistical analysis) performs z-score analysis on the correctness assessment values and flags the downward trend — the current rolling average is more than 2 standard deviations below the 30-day baseline. It surfaces a suggestion:

```
[WARNING] Correctness scores declining — possible prompt drift

Correctness scores have dropped from 0.92 (30-day baseline) to 0.71
(7-day rolling average). The decline is statistically significant
(z-score: -2.4). Traces show increasing hallucination of product
features, particularly in responses about pricing tiers.

Most affected traces: tr-abc123, tr-def456, tr-ghi789 (scores: 0.55, 0.61, 0.58)
```

If the user has LLM-based code analysis enabled (analysis mode: `llm`), Stage 3 reads the agent's system prompt from the connected repository and compares it against the trace data. It identifies that the prompt references a product catalog that was last updated 6 months ago, and the agent is filling gaps with fabricated information. The suggestion is updated with a more specific proposed fix:

```
Proposed fix: Update the product catalog reference in the system prompt
(agent/prompts/sales_assistant.txt, lines 12-45) to reflect current
pricing tiers. Consider adding a guardrail instruction: "If you are
unsure about a product feature or price, say so rather than guessing."
```

### Use case 3: Tool call errors from a misconfigured MCP server

**What happened:** A research assistant agent uses three MCP servers — one for document search, one for citation formatting, and one for calendar scheduling. After a deployment update, the document search MCP server's endpoint URL changed but the agent's configuration wasn't updated. The agent can still answer questions from its training data, but any query that requires searching documents fails silently — the tool call errors out and the agent falls back to generating an answer without source material.

**How the improvement workflow handles it:**

The statistical analyzer (Stage 2) detects an anomaly in tool call patterns: the `search_documents` tool's error rate jumped from 2% to 94% in the last 24 hours. Meanwhile, the other tools (`format_citation`, `schedule_meeting`) are working normally. It surfaces:

```
[CRITICAL] Tool 'search_documents' failing at 94% error rate

The search_documents tool is failing on nearly every invocation.
Error pattern: "Connection refused: https://old-endpoint.example.com/search"
This started approximately 24 hours ago. The agent is falling back to
answering without source documents, which is degrading response quality.

Tool call analysis:
  - search_documents: 94% error rate (was 2%)
  - format_citation: 1% error rate (normal)
  - schedule_meeting: 0% error rate (normal)

Related traces: 47 traces affected in the last 24 hours
```

If code analysis is enabled, the system finds the endpoint URL hardcoded in `mcp_servers/document_search/config.yaml` and proposes updating it.

### Use case 4: Context window bloat over time

**What happened:** A customer onboarding agent processes a variable number of documents per session. When it was first deployed, sessions typically involved 3-5 documents. Over time, as more customers started uploading larger document packages, sessions routinely hit 15-20 documents. The agent's context window is now regularly exceeding 80% capacity, causing it to drop earlier conversation context and give inconsistent answers.

**How the improvement workflow handles it:**

The statistical analyzer tracks context window usage across sessions. It detects that the 90th percentile context usage has grown from 45% to 82% over the past month, and flags it:

```
[WARNING] Context window usage growing — risk of context truncation

90th percentile context window usage has grown from 45% to 82% over
the past 30 days. 12% of recent sessions exceeded 90% capacity, up
from 0% a month ago. This correlates with declining coherence scores
in long sessions (0.88 → 0.69 for sessions > 15 documents).

Suggestion: Consider switching to a model with a larger context window
for this agent, or implement document summarization before injection
to reduce per-document token count.
```

This is an optimization suggestion — not something a code agent can fix with a one-line change. The system surfaces it as an `info` severity suggestion for the engineer to evaluate. If the agent registry is available, the system could also check what model the agent is configured to use and suggest a specific alternative.

## Detailed design

### Analysis pipeline

When triggered, the improvement workflow runs a multi-stage analysis pipeline:

#### Stage 1: Issue detection (existing)

Use the existing [automatic issue detection](https://mlflow.org/docs/latest/genai/eval-monitor/ai-insights/detect-issues/) system. This analyzes recent traces via the CLEARS framework (Correctness, Latency, Execution, Adherence, Relevance, Safety) and produces clustered, summarized issues.

This is the primary building block. The improvement workflow does not replace issue detection — it consumes its output and adds the "now what" layer on top.

#### Stage 2: Statistical trace analysis (new, zero LLM cost)

Complement issue detection with lightweight statistical analysis:

- **Score outlier detection:** Z-score analysis on assessment values to detect degradation trends or sudden drops
- **Tool call frequency analysis:** Detect redundant or excessive tool calls by comparing against historical baselines
- **Context window usage patterns:** Flag growing context consumption that may indicate bloat
- **Latency trend detection:** Identify latency regressions across sessions
- **Error rate tracking:** Surface increasing error rates before they become critical

This runs without any LLM calls, making it effectively free. It catches operational issues that the CLEARS-based issue detection may not prioritize.

#### Stage 3: Code analysis (new, optional LLM cost)

If a source repository is connected, optionally analyze the agent's source code:

- **Prompt analysis:** Review system prompts for clarity, consistency, and alignment with observed trace behavior
- **Error handling gaps:** Identify missing error handling for tool calls or API interactions
- **Deprecated dependency detection:** Flag outdated packages or API versions
- **Configuration issues:** Detect hardcoded values, missing environment variables, or misconfigured model parameters

This stage uses LLM calls and costs tokens. It is opt-in — users explicitly choose to run it and see an estimate of token cost before proceeding.

#### Analysis mode selection

Users choose their analysis depth:

| Mode | Stages | LLM Cost | Use case |
|---|---|---|---|
| `statistical` | 1 + 2 | Issue detection has its own LLM cost (already incurred if automatic scoring is enabled). Stage 2 adds zero incremental LLM cost. | Routine monitoring, cost-sensitive environments |
| `llm` | 1 + 2 + 3 | Yes (token cost shown before execution) | Deep investigation, pre-release audits |

### Suggestion model

Analysis results are surfaced as suggestions:

```python
@dataclass
class ImprovementSuggestion:
    id: str
    experiment_id: str
    category: str            # "error", "optimization", "prompt", "dependency"
    severity: str            # "critical", "warning", "info"
    title: str               # human-readable summary
    description: str         # detailed explanation with trace references
    source_file: str | None  # file in the connected repo, if applicable
    proposed_fix_preview: str | None  # what the fix would do (dry run)
    created_at: datetime
    status: str              # "open", "in_progress", "resolved", "dismissed"
    related_issue_ids: list[str]  # links to issue detection findings
    related_trace_ids: list[str]
```

Suggestions have a lifecycle:

```
open → in_progress → resolved
                   → dismissed
```

- `open`: Analysis found something, awaiting user action
- `in_progress`: A fix job has been submitted
- `resolved`: The fix was merged or the issue was addressed
- `dismissed`: The user reviewed and decided not to act

### Fix workflow

#### Step 1: Preview (dry run)

Before any action, the system provides a summary of the proposed fix. The engineer sees:

- **What will change:** Which files and lines the fix targets
- **What it will do:** A plain-language explanation of the change ("Update the model string from 'gpt-4o-mini' to 'gpt-4o-mini-2025-07-18' in agent/config.py")
- **Why:** Links to the affected traces and the analysis that identified the issue
- **Estimated cost:** How many tokens the code agent will likely consume to generate the fix
- **Scope:** Whether this is a one-line config change or a multi-file refactor

This preview is critical. Clicking "Fix it" should never be a black box — the engineer needs to understand what they're authorizing before a code agent starts modifying their repository. The preview is generated from the analysis output, not by running the code agent, so it costs nothing.

#### Step 2: Execute — the coding harness

If the engineer proceeds, a fix job is submitted through the RFC-0002 job executor framework. The job spins up an isolated environment (local process, Docker container, or Kubernetes pod depending on the executor configuration), and inside that environment, a **coding harness** does the actual work.

##### What is the coding harness

The coding harness is the tool that takes a suggestion ("update the model string in config.py") and turns it into an actual code change. MLflow does not ship a coding harness — it provides a pluggable interface for users to bring their own. This is intentional: coding harnesses are evolving rapidly, and tying MLflow to a specific one would limit users and create a maintenance burden.

The harness receives a structured input:

```json
{
    "suggestion": {
        "title": "Model identifier 'gpt-4o-mini' is deprecated",
        "description": "Update model string to 'gpt-4o-mini-2025-07-18'",
        "source_file": "agent/config.py",
        "line_number": 14,
        "category": "error",
        "severity": "critical",
        "related_traces": ["tr-abc123", "tr-def456"],
        "error_message": "The model 'gpt-4o-mini' does not exist"
    },
    "repo": {
        "url": "https://github.com/org/my-agent",
        "branch": "main",
        "clone_path": "/workspace/repo"
    }
}
```

The harness is expected to:
1. Read the repository (already cloned into the job's working directory)
2. Apply the fix
3. Exit with a success/failure status

MLflow handles everything else — cloning the repo before the harness runs, creating the branch, committing changes, and opening the pull request after the harness exits.

##### Supported coding harnesses

Any tool that can read a JSON input file, modify files on disk, and exit can serve as a coding harness. The configuration specifies a command and optional environment:

```python
# In MLflow server configuration or per-experiment config
MLFLOW_IMPROVEMENT_HARNESS_COMMAND = "opencode apply --input /workspace/suggestion.json"
MLFLOW_IMPROVEMENT_HARNESS_IMAGE = "ghcr.io/org/my-harness:latest"  # for Docker/K8s executors
```

Examples of tools that could serve as a coding harness:

| Tool | How it would work |
|---|---|
| **OpenCode SDK** | Wraps an LLM (Claude, GPT, etc.) with file editing capabilities. Takes the suggestion as context, edits the relevant files. Ships as a standalone CLI. |
| **Claude Code (CLI)** | Anthropic's coding agent. Can be invoked in non-interactive mode with a prompt describing the fix. Handles multi-file changes, understands project context. |
| **Aider** | Open-source AI pair programming tool. Can be scripted to apply targeted edits based on a description. |
| **OpenAI Codex CLI** | OpenAI's coding agent. Takes a natural language instruction and applies changes to a codebase. |
| **Custom script** | A simple Python or shell script that makes the change directly — no LLM needed. Useful for mechanical fixes like updating a config value or bumping a dependency version. |
| **SWE-Agent** | Open-source autonomous software engineering agent from Princeton. Can be pointed at a repo with a task description. |

For simple, mechanical fixes (updating a model string, bumping a version number, fixing a typo in a config), a custom script is the best choice — no LLM cost, deterministic, fast. The coding harness interface doesn't assume LLM usage; it just expects the files to be modified when the command exits.

For complex fixes (refactoring a prompt, restructuring error handling, changing an architectural pattern), an LLM-based harness like Claude Code or OpenCode SDK is appropriate.

##### The harness is not a black box to the engineer

The generated pull request includes:

- **PR title:** References the MLflow suggestion ID and title
- **PR description:** Contains the full analysis context — what was detected, which traces were affected, what the fix does, and links back to the MLflow experiment
- **Diff:** Standard GitHub diff showing exactly what changed
- **MLflow trace links:** Direct URLs to the traces that triggered the analysis, so the reviewer can verify the diagnosis

The engineer reviews this PR exactly like any other. They can request changes, modify the fix, or close it. The improvement workflow's job ends when the PR is created — everything after that follows the team's normal code review process.

#### Step 3: GitHub integration

The fix workflow integrates with GitHub (and potentially other platforms) at two points:

##### Reading the repository (for code analysis)

When a user connects a repository to an experiment, the system stores the repo URL and an access token. During Stage 3 (code analysis), the system:

1. Clones the repository (or fetches the latest if already cached)
2. Reads the relevant source files
3. Analyzes them in the context of the trace data

The token needs `repo:read` scope for private repositories. For public repositories, no token is needed for read access.

##### Writing fixes (PR creation)

When the coding harness completes, the fix workflow:

1. Creates a new branch named `mlflow-fix/{suggestion-id}` (e.g., `mlflow-fix/sug-abc123`)
2. Commits the changes with a message referencing the suggestion
3. Pushes the branch to the repository
4. Opens a pull request via the GitHub API

The token needs `repo:write` scope and `pull_request:write` scope for this step.

The PR is opened against the repository's default branch. The PR body is auto-generated:

```markdown
## MLflow Improvement: {suggestion title}

**Severity:** {critical/warning/info}
**Category:** {error/optimization/prompt/dependency}

### What was detected

{suggestion description with trace links}

### What this PR changes

{diff summary in plain language}

### Affected traces

- [tr-abc123](https://mlflow.example.com/experiments/12345/traces/tr-abc123)
- [tr-def456](https://mlflow.example.com/experiments/12345/traces/tr-def456)

### How to verify

Re-run the agent and check that:
1. The error no longer occurs in new traces
2. Scorer values return to baseline

---
*Generated by MLflow Improvement Workflow — [View suggestion](https://mlflow.example.com/experiments/12345/improve/sug-abc123)*
```

##### Platform support beyond GitHub

The initial implementation targets GitHub because it's the most common platform for open-source and enterprise agent development. The integration is behind an abstraction layer so that GitLab, Bitbucket, and other platforms can be added later:

```python
class SourcePlatform(ABC):
    @abstractmethod
    def clone_repo(self, url: str, token: str, path: str) -> None: ...

    @abstractmethod
    def create_branch(self, name: str) -> None: ...

    @abstractmethod
    def create_pull_request(self, title: str, body: str, branch: str) -> str: ...

class GitHubPlatform(SourcePlatform): ...
class GitLabPlatform(SourcePlatform): ...  # future
```

#### Step 4: Review and resolve

Once the PR is created, the suggestion status in MLflow updates to `in_progress` with a link to the PR. The engineer can:

- **Merge the PR** → suggestion status becomes `resolved`
- **Close the PR** → suggestion status becomes `dismissed`
- **Leave feedback** → the system tracks that the PR received review comments (for future feedback loop implementation)

Status synchronization between GitHub and MLflow happens via either:
- Periodic polling of PR status (simpler, works everywhere)
- GitHub webhooks pointing at the MLflow server (lower latency, requires configuration)

### Trigger modes

- **Manual:** User clicks "Analyze" in the UI or calls `mlflow.genai.analyze_for_improvements()` from the SDK
- **Scheduled:** Configurable interval via the job executor framework (e.g., every 10 minutes, hourly, daily). The default is no schedule — users opt in.
- **Webhook-driven:** A Phase 1 trace event webhook can trigger the analysis pipeline externally, enabling event-driven improvement loops. For example, a `trace_assessment.threshold_breach` webhook fires, hits a user's CI endpoint, which calls `mlflow.genai.analyze_for_improvements()`.
- **Error hook:** Fires immediately when a trace completes with an error, so critical failures don't wait for the next scheduled run. This is what catches the broken dependency scenario (Use Case 1) within seconds.

### Source repository connection

Users connect a source repository by providing:
- Repository URL (e.g., `owner/repo` for GitHub)
- Access token (stored as a secret via the existing MLflow secret management)
- Platform type (GitHub, GitLab, Bitbucket — defaults to GitHub)

The connection is per-experiment. Different experiments can point to different repositories, or multiple experiments can share the same repository.

#### Forward compatibility with agent registry

When RFC-0008 (Skill Registry) and RFC-0009 (Extended Skill Bundles) land, the source repository connection can be enriched:

- Pull repository URL, MCP server repos, and skill repos from the registry entry
- Identify which specific component is the likely source of an issue based on trace data
- Submit targeted fixes to the correct repository when an agent spans multiple repos

This integration is additive. The improvement workflow works without a registry and gets better with one. The key is that the registry provides the metadata mapping between "this trace came from this agent" and "this agent's code lives in these repos" — which today requires manual configuration.

### UI changes

#### Experiment-level "Improve" tab

A new tab in the experiment view:

- **Repository connection:** Input to link a source repository with authentication. Shows connection status (connected, disconnected, token expired). Displays the linked repo name with a link to GitHub.
- **Analysis controls:** "Analyze" button, schedule configuration (dropdown: manual only / every 10 minutes / hourly / daily), analysis mode selector (statistical / LLM). Shows when the last analysis ran and how many traces were analyzed.
- **Suggestion queue:** List of open suggestions sorted by severity, with category tags, affected trace count, and preview. Each suggestion expands to show full details, affected trace links, and the "Preview" and "Fix it" buttons.
- **Fix actions:** "Preview" shows the dry run summary inline. "Fix it" shows a confirmation dialog with estimated token cost (if using an LLM-based harness) and a "Confirm" button.
- **History:** Resolved and dismissed suggestions with links to generated PRs. Shows whether the PR was merged, closed, or is still open.

#### Integration with existing issue detection UI

The suggestion queue incorporates findings from the existing issue detection system. Issues surfaced by automatic issue detection appear alongside the improvement workflow's statistical and code analysis findings. Users see a single view of everything that needs attention rather than switching between two separate interfaces.

### Data model

```sql
CREATE TABLE improvement_suggestions (
    id VARCHAR(255) PRIMARY KEY,
    experiment_id VARCHAR(255) NOT NULL,
    category VARCHAR(50) NOT NULL,
    severity VARCHAR(20) NOT NULL,
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    source_file TEXT,
    proposed_fix_preview TEXT,
    status VARCHAR(20) NOT NULL DEFAULT 'open',
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    FOREIGN KEY (experiment_id) REFERENCES experiments(experiment_id)
);

CREATE TABLE suggestion_trace_links (
    suggestion_id VARCHAR(255) NOT NULL,
    trace_id VARCHAR(255) NOT NULL,
    PRIMARY KEY (suggestion_id, trace_id),
    FOREIGN KEY (suggestion_id) REFERENCES improvement_suggestions(id)
);

CREATE TABLE suggestion_issue_links (
    suggestion_id VARCHAR(255) NOT NULL,
    issue_id VARCHAR(255) NOT NULL,
    PRIMARY KEY (suggestion_id, issue_id),
    FOREIGN KEY (suggestion_id) REFERENCES improvement_suggestions(id)
);

CREATE TABLE improvement_repo_connections (
    experiment_id VARCHAR(255) PRIMARY KEY,
    repo_url TEXT NOT NULL,
    platform VARCHAR(20) NOT NULL DEFAULT 'github',
    repo_token_secret VARCHAR(255),
    created_at TIMESTAMP NOT NULL,
    FOREIGN KEY (experiment_id) REFERENCES experiments(experiment_id)
);

CREATE TABLE improvement_fix_jobs (
    id VARCHAR(255) PRIMARY KEY,
    suggestion_id VARCHAR(255) NOT NULL,
    job_id VARCHAR(255) NOT NULL,  -- references RFC-0002 jobs table
    pr_url TEXT,
    pr_status VARCHAR(20),  -- 'open', 'merged', 'closed'
    harness_command TEXT,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    created_at TIMESTAMP NOT NULL,
    completed_at TIMESTAMP,
    FOREIGN KEY (suggestion_id) REFERENCES improvement_suggestions(id)
);
```

### API surface

#### REST endpoints

```
POST   /mlflow/experiments/{id}/improvements/analyze
GET    /mlflow/experiments/{id}/improvements/suggestions
GET    /mlflow/experiments/{id}/improvements/suggestions/{suggestion_id}
PATCH  /mlflow/experiments/{id}/improvements/suggestions/{suggestion_id}
POST   /mlflow/experiments/{id}/improvements/suggestions/{suggestion_id}/preview
POST   /mlflow/experiments/{id}/improvements/suggestions/{suggestion_id}/fix
POST   /mlflow/experiments/{id}/improvements/connect-repo
DELETE /mlflow/experiments/{id}/improvements/connect-repo
GET    /mlflow/experiments/{id}/improvements/config
PATCH  /mlflow/experiments/{id}/improvements/config
```

#### SDK functions

```python
mlflow.genai.analyze_for_improvements(experiment_id, source_repo=None, analysis_mode="statistical")
mlflow.genai.list_suggestions(experiment_id, status=None, severity=None)
mlflow.genai.get_suggestion(suggestion_id)
mlflow.genai.preview_fix(suggestion_id)
mlflow.genai.dismiss_suggestion(suggestion_id)
mlflow.genai.submit_improvement_job(suggestion_id, executor=None, harness_command=None)
mlflow.genai.connect_repo(experiment_id, repo_url, token=None, platform="github")
mlflow.genai.disconnect_repo(experiment_id)
```

## Drawbacks

- **Surface area.** The improvement workflow adds a new tab, new data models, new API endpoints, and new concepts. Users who just want tracing and evaluation may find this confusing if it's prominently surfaced.

- **Code agent dependency.** Fix generation requires an external coding harness. MLflow does not ship one. Users must configure and maintain their own, which limits adoption for users who don't already have a coding agent setup. However, the harness interface is simple enough that a basic shell script works for mechanical fixes.

- **Security surface.** Repository access tokens, code cloning, and PR creation introduce new authentication and authorization requirements. The job executor's security model (RFC-0002) handles execution isolation, but repository access tokens are a new secret management concern.

- **Maintenance burden.** Statistical analyzers and code analysis heuristics need ongoing maintenance as agent patterns evolve. Analyzers that produce too many false positives will erode user trust.

- **Token cost transparency.** LLM-based analysis and fix generation cost tokens. Even with cost estimates shown before execution, users may be surprised by actual costs on complex fixes.

- **GitHub-first limitation.** The initial implementation only supports GitHub. Teams using GitLab, Bitbucket, or self-hosted Git will need to wait for platform adapters, or use the webhook-based external approach.

## Alternatives

### External-only approach (webhooks + user-built pipelines)

Rely entirely on Phase 1 webhooks. Users build their own improvement pipelines externally.

**Pros:** Zero additional MLflow complexity. Maximum flexibility.
**Cons:** Most users won't build this. Misses the guided experience customers are asking for. External systems lack deep integration with MLflow's trace data and issue detection.

**Verdict:** This is Phase 1. Phase 2 exists because webhooks alone don't solve the "I have traces, now what?" problem for most users.

### Tight coupling to a specific code agent

Ship a built-in code agent within MLflow rather than making it pluggable.

**Pros:** Simpler setup. "It just works" experience.
**Cons:** Adds significant complexity and dependency to MLflow. Locks users into a specific agent. LLM provider dependencies. Ongoing maintenance of the agent itself. Different teams have different preferences — some use Claude Code, some use Codex, some have custom tooling.

**Verdict:** Rejected. The coding harness should be pluggable. MLflow provides the analysis, suggestions, and execution infrastructure. The code generation is delegated to whatever tool the user prefers.

### Improvement as a standalone service

Build the improvement workflow as a separate service that reads from MLflow's APIs rather than integrating into the MLflow server.

**Pros:** Clean separation. Can be developed and deployed independently.
**Cons:** Requires MLflow API access (authentication, network). Can't leverage internal access to trace data and issue detection. Worse UX — users manage two systems instead of one.

**Verdict:** Rejected for the core workflow. However, this approach works for users who want maximum customization and can build on top of the Phase 1 webhook events.

## Adoption strategy

### Dependencies

- **Required:** RFC-0002 (Job Executor Plugins) — for async job execution of analysis and fix generation
- **Enhanced by:** Phase 1 (Trace-Aware Webhook Events) — required only for the webhook-driven trigger mode; manual, scheduled, and error hook triggers work independently
- **Enhanced by:** RFC-0008 (Skill Registry) — for agent metadata and repository mapping
- **Enhanced by:** RFC-0009 (Extended Skill Bundles) — for multi-component agent support
- **Enhanced by:** [Docker and Kubernetes Job Executors (PR #3)](https://github.com/mlflow/rfcs/pull/3) — for isolated fix generation in containers

### Rollout

1. **Statistical analysis only** — ship the analysis pipeline with zero-LLM-cost analyzers first. Users get a suggestion queue without needing to configure a coding harness.
2. **LLM-based code analysis** — add as opt-in once the statistical analyzers are validated.
3. **Fix generation with simple harness** — add the coding harness integration and PR creation. Start with documentation showing a simple shell script harness for mechanical fixes.
4. **LLM-based harness examples** — provide example configurations for Claude Code, OpenCode SDK, Aider, and SWE-Agent so users can plug in the tool they prefer.

### Feature flags

- `MLFLOW_ENABLE_IMPROVEMENT_WORKFLOW` — master switch (defaults to `false`)
- `MLFLOW_ENABLE_IMPROVEMENT_CODE_ANALYSIS` — enables LLM-based code analysis (defaults to `false`)
- `MLFLOW_ENABLE_IMPROVEMENT_FIX_GENERATION` — enables coding harness fix generation (defaults to `false`)

### Migration

No migration required. Purely additive — new tables, new endpoints, new UI tab. Existing functionality is unaffected.

## Open questions

1. **Coding harness interface standard.** Should MLflow define a formal spec for the harness input/output format, or keep it loose (JSON input file, modify files, exit)? A formal spec enables a marketplace of harnesses but adds specification burden.

2. **Fix preview depth.** How detailed should the dry run preview be? A full diff preview requires running the coding harness (which costs tokens for LLM-based harnesses). A summary-level preview is generated from the analysis output and costs nothing. Should both be available?

3. **Multi-repository fixes.** When the agent registry is available and an agent spans multiple repositories (agent code, MCP servers, skills), should the improvement workflow support PRs to multiple repos from a single suggestion?

4. **Feedback loop.** Should engineer feedback on generated PRs (merged, closed with comments, modified before merge) feed back into the analysis system to improve future suggestions? If so, what's the mechanism?

5. **Suggestion deduplication.** How should the system handle the same issue being detected across multiple analysis runs? Naive deduplication (same title) is fragile. Semantic deduplication (LLM-based similarity) costs tokens. Issue detection's clustering may partially solve this.

6. **Alignment with Databricks roadmap.** Databricks is focusing on similar capabilities (helping users go from traces to improvements). How do we coordinate to avoid duplicate effort? The phased approach and webhook-first strategy should make alignment easier — Phase 1 is infrastructure that any improvement approach benefits from.

7. **Relationship to existing issue detection UI.** Should improvement suggestions live in the existing issue detection view (augmenting it with "Fix it" actions), or in a separate "Improve" tab? A single view reduces navigation but may conflate observation (issue detection) with action (improvement).

8. **Harness security model.** The coding harness runs inside the job executor's isolation boundary. But it also has access to the repository token (needed to push changes). How should this token be scoped and rotated? Should there be a separate token for read (analysis) vs. write (fix creation)?

## Related RFCs

- [Phase 1: Trace-Aware Webhook Events](phase-1-webhooks.md) — prerequisite for event-driven triggers
- [RFC-0002: Job Executor Plugins](https://github.com/mlflow/rfcs/tree/main/rfcs/0002-job-executor-plugins) — async job execution framework
- [Docker and Kubernetes Job Executors (PR #3)](https://github.com/mlflow/rfcs/pull/3) — remote job execution for isolated fix generation
- [RFC-0008: Skill Registry (PR #26)](https://github.com/mlflow/rfcs/pull/26) — agent metadata and repository mapping
- [RFC-0009: Extended Skill Bundles (PR #27)](https://github.com/mlflow/rfcs/pull/27) — multi-component agent support
- [MLflow Automatic Issue Detection](https://mlflow.org/docs/latest/genai/eval-monitor/ai-insights/detect-issues/) — primary analysis building block
