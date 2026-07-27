```
start_date: 2026-07-27
mlflow_issue: <TBD>
rfc_pr:
```

# Phase 1: Trace-Aware Webhook Events

## Summary

Extend MLflow's existing webhook system to cover trace and evaluation events. Today, webhooks fire on model registry, prompt registry, and budget events — but not on anything from the tracking side of MLflow. This means there is no way to get a push notification when a scorer flags a quality issue or when issue detection finds a new problem. Users must poll the UI.

This phase adds trace-aware webhook events so users can wire MLflow into whatever remediation pipeline they already have — CI/CD, PagerDuty, Slack, a custom coding agent, or anything else.

## Basic example

```python
from mlflow import MlflowClient

client = MlflowClient()

# Fire a webhook whenever an automatic scorer detects quality below threshold
client.create_webhook(
    events=["trace_assessment.threshold_breach"],
    url="https://my-ci.example.com/agent-quality-alert",
    filter_config={
        "experiment_ids": ["12345"],
        "scorer_name": "correctness",
        "threshold": 0.7,
        "direction": "below",
    },
)
```

When the `correctness` scorer produces a score below 0.7 on a production trace, MLflow fires the webhook. The receiving service decides what to do — page an engineer, trigger a CI pipeline, invoke a coding agent, or log to a dashboard.

## Motivation

MLflow already has a production-grade webhook system following the Standard Webhooks specification. It supports HMAC-SHA256 signing, async delivery via thread pool, retry with exponential backoff, SSRF protection, and HTTPS enforcement. However, the 15 existing event types only cover:

- Model registry events (model created, version created, tags, aliases)
- Prompt registry events (prompt created, version created, tags, aliases)
- Budget policy events (exceeded)

The tracking side of MLflow — experiments, runs, traces, assessments, issue detection — has zero webhook coverage. Each handler currently calls `deliver_webhook()` inline, and no tracking handler does so.

This is the single most requested gap we hear from customers: "I have all these traces, I can see quality is dropping, but I have no way to get notified or trigger an action when it happens."

### Why webhooks first

Webhooks are the lowest-common-denominator integration point. They don't prescribe what the user does with the signal — they just make the signal available. This is the right foundation regardless of whether MLflow later adds built-in improvement workflows (Phase 2), because:

1. Users with existing remediation pipelines can integrate immediately
2. Users without pipelines can start with simple Slack/email notifications
3. The webhook events become the trigger mechanism for Phase 2's built-in workflows

### Out of scope

- Built-in improvement workflows or fix generation (Phase 2)
- New scorer types or automated scorer creation
- Agent registry integration
- Changes to the existing 15 webhook event types

## Use cases

### Use case 1: Slack alert when agent quality drops

**Scenario:** A team runs a customer-facing support agent in production. They have automatic scoring enabled — MLflow evaluates every trace for correctness and adherence using built-in judges. The team wants to know immediately when quality degrades, without checking the MLflow UI every hour.

**What they configure:**

```python
client.create_webhook(
    events=["trace_assessment.threshold_breach"],
    url="https://hooks.slack.com/services/T00/B00/XXXX",
    filter_config={
        "experiment_ids": ["prod-support-agent"],
        "scorer_name": "correctness",
        "threshold": 0.7,
        "direction": "below",
        "window_size": 10,
        "cooldown_seconds": 1800,
    },
)
```

**What happens:** MLflow evaluates each trace with the correctness scorer. When the rolling average of the last 10 traces drops below 0.7, MLflow fires a POST to Slack. The Slack message contains the experiment ID, the current score, the threshold, and a direct link to the trace in the MLflow UI. The 30-minute cooldown prevents the channel from being spammed if quality stays low.

**What the team sees in Slack:**

```
⚠️ MLflow Quality Alert
Experiment: prod-support-agent
Scorer: correctness
Current score: 0.45 (threshold: 0.7)
Rolling average (10 traces): 0.62
View trace: https://mlflow.example.com/experiments/12345/traces/tr-abc123
```

The engineer clicks the trace link, investigates the issue in MLflow's trace viewer, and decides how to respond.

### Use case 2: PagerDuty escalation when an agent crashes

**Scenario:** A financial services company runs an agent that processes trade reconciliation. If the agent starts failing, trades don't get reconciled, and that's a compliance issue. They need an immediate page — not a Slack notification — when the agent errors out.

**What they configure:**

```python
client.create_webhook(
    events=["trace.error"],
    url="https://events.pagerduty.com/v2/enqueue",
    filter_config={
        "experiment_ids": ["trade-reconciliation-agent"],
        "cooldown_seconds": 300,
    },
)
```

**What happens:** The agent processes a trade and the trace completes with an error status — maybe the model endpoint is down, maybe a tool call returned an unexpected format. MLflow fires a webhook to PagerDuty. The on-call engineer gets paged with the trace ID and error details. The 5-minute cooldown prevents duplicate pages for the same ongoing outage.

**What PagerDuty receives:**

```json
{
    "event": "trace.error",
    "timestamp": "2026-07-27T15:30:00Z",
    "experiment_id": "trade-reconciliation-agent",
    "trace_id": "tr-xyz789",
    "error_type": "ToolCallError",
    "error_message": "Connection refused: reconciliation-service:8080",
    "trace_url": "https://mlflow.example.com/experiments/67890/traces/tr-xyz789"
}
```

### Use case 3: GitHub Actions trigger for automated testing

**Scenario:** A team wants to automatically re-run their agent's test suite whenever issue detection finds a new problem cluster. If the tests still pass, maybe the issue is a false positive. If they fail, the team knows they have a real problem.

**What they configure:**

```python
client.create_webhook(
    events=["trace_issue.detected"],
    url="https://api.github.com/repos/org/my-agent/dispatches",
    filter_config={
        "experiment_ids": ["staging-agent"],
    },
    # The webhook payload is forwarded as-is; the GitHub Actions workflow
    # parses it and runs the appropriate test suite
)
```

**What happens:** MLflow's issue detection runs its 5-stage pipeline (triage, analysis, clustering, annotation, summarization) and identifies a new issue cluster: "Tool call failures in search_documents — 14 traces affected, severity: critical, category: execution." MLflow fires a webhook to GitHub, which triggers the repository's test workflow. The workflow runs the agent's test suite with extra focus on the document search tool.

If tests pass, the issue gets logged but not escalated. If tests fail, the workflow opens a GitHub issue linking back to the MLflow issue cluster.

### Use case 4: Custom dashboard for agent fleet monitoring

**Scenario:** A platform team manages 30 agents across different departments. They want a single dashboard showing the health of all agents in real time — not by polling MLflow's API, but by receiving events as they happen and aggregating them.

**What they configure:**

```python
# One webhook for all assessment events across all experiments
client.create_webhook(
    events=["trace_assessment.created"],
    url="https://internal-dashboard.example.com/mlflow-events",
)

# A separate webhook for critical issues only
client.create_webhook(
    events=["trace_issue.detected"],
    url="https://internal-dashboard.example.com/mlflow-issues",
)
```

**What happens:** Every time a scorer posts an assessment on any trace in any experiment, the dashboard receives the event. The dashboard aggregates these into per-agent health scores, trend charts, and alerting thresholds. When issue detection finds a new problem, the dashboard highlights the affected agent in red.

This is a high-volume use case — the `trace_assessment.created` event fires on every assessment. For a fleet of 30 agents processing thousands of requests per day, this could mean tens of thousands of webhook deliveries daily. The dashboard is built to handle this volume, and the team accepts the load tradeoff for real-time visibility.

### Use case 5: Triggering Phase 2's improvement workflow

**Scenario:** A team has Phase 2's improvement workflow set up but wants it triggered automatically when quality drops — not on a schedule.

**What they configure:**

```python
# Webhook triggers their CI endpoint, which calls the improvement workflow
client.create_webhook(
    events=["trace_assessment.threshold_breach"],
    url="https://ci.example.com/trigger-improvement-analysis",
    filter_config={
        "experiment_ids": ["prod-agent"],
        "scorer_name": "correctness",
        "threshold": 0.75,
        "direction": "below",
        "cooldown_seconds": 3600,
    },
)
```

**What their CI endpoint does:**

```python
# Receives the webhook, triggers improvement analysis
@app.post("/trigger-improvement-analysis")
def handle_webhook(payload):
    mlflow.genai.analyze_for_improvements(
        experiment_id=payload["experiment_id"],
        analysis_mode="llm",
    )
```

This creates a closed loop: quality drops → webhook fires → improvement analysis runs → suggestions appear in the MLflow UI → engineer reviews and fixes. The webhook is the bridge between Phase 1 (detection) and Phase 2 (remediation).

## Detailed design

### New webhook event types

| Event | Fires when | Typical volume |
|---|---|---|
| `trace_assessment.threshold_breach` | An automatic scorer produces a score that crosses a user-defined threshold | Low (filtered by threshold + cooldown) |
| `trace_assessment.created` | Any new assessment is posted on a trace | High (one per scorer per trace) |
| `trace_issue.detected` | Issue detection identifies a new issue cluster | Low (issue clusters are aggregated) |
| `trace_issue.updated` | An existing issue's severity or affected trace count changes significantly | Low |
| `trace.error` | A trace completes with an error status | Variable (depends on agent health) |
| `scorer.status_changed` | An automatic scorer starts, stops, or encounters an error | Rare |

The "Typical volume" column helps users choose the right event for their use case. `trace_assessment.created` is a firehose — useful for dashboards, not useful for PagerDuty. `trace_assessment.threshold_breach` with a cooldown is what most teams want for alerting.

### Threshold-based filtering

The `trace_assessment.threshold_breach` event requires filter configuration to avoid webhook storms when quality degrades broadly:

```python
{
    "scorer_name": "correctness",      # which scorer to watch
    "threshold": 0.7,                  # the boundary value
    "direction": "below",              # "below" or "above"
    "window_size": 10,                 # number of traces to average over (optional)
    "cooldown_seconds": 3600,          # minimum time between firings (optional)
}
```

- `window_size` enables rolling-average thresholds rather than single-trace spikes. Without it, a single bad trace fires the webhook even if the overall trend is fine. With `window_size: 10`, the webhook only fires when the average of the last 10 traces crosses the threshold — filtering out noise.
- `cooldown_seconds` prevents duplicate notifications when quality is consistently low. Without it, every trace that scores below threshold fires the webhook. With `cooldown_seconds: 3600`, the webhook fires once per hour at most — enough to know there's a problem without flooding the channel.
- Both are optional — omitting them gives per-trace, immediate notifications, which is appropriate for low-volume agents or critical use cases where every failure matters.

### Webhook payloads

Payloads follow the existing MLflow webhook format (Standard Webhooks spec, HMAC-SHA256 signed) with trace-specific fields.

#### `trace_assessment.threshold_breach`

```json
{
    "event": "trace_assessment.threshold_breach",
    "timestamp": "2026-07-27T15:30:00Z",
    "experiment_id": "12345",
    "trace_id": "tr-abc123",
    "scorer_name": "correctness",
    "score": 0.45,
    "threshold": 0.7,
    "rolling_average": 0.62,
    "trace_url": "https://mlflow.example.com/experiments/12345/traces/tr-abc123"
}
```

#### `trace_issue.detected`

```json
{
    "event": "trace_issue.detected",
    "timestamp": "2026-07-27T15:35:00Z",
    "experiment_id": "12345",
    "issue_id": "iss-xyz789",
    "issue_title": "Tool call failures in search_documents",
    "severity": "critical",
    "category": "execution",
    "affected_trace_count": 14,
    "sample_trace_ids": ["tr-abc123", "tr-def456", "tr-ghi789"],
    "issue_url": "https://mlflow.example.com/experiments/12345/issues/iss-xyz789"
}
```

#### `trace.error`

```json
{
    "event": "trace.error",
    "timestamp": "2026-07-27T15:32:00Z",
    "experiment_id": "12345",
    "trace_id": "tr-err456",
    "error_type": "ModelEndpointError",
    "error_message": "The model 'gpt-4o-mini' does not exist or you do not have access to it.",
    "span_count": 3,
    "trace_url": "https://mlflow.example.com/experiments/12345/traces/tr-err456"
}
```

#### `trace_assessment.created`

```json
{
    "event": "trace_assessment.created",
    "timestamp": "2026-07-27T15:30:01Z",
    "experiment_id": "12345",
    "trace_id": "tr-abc123",
    "scorer_name": "correctness",
    "score": 0.92,
    "assessment_source": "automatic",
    "trace_url": "https://mlflow.example.com/experiments/12345/traces/tr-abc123"
}
```

#### `scorer.status_changed`

```json
{
    "event": "scorer.status_changed",
    "timestamp": "2026-07-27T15:00:00Z",
    "experiment_id": "12345",
    "scorer_name": "correctness",
    "previous_status": "running",
    "new_status": "error",
    "error_message": "AI Gateway rate limit exceeded",
    "scorer_url": "https://mlflow.example.com/experiments/12345/scorers"
}
```

### Internal event bus

Rather than continuing the pattern of inline `deliver_webhook()` calls in each handler, this RFC introduces a lightweight internal event bus. This decouples event emission from webhook delivery and makes it straightforward to add new event sources without modifying handler code.

```python
from mlflow.events import emit_event

# In the scorer pipeline — when an assessment is posted
emit_event("trace_assessment.created", {
    "experiment_id": experiment_id,
    "trace_id": trace_id,
    "scorer_name": scorer_name,
    "score": score,
})

# The threshold check runs after the assessment is posted
if score < configured_threshold:
    emit_event("trace_assessment.threshold_breach", {
        "experiment_id": experiment_id,
        "trace_id": trace_id,
        "scorer_name": scorer_name,
        "score": score,
        "threshold": configured_threshold,
    })
```

The webhook delivery system subscribes to these events. Other internal subscribers (future: improvement workflow, alerting, audit logging) can also subscribe without touching the event-emitting code.

The event bus is internal to the MLflow server process — it is not exposed as a public API. Its purpose is architectural: decouple producers from consumers. It's a simple publish-subscribe within the process, not a distributed message queue.

### How the event bus works in the request lifecycle

Here's what happens when a trace is created and scored, step by step:

1. **Agent sends trace to MLflow.** The trace is stored in the database with its spans, inputs, and outputs.
2. **Automatic scorer evaluates the trace.** The scorer (e.g., correctness judge) runs against the trace and produces a score. This is existing behavior — unchanged.
3. **Scorer posts the assessment.** The assessment (scorer name, score, rationale) is written to the database. This is existing behavior — unchanged.
4. **Event emission (new).** After the assessment is written, the scorer pipeline calls `emit_event("trace_assessment.created", ...)`. If the score crosses a configured threshold, it also calls `emit_event("trace_assessment.threshold_breach", ...)`.
5. **Webhook delivery (new).** The event bus notifies the webhook delivery subscriber. The subscriber checks which webhooks are registered for this event type, applies filter matching (experiment ID, scorer name, threshold, cooldown), and enqueues deliveries for matching webhooks.
6. **Async delivery (existing infrastructure).** The existing `ThreadPoolExecutor` picks up the enqueued deliveries and makes the HTTP POST calls with HMAC signing, retry logic, and SSRF protection. This is the same delivery engine used by model registry webhooks today.

Steps 1-3 are unchanged. Steps 4-6 are new but use existing infrastructure for the delivery itself. The net addition is: event emission points + event bus + filter matching logic.

### Integration with existing webhook infrastructure

The new event types reuse all existing webhook infrastructure:

- Same `Webhook` entity model (extended with new event type enum values)
- Same CRUD API (`create_webhook`, `list_webhooks`, `update_webhook`, `delete_webhook`, `test_webhook`)
- Same delivery engine (thread pool, retry, HMAC signing, SSRF protection)
- Same Standard Webhooks payload format

The only additions are:
1. New event type enum values
2. The `filter_config` field on webhook entities (for threshold-based filtering)
3. Event emission points in the scorer and issue detection pipelines
4. The internal event bus abstraction
5. Payload templates for each new event type

### Data model changes

Extend the `webhooks` table:

```sql
ALTER TABLE webhooks ADD COLUMN filter_config TEXT;
-- JSON blob for threshold configuration, nullable
-- Only used by trace_assessment.threshold_breach events
-- Example: {"scorer_name": "correctness", "threshold": 0.7, "direction": "below",
--           "window_size": 10, "cooldown_seconds": 3600}
```

Add a cooldown tracking table:

```sql
CREATE TABLE webhook_cooldowns (
    webhook_id VARCHAR(255) NOT NULL,
    event_type VARCHAR(255) NOT NULL,
    last_fired_at TIMESTAMP NOT NULL,
    PRIMARY KEY (webhook_id, event_type)
);
```

Add a rolling average tracking table (for `window_size` support):

```sql
CREATE TABLE webhook_rolling_scores (
    webhook_id VARCHAR(255) NOT NULL,
    scorer_name VARCHAR(255) NOT NULL,
    experiment_id VARCHAR(255) NOT NULL,
    scores JSON NOT NULL,  -- circular buffer of recent scores
    updated_at TIMESTAMP NOT NULL,
    PRIMARY KEY (webhook_id, scorer_name, experiment_id)
);
```

## Drawbacks

- **Webhook volume.** Trace events fire much more frequently than model registry events. Without careful filtering (thresholds, cooldowns, sampling), webhook volume could become problematic. The threshold and cooldown mechanisms mitigate this, but users who configure `trace_assessment.created` on a high-traffic experiment will generate significant load. The "Typical volume" column in the event type table helps users make informed choices.

- **Event bus complexity.** Introducing an internal event bus adds an abstraction layer. The existing inline `deliver_webhook()` pattern is simpler, even if it doesn't scale well. However, the alternative — adding more inline calls — makes the codebase increasingly coupled and blocks future event consumers like the Phase 2 improvement workflow.

- **Backward compatibility of payloads.** Once webhook payloads are published, they become a contract. Changing fields or removing them in future versions would break consumers. The payload schemas should be versioned from the start.

- **Rolling average state.** The `window_size` feature requires storing recent scores per webhook per scorer per experiment. This is manageable for a small number of webhooks but could grow if many users configure threshold webhooks with rolling windows.

## Alternatives

### Continue with inline `deliver_webhook()` calls

Add `deliver_webhook()` calls directly in the scorer and issue detection handlers, matching the existing pattern.

**Pros:** No new abstraction, consistent with current codebase.
**Cons:** Increases coupling. Every new event source requires modifying handler code. No path to non-webhook consumers (alerting, improvement workflow) without duplicating the emission logic.

**Verdict:** Rejected. The event bus is a small investment that pays off as more event sources and consumers are added.

### Polling API instead of webhooks

Provide a REST endpoint that returns recent events, and let users poll it.

**Pros:** Simpler server-side. No delivery infrastructure needed.
**Cons:** Higher latency. Wasted requests when nothing has changed. Shifts complexity to the consumer. Doesn't align with MLflow's existing webhook-based approach for registry events.

**Verdict:** Rejected. Webhooks are the established pattern in MLflow and the right tool for push-based notifications.

### Only support `trace_issue.detected` (skip assessment-level events)

Limit new events to issue detection output, which is already aggregated and lower volume.

**Pros:** Lower risk of webhook storms. Simpler implementation.
**Cons:** Misses the most common request: "alert me when quality drops below X." Issue detection is useful but operates on a different timescale than per-trace scoring.

**Verdict:** Rejected. Assessment-level events with threshold filtering cover the primary use case.

## Adoption strategy

- No breaking changes. Purely additive to the existing webhook system.
- Feature flag: `MLFLOW_ENABLE_TRACE_WEBHOOKS` (defaults to `false` initially, flipped to `true` once stable)
- Existing webhook API endpoints gain new event type enum values; existing webhooks are unaffected
- Documentation updates to the webhook section of MLflow docs
- Example integrations (Slack notification, PagerDuty alert, GitHub Actions trigger) in the MLflow examples repo

## Open questions

1. **Should `trace.created` be a supported event type?** It would fire on every trace, which could be extremely high volume. The current proposal only includes assessment and issue events, which are lower frequency. However, some users may want a firehose event for custom processing.

2. **Event bus scope.** Should the internal event bus be designed as a general-purpose system that other MLflow subsystems can subscribe to (runs, artifacts, models), or kept narrowly scoped to trace webhook delivery? A broader scope means the existing 15 webhook events could also migrate to the bus, but increases the scope of this work.

3. **Filter configuration extensibility.** Should `filter_config` support more complex expressions beyond threshold/direction/window/cooldown? For example, filtering by trace tags, request metadata, or specific tool names. More flexibility means more complexity in the evaluation logic.

4. **Cooldown granularity.** Should cooldowns be per-webhook, per-webhook-per-experiment, or per-webhook-per-scorer? The current proposal is per-webhook-per-event-type, which may be too coarse for users with multiple experiments on one webhook.

5. **Payload versioning.** Should payloads include a `version` field from the start to allow backward-compatible evolution? Or should we follow the existing webhook payload convention (no version field) and rely on additive-only changes?

## Related RFCs

- [RFC-0002: Job Executor Plugins](https://github.com/mlflow/rfcs/tree/main/rfcs/0002-job-executor-plugins) — Phase 2 depends on this for async job execution, but Phase 1 does not.
- [Phase 2: Built-in Improvement Workflow](phase-2-improvement-workflow.md) — builds on the webhook events defined here as trigger mechanisms.
