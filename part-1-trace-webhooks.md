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



### Who benefits

- **Teams running agents in production** get paged when quality drops instead of finding out from users.
- **Platform teams** can route quality events into the alerting and incident tooling they already operate.
- **Anyone building automation** (CI triggers, remediation pipelines, the improvement workflow proposal) gets a supported trigger instead of polling.



### Out of scope

- Remediation, fix generation, and improvement workflows.
- New scorer types or changes to how automatic evaluations and issue detection run.
- Changes to the 15 existing webhook event types or to the delivery engine.
- A full alerting product: monitor dashboards, packaged channel integrations, anomaly detection. The existing webhook settings UI is extended minimally (see UI section), but the larger product remains future work.
- Packaged channel integrations such as Slack or PagerDuty apps. The generic webhook covers these.



## Detailed design



### New event types


| Event                                 | Emitted when                                                                                               |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `trace_assessment.threshold_breached` | An automatic evaluation writes an assessment whose value or rolling average crosses a configured threshold |
| `trace_issue.created`                 | An issue detection run produces a new issue                                                                |
| `trace_issue.updated`                 | An existing issue's severity or lifecycle state changes                                                    |
| `trace.errored`                       | A trace is logged with state `ERROR`                                                                       |


The issue events are low-volume because issues are clustered aggregates. The threshold event is bounded by its filter and cooldown. `trace.errored` tracks agent health and can spike during an incident, so cooldowns apply to it as well.

A per-assessment event that fires on every judge score is deliberately not included. It would fire once per judge per sampled trace, which is a volume profile unlike any existing webhook event, and its main use case (feeding external dashboards) is served by querying the tracking API. It can be added later if there is demand.

Webhook events are validated against fixed entity and action lists in the entity model, so this proposal adds three entities (`trace`, `trace_assessment`, `trace_issue`) and two actions (`errored`, `threshold_breached`) to those lists, along with a typed payload class per event following the existing pattern.

### What triggers each event

This proposal adds no background services: no scheduler, no monitor, no process watching the database. Each event is sent by code MLflow already runs, at the moment that code saves something.

**`trace_assessment.threshold_breached` fires when a judge score is saved and trips a rule.** Automatic evaluations already run a scoring job inside the server: it picks up new traces, runs the LLM judges on a sample, and saves each score. This RFC adds one step right after that save — look up the webhook rules for this experiment and assessment, and if the new score or its rolling average crosses the threshold, send the event. Because the check rides the scoring job, alerts are only as fresh as the scoring behind them: latency is the scoring cadence plus delivery. This also holds up as the job framework ([RFC-0002](https://github.com/mlflow/rfcs/blob/main/rfcs/0002-job-executor-plugins/0002-job-executor-plugins.md)) evolves. Whether scoring runs inside the server or, once the [Docker and Kubernetes executors](https://github.com/mlflow/rfcs/pull/3) land, in its own container, the score is saved back through the server — and the rule check and webhook send happen there, so webhook secrets never leave the server and behavior is identical either way.

**`trace_issue.created` and `trace_issue.updated` fire when a detection run saves its findings.** A detection run ends by writing what it found: each new issue sends `created`, each changed issue sends `updated`, and a run that found nothing sends nothing. The events are tied to the end of the run, not to the button that started it. So when detection is eventually started by an API call or a schedule instead of a person, the same events fire with no changes — which is exactly when they matter most, since a person pressing the button sees the findings on screen and an unattended run does not.

**`trace.errored` fires when a failed trace is saved.** An agent's run fails, its trace arrives at the server marked `ERROR`, and saving that trace sends the event. Successful traces send nothing, and the cooldown means an agent failing on every request during an incident produces one notification rather than hundreds.

This is the same firing model as the existing 15 events: the code that saves the change is the code that sends the notification.



### Threshold configuration

Webhooks today have no filtering at all — a webhook matches on event subscription and nothing else. That is fine for registry events, where every event is a deliberate human action. It does not work for `trace_assessment.threshold_breached`, which would otherwise fire on every low score during an incident. The `filter_config` field is the new capability this RFC adds to the delivery path:

```python
{
    "experiment_ids": ["12345"],       # required scope
    "assessment_name": "correctness",  # which assessment to watch
    "threshold": 0.7,
    "direction": "below",              # "below" or "above"
    "window_size": 10,                 # optional: rolling average over last N values
    "cooldown_seconds": 1800,          # optional: minimum seconds between firings
}
```

`window_size` triggers on a rolling average rather than a single score, which matters because judge scores on individual traces are noisy. `cooldown_seconds` stops repeat firing while quality remains degraded. Both are optional; without them the rule fires per assessment, which is reasonable for low-volume experiments. Windowed rules require the server to keep a small amount of state per rule (the last-fired time and recent values); the storage shape is an implementation detail of the SQL backend the webhook system already requires.

Threshold rules could live in three places:


|                         | A: `filter_config` on the webhook      | B: separate alert-rule entity | C: configuration on the registered judge |
| ----------------------- | -------------------------------------- | ----------------------------- | ---------------------------------------- |
| New API surface         | One nullable field                     | New entity and CRUD API       | Judge API takes on alerting concerns     |
| One rule, many channels | Requires duplicating the rule          | Natural                       | Unclear                                  |
| Many rules, one webhook | Not supported                          | Natural                       | Not applicable                           |
| Migration path          | Rule schema can be lifted into B later | —                             | Hard to reverse                          |


This RFC proposes A. It is the smallest additive change, it matches how webhooks are already configured, and it does not close the door on B: if users later need one rule fanning out to several channels, the same rule schema moves into a dedicated entity. C couples evaluation to alerting and is not pursued.

### Payloads

Two further examples:

```json
{
    "entity": "trace_issue",
    "action": "created",
    "timestamp": "2026-08-04T16:00:00Z",
    "data": {
        "experiment_id": "12345",
        "issue_id": "iss-7f3a",
        "title": "Tool call failures in search_documents",
        "severity": "high",
        "category": "execution",
        "affected_trace_count": 14,
        "summary": "search_documents fails with connection errors; agent answers without sources."
    }
}
```

```json
{
    "entity": "trace",
    "action": "errored",
    "timestamp": "2026-08-04T16:02:11Z",
    "data": {
        "experiment_id": "12345",
        "trace_id": "tr-err456",
        "error": "The model 'gpt-4o-mini' does not exist or you do not have access to it."
    }
}
```

Payloads carry identifiers and summary fields only. Consumers fetch full traces or issues through the tracking API. This keeps payloads small and avoids sending trace content to webhook endpoints by default.

Everything else about delivery — the webhook API, signing, retries, the protections on outbound requests, and the async delivery workers — is reused exactly as it works today.

### UI

MLflow's settings include a webhooks management page ([added March 2026](https://github.com/mlflow/mlflow/pull/21483)) where webhooks are created, edited, and tested, and the AI Gateway's Budgets page already reuses that component filtered to budget events — so extending it per event type is an established pattern. Two additions make the new events usable without touching the Python API:

1. **The webhook form supports the new events.** The four trace events appear in the event picker, and selecting the threshold event reveals a form for the rule — judge name, threshold, direction, and the optional window and cooldown — instead of requiring hand-written configuration.
2. **A "set up alert" entry point on the experiment page.** When an experiment has automatic evaluations running, the user has already told MLflow which judge matters to them. The experiment view offers to create an alert for it, pre-filled with that judge's name and a default threshold, so going from "scoring is on" to "someone gets notified when scores drop" is one step rather than a trip to the settings page and the docs.

Both are thin layers over the same webhook API; there is no separate alerting system behind the UI.

## Drawbacks

The webhook system is experimental, requires a SQL backend, and only exists in self-hosted open-source MLflow — managed services such as Databricks-hosted MLflow do not support webhooks, so none of these events would reach users there. This RFC therefore deepens a commitment to a subsystem that has not stabilized and that not every MLflow user can access. It can equally be argued that trace events are the workload that justifies stabilizing it.

Registry events fire on human actions; trace events fire on production traffic. Filters and cooldowns bound the volume, but a webhook on `trace.errored` for a high-traffic failing agent will still generate meaningful load during an incident.

Webhook delivery is not guaranteed. If the receiving endpoint is down, MLflow retries the call a few times and then gives up — the event is dropped, and no record of the failure is kept anywhere. For the existing registry events that is acceptable, because a missed notification loses nothing: the model version it announced still exists in the registry. For these events it is a sharper problem, because a dropped event is a missed alert about a live quality problem, and nobody will know it was missed. Building guaranteed delivery (a persistent queue, a delivery history, redelivery) is beyond this RFC's scope, so teams for whom a missed alert is unacceptable should also poll the API periodically as a backstop.

Windowed threshold rules are the first webhook feature that requires the server to keep state between deliveries, and published payloads become a contract whose fields cannot later be removed.

# Alternatives



### 1. A polling API for events

Simpler on the server, but it pushes latency and scheduling complexity onto every consumer, and MLflow already chose push delivery for registry events.

### 2. Export scores to an external metrics system

Assessment values could be exported to a metrics stack and alerting configured there. This works for teams that already run one, but it loses MLflow-domain context such as trace ids and issue summaries, does not cover issue events, and assumes infrastructure many self-hosted users do not have.

### 3. Ship only the issue events

Simpler and lower-volume, but the most common need is alerting when a score drops below a threshold, which is an assessment-level concern. Issue detection also runs on demand rather than continuously, so it cannot substitute for threshold alerts.

### 4. Build a full alerting product

Other platforms ship complete alerting systems: alerts with their own state and history, built-in Slack and PagerDuty integrations, monitors that run on a schedule and can fire when data stops arriving entirely. MLflow could head in that direction too, but it is a much bigger project, and every piece of it would sit on top of the events proposed here. This RFC keeps its scope to the events and a simple filter. If a full alerting system is wanted later, nothing here is wasted — it is the required first step.

# Adoption strategy

The change is purely additive, gated behind a feature flag until the event schemas have survived real usage. Documentation lands on the existing webhooks page, with worked examples for the common consumers: a Slack notification, a PagerDuty alert, and a GitHub Actions trigger.

# Open questions

1. Should threshold rules become a first-class alert-rule entity once users want one rule fanning out to multiple channels, and does `filter_config` migrate or coexist at that point?
2. Should the issue endpoints be stabilized and documented as part of this work? Detection runs and issue search already exist as internal UI endpoints backed by proto definitions, but they are not part of the documented API. The issue events reference issue ids, so consumers need a supported way to resolve them.
3. An on-write threshold rule can never fire if nothing writes: if an agent stops producing traces entirely, no assessments are written and no alert fires. Should threshold rules also support a scheduled or no-data condition to catch this?
4. Is there demand for a per-assessment firehose event, and would it need its own sampling controls?
5. Cooldown granularity: per rule, or per rule and experiment? The proposal starts with per rule.

