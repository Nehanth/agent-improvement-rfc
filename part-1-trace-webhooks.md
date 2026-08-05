---
start_date: 2026-07-28
mlflow_issue:
rfc_pr:
---

# Trace-Aware Webhook Events

# Summary

MLflow's webhook system supports 15 event types, and all of them belong to the model registry, prompt registry, or AI Gateway budgets. The tracking side emits nothing. Automatic evaluations score production traces and issue detection clusters failures, but the results sit in the database until someone opens the UI.

This RFC adds webhook events for the observability side: an evaluation score crossing a user-defined threshold, issue detection creating or updating an issue, and a trace completing in an error state. The existing webhook API and delivery engine are reused without changes. The additions are the new event types, a filter configuration for thresholds, and the emission points.

What consumers do with the events is up to them. The same event can drive a Slack message, a PagerDuty page, a CI run, or an automated remediation pipeline. A separate proposal builds a guided improvement workflow on top of these events, but this RFC stands on its own.

# Basic example

```python
from mlflow import MlflowClient

client = MlflowClient()

# Notify an endpoint when the rolling correctness average on sampled
# production traces drops below 0.7
client.create_webhook(
    name="prod-quality-alert",
    url="https://ops.example.com/mlflow/quality",
    events=["trace_assessment.threshold_breached"],
    filter_config={
        "experiment_ids": ["12345"],
        "assessment_name": "correctness",
        "threshold": 0.7,
        "direction": "below",
        "window_size": 10,
        "cooldown_seconds": 1800,
    },
    secret="my-signing-secret",
)
```

The payload follows the same envelope every existing webhook uses (`entity`, `action`, `timestamp`, `data`):

```json
{
    "entity": "trace_assessment",
    "action": "threshold_breached",
    "timestamp": "2026-08-04T15:30:00Z",
    "data": {
        "experiment_id": "12345",
        "trace_id": "tr-abc123",
        "assessment_name": "correctness",
        "value": 0.45,
        "rolling_average": 0.62,
        "threshold": 0.7,
        "window_size": 10
    }
}
```

## Motivation

### The problem

MLflow already runs the expensive half of production quality monitoring. Automatic evaluations execute LLM judges server-side on sampled live traces and write the results as assessments. Issue detection analyzes traces and produces clustered issues with severity and root-cause summaries. Both answer the question "is my agent degrading, and why." Neither can tell anyone the answer.

This creates three problems:

1. **Quality regressions are discovered late.** A judge score can collapse at 2am, and the team finds out whenever someone next opens the experiment page. The time between "MLflow knew" and "a human knew" is unbounded.
2. **The evaluation spend is underused.** Users pay for judge inference on production traces, then poll a UI to see the results. The scores exist at the exact moment they are written; there is no way to act on them at that moment.
3. **No automation can be built on top.** Teams that want to react to quality signals — re-run a test suite, open a ticket, trigger an analysis — have nothing to hook into. The webhook system exists, but none of its events cover traces, assessments, or issues.

### User journeys

#### Get alerted when production quality drops

A team runs a support agent in production with automatic evaluations scoring correctness on sampled traces.

1. Create a webhook with a threshold rule (the basic example above), or use the UI: MLflow's settings already include a webhooks management page where the new events appear in the event picker, with a form for the threshold rule instead of hand-written configuration.

   **UI path:** the experiment page offers **Set up alert** whenever automatic evaluations are running, pre-filled with the registered judge's name and a default threshold — one step from "scoring is on" to "someone gets notified when scores drop."

2. One Tuesday, a model deprecation breaks a tool call and correctness scores collapse. When the rolling average of the last 10 scores drops below 0.7, MLflow sends the webhook. The team's Slack channel shows:

   ```
   MLflow quality alert
   Experiment: prod-support-agent
   correctness: 0.45 (rolling average 0.62, threshold 0.70)
   View traces: https://mlflow.example.com/experiments/12345/traces
   ```

3. The engineer clicks through to the failing traces and investigates. What happens next is up to the team — the webhook's job was to make the signal available within minutes instead of whenever someone next looked.

The `window_size` option triggers on a rolling average rather than a single score, because judge scores on individual traces are noisy. `cooldown_seconds` stops repeat firing while quality stays degraded — a bad hour becomes one or two notifications, not hundreds. Both are optional; without them the rule fires per assessment, which suits low-traffic experiments.

#### Page the on-call when the agent starts erroring

A financial services team runs a trade reconciliation agent. If it fails, trades do not reconcile, and that is a compliance problem — they need a page, not a Slack message.

1. Create a webhook on the error event, pointed at PagerDuty:

   ```python
   client.create_webhook(
       name="reconciliation-agent-errors",
       url="https://events.pagerduty.com/v2/enqueue",
       events=["trace.errored"],
       filter_config={"experiment_ids": ["trade-reconciliation"], "cooldown_seconds": 300},
   )
   ```

2. The agent's runs start failing, and each trace arrives at the server marked with state `ERROR`. MLflow fires the webhook:

   ```json
   {
       "entity": "trace",
       "action": "errored",
       "timestamp": "2026-08-04T16:02:11Z",
       "data": {
           "experiment_id": "trade-reconciliation",
           "trace_id": "tr-err456",
           "error": "Connection refused: reconciliation-service:8080"
       }
   }
   ```

3. The on-call engineer is paged with a direct link to the failing execution. The cooldown means an agent failing on every request produces one page, not hundreds.

#### Wire issue detection into the team's own automation

A team wants their test suite re-run whenever issue detection finds a new problem cluster, to check whether it reproduces outside production.

1. Create a webhook on `trace_issue.created`, pointed at a CI endpoint (a GitHub Actions dispatch URL, for example).
2. When a detection run completes and writes a new issue — say "tool call failures in `search_documents`, 14 traces affected, severity high" — the event carries the issue id, title, severity, and affected-trace count. The CI job runs the relevant tests and posts its result back on the team's tracking issue.
3. A run that finds nothing sends nothing. Silence means "ran, found nothing new."

### How the events fire

This proposal adds no background services: no scheduler, no monitor, no process watching the database. Each event is sent by code MLflow already runs, at the moment that code saves something — which is the same firing model the existing 15 events use.

**`trace_assessment.threshold_breached` fires when a judge score is saved and trips a rule.** Automatic evaluations already run a scoring job inside the server: it picks up new traces, runs the LLM judges on a sample, and saves each score. This RFC adds one step right after that save — check the webhook rules for this experiment and assessment, and send the event if the score or its rolling average crosses the threshold. Alerts are therefore only as fresh as the scoring behind them: latency is the scoring cadence plus delivery. This also holds up as the job framework ([RFC-0002](https://github.com/mlflow/rfcs/blob/main/rfcs/0002-job-executor-plugins/0002-job-executor-plugins.md)) evolves — whether scoring runs inside the server process or, once the [Docker and Kubernetes executors](https://github.com/mlflow/rfcs/pull/3) land, in its own container, the score is saved back through the server, and that is where the rule check and the webhook send happen. Webhook secrets never leave the server.

**`trace_issue.created` and `trace_issue.updated` fire when a detection run saves its findings.** The events hang off the end of the run, not the button that started it — so when detection is eventually started by an API call or a schedule instead of a person, the same events fire with no changes.

**`trace.errored` fires when a failed trace is saved.** Successful traces send nothing.

A per-assessment event that fires on every judge score is deliberately not included: it would fire once per judge per sampled trace, a volume profile unlike any existing webhook event, and dashboards that want a firehose are better served by querying the tracking API.

### Out of scope

- Remediation, fix generation, and improvement workflows.
- New scorer types or changes to how automatic evaluations and issue detection run.
- Changes to the 15 existing webhook event types or to the delivery engine.
- A full alerting product: alert entities with state and history, native Slack and PagerDuty integrations, monitors that run on a schedule. Every piece of one would sit on top of these events, so the events ship first.

# Open questions

1. Should alert rules be configured on each webhook (the smallest change, matching how webhooks work today), or become their own concept that a user defines once and points at several destinations — Slack and PagerDuty from one rule?
2. Should an alert also fire when data stops arriving entirely? An agent that produces no traces at all is arguably the worst failure, and a rule that only evaluates when scores are written stays silent through it.
3. Should the issue detection endpoints be stabilized and documented as part of this work, so consumers of the issue events have a supported way to look up the issues they reference?
