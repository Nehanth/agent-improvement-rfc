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

Before any action, the system provides a summary of the proposed fix:

- What files would be changed
- What the change would do in plain language
- Estimated token cost to generate the full fix
- Related traces and issues for context

This addresses the concern raised in stakeholder review: clicking "Fix it" should not be a black box. Users need to understand scope and cost before committing.

#### Step 2: Execute

If the user proceeds, a fix job is submitted through the RFC-0002 job executor framework:

```python
job = mlflow.jobs.submit(
    job_name="improvement_fix",
    executor="kubernetes",  # or "docker", "local"
    params={
        "suggestion_id": suggestion.id,
        "repo_url": "https://github.com/org/my-agent",
        "repo_token_secret": "github-token",  # reference to stored secret
        "code_agent": "default",  # configurable
    },
)
```

The job:
1. Clones the connected source repository
2. Applies the fix using a configurable code agent
3. Pushes a branch
4. Creates a pull request with description referencing the suggestion, affected traces, and analysis rationale

The code agent itself is **not prescribed by this RFC**. The job executor runs a configurable command or container. Users can use any coding agent or SDK they prefer. MLflow provides the analysis, the suggestion, and the execution infrastructure — not the code generation.

#### Step 3: Review and resolve

The engineer reviews the PR through their normal process. Once merged or closed, the suggestion status updates accordingly.

### Trigger modes

- **Manual:** User clicks "Analyze" in the UI or calls `mlflow.genai.analyze_for_improvements()` from the SDK
- **Scheduled:** Configurable interval via the job executor framework (e.g., every 10 minutes, hourly, daily)
- **Webhook-driven:** A Phase 1 trace event webhook can trigger the analysis pipeline externally, enabling event-driven improvement loops
- **Error hook:** Fires immediately when a trace completes with an error, so critical failures don't wait for the next scheduled run

### Source repository connection

Users connect a source repository by providing:
- Repository URL (e.g., `owner/repo` for GitHub)
- Access token (stored as a secret via the existing MLflow secret management)

The system uses the GitHub API for code analysis and PR creation. Support for other platforms (GitLab, Bitbucket) can be added via the same pattern.

#### Forward compatibility with agent registry

When RFC-0008 (Skill Registry) and RFC-0009 (Extended Skill Bundles) land, the source repository connection can be enriched:

- Pull repository URL, MCP server repos, and skill repos from the registry entry
- Identify which specific component is the likely source of an issue based on trace data
- Submit targeted fixes to the correct repository when an agent spans multiple repos

This integration is additive. The improvement workflow works without a registry and gets better with one. The key is that the registry provides the metadata mapping between "this trace came from this agent" and "this agent's code lives in these repos" — which today requires manual configuration.

### UI changes

#### Experiment-level "Improve" tab

A new tab in the experiment view:

- **Repository connection:** Input to link a source repository with authentication
- **Analysis controls:** "Analyze" button, schedule configuration, analysis mode selector
- **Suggestion queue:** List of open suggestions sorted by severity, with category tags, affected trace count, and preview
- **Fix actions:** "Preview" and "Fix it" buttons per suggestion
- **History:** Resolved and dismissed suggestions with links to generated PRs
- **Resolved PRs:** Links to all PRs generated by the improvement workflow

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
    repo_token_secret VARCHAR(255),
    created_at TIMESTAMP NOT NULL,
    FOREIGN KEY (experiment_id) REFERENCES experiments(experiment_id)
);

CREATE TABLE improvement_fix_jobs (
    id VARCHAR(255) PRIMARY KEY,
    suggestion_id VARCHAR(255) NOT NULL,
    job_id VARCHAR(255) NOT NULL,  -- references RFC-0002 jobs table
    pr_url TEXT,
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
mlflow.genai.dismiss_suggestion(suggestion_id)
mlflow.genai.submit_improvement_job(suggestion_id, executor=None)
mlflow.genai.connect_repo(experiment_id, repo_url, token=None)
mlflow.genai.disconnect_repo(experiment_id)
```

## Drawbacks

- **Surface area.** The improvement workflow adds a new tab, new data models, new API endpoints, and new concepts. Users who just want tracing and evaluation may find this confusing if it's prominently surfaced.

- **Code agent dependency.** Fix generation requires an external code agent. MLflow does not ship one. Users must configure and maintain their own, which limits adoption for users who don't already have a coding agent setup.

- **Security surface.** Repository access tokens, code cloning, and PR creation introduce new authentication and authorization requirements. The job executor's security model (RFC-0002) handles execution isolation, but repository access tokens are a new secret management concern.

- **Maintenance burden.** Statistical analyzers and code analysis heuristics need ongoing maintenance as agent patterns evolve. Analyzers that produce too many false positives will erode user trust.

- **Token cost transparency.** LLM-based analysis and fix generation cost tokens. Even with cost estimates shown before execution, users may be surprised by actual costs on complex fixes.

## Alternatives

### External-only approach (webhooks + user-built pipelines)

Rely entirely on Phase 1 webhooks. Users build their own improvement pipelines externally.

**Pros:** Zero additional MLflow complexity. Maximum flexibility.
**Cons:** Most users won't build this. Misses the guided experience customers are asking for. External systems lack deep integration with MLflow's trace data and issue detection.

**Verdict:** This is Phase 1. Phase 2 exists because webhooks alone don't solve the "I have traces, now what?" problem for most users.

### Tight coupling to a specific code agent

Ship a built-in code agent within MLflow rather than making it pluggable.

**Pros:** Simpler setup. "It just works" experience.
**Cons:** Adds significant complexity and dependency to MLflow. Locks users into a specific agent. LLM provider dependencies. Ongoing maintenance of the agent itself.

**Verdict:** Rejected. The code agent should be pluggable. MLflow provides the analysis, suggestions, and execution infrastructure. The code generation is delegated to whatever agent the user prefers.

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

1. **Statistical analysis only** — ship the analysis pipeline with zero-LLM-cost analyzers first. This provides value without token cost concerns.
2. **LLM-based code analysis** — add as opt-in once the statistical analyzers are validated.
3. **Fix generation** — add the code agent integration and PR creation once the suggestion model is proven.

### Feature flags

- `MLFLOW_ENABLE_IMPROVEMENT_WORKFLOW` — master switch (defaults to `false`)
- `MLFLOW_ENABLE_IMPROVEMENT_CODE_ANALYSIS` — enables LLM-based code analysis (defaults to `false`)
- `MLFLOW_ENABLE_IMPROVEMENT_FIX_GENERATION` — enables code agent fix generation (defaults to `false`)

### Migration

No migration required. Purely additive — new tables, new endpoints, new UI tab. Existing functionality is unaffected.

## Open questions

1. **Code agent interface.** Should MLflow define a standard interface for code agents (input schema, output schema, expected behavior), or leave this entirely freeform? A standard interface enables richer integration and potential marketplace of agents, but adds specification burden.

2. **Fix preview depth.** How detailed should the dry run preview be? A full diff preview requires running the code agent (which costs tokens). A summary-level preview is cheaper but gives less confidence. Should both be available?

3. **Multi-repository fixes.** When the agent registry is available and an agent spans multiple repositories (agent code, MCP servers, skills), should the improvement workflow support PRs to multiple repos from a single suggestion?

4. **Feedback loop.** Should engineer feedback on generated PRs (merged, closed with comments, modified before merge) feed back into the analysis system to improve future suggestions? If so, what's the mechanism?

5. **Suggestion deduplication.** How should the system handle the same issue being detected across multiple analysis runs? Naive deduplication (same title) is fragile. Semantic deduplication (LLM-based similarity) costs tokens. Issue detection's clustering may partially solve this.

6. **Alignment with Databricks roadmap.** Databricks is focusing on similar capabilities (helping users go from traces to improvements). How do we coordinate to avoid duplicate effort? The phased approach and webhook-first strategy should make alignment easier — Phase 1 is infrastructure that any improvement approach benefits from.

7. **Relationship to existing issue detection UI.** Should improvement suggestions live in the existing issue detection view (augmenting it with "Fix it" actions), or in a separate "Improve" tab? A single view reduces navigation but may conflate observation (issue detection) with action (improvement).

## Related RFCs

- [Phase 1: Trace-Aware Webhook Events](phase-1-webhooks.md) — prerequisite for event-driven triggers
- [RFC-0002: Job Executor Plugins](https://github.com/mlflow/rfcs/tree/main/rfcs/0002-job-executor-plugins) — async job execution framework
- [Docker and Kubernetes Job Executors (PR #3)](https://github.com/mlflow/rfcs/pull/3) — remote job execution for isolated fix generation
- [RFC-0008: Skill Registry (PR #26)](https://github.com/mlflow/rfcs/pull/26) — agent metadata and repository mapping
- [RFC-0009: Extended Skill Bundles (PR #27)](https://github.com/mlflow/rfcs/pull/27) — multi-component agent support
- [MLflow Automatic Issue Detection](https://mlflow.org/docs/latest/genai/eval-monitor/ai-insights/detect-issues/) — primary analysis building block
