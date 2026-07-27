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

## Detailed design

### New webhook event types

| Event | Fires when |
|---|---|
| `trace_assessment.threshold_breach` | An automatic scorer produces a score that crosses a user-defined threshold |
| `trace_assessment.created` | Any new assessment is posted on a trace |
| `trace_issue.detected` | Issue detection identifies a new issue cluster |
| `trace_issue.updated` | An existing issue's severity or affected trace count changes significantly |
| `trace.error` | A trace completes with an error status |
| `scorer.status_changed` | An automatic scorer starts, stops, or encounters an error |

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

- `window_size` enables rolling-average thresholds rather than single-trace spikes
- `cooldown_seconds` prevents duplicate notifications when quality is consistently low
- Both are optional — omitting them gives per-trace, immediate notifications

### Webhook payload

Payloads follow the existing MLflow webhook format (Standard Webhooks spec, HMAC-SHA256 signed) with trace-specific fields:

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

For `trace_issue.detected`:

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

### Internal event bus

Rather than continuing the pattern of inline `deliver_webhook()` calls in each handler, this RFC introduces a lightweight internal event bus. This decouples event emission from webhook delivery and makes it straightforward to add new event sources without modifying handler code.

```python
from mlflow.events import emit_event

# In the scorer pipeline
emit_event("trace_assessment.threshold_breach", {
    "experiment_id": experiment_id,
    "trace_id": trace_id,
    "scorer_name": scorer_name,
    "score": score,
    "threshold": configured_threshold,
})
```

The webhook delivery system subscribes to these events. Other internal subscribers (future: improvement workflow, alerting, audit logging) can also subscribe without touching the event-emitting code.

The event bus is internal to the MLflow server process — it is not exposed as a public API. Its purpose is architectural: decouple producers from consumers.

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

### Data model changes

Extend the `webhooks` table:

```sql
ALTER TABLE webhooks ADD COLUMN filter_config TEXT;
-- JSON blob for threshold configuration, nullable
-- Only used by trace_assessment.threshold_breach events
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

## Drawbacks

- **Webhook volume.** Trace events fire much more frequently than model registry events. Without careful filtering (thresholds, cooldowns, sampling), webhook volume could become problematic. The threshold and cooldown mechanisms mitigate this, but users who configure `trace_assessment.created` on a high-traffic experiment will generate significant load.

- **Event bus complexity.** Introducing an internal event bus adds an abstraction layer. The existing inline `deliver_webhook()` pattern is simpler, even if it doesn't scale well. However, the alternative — adding more inline calls — makes the codebase increasingly coupled.

- **Backward compatibility of payloads.** Once webhook payloads are published, they become a contract. Changing fields or removing them in future versions would break consumers.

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

## Related RFCs

- [RFC-0002: Job Executor Plugins](https://github.com/mlflow/rfcs/tree/main/rfcs/0002-job-executor-plugins) — Phase 2 depends on this for async job execution, but Phase 1 does not.
- [Phase 2: Built-in Improvement Workflow](phase-2-improvement-workflow.md) — builds on the webhook events defined here as trigger mechanisms.
