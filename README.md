# Agent Improvement for MLflow

MLflow can already observe agents in production. Tracing captures every step of execution, [automatic evaluations](https://mlflow.org/docs/latest/genai/eval-monitor/automatic-evaluations/) run LLM judges on live traces, and [issue detection](https://mlflow.org/docs/latest/genai/eval-monitor/ai-insights/detect-issues/) clusters failures into named problems with severity and root-cause summaries. What is missing is what happens next. When quality drops, nothing notifies anyone, and the path from a detected issue to a fixed agent is entirely manual.

This proposal adds that missing half in two parts.

**Reading order:** start here for the overview and motivation, then read [Part 1](part-1-trace-webhooks.md) — the trace-aware webhook events RFC — and then [Part 2](part-2-improvement-workflow.md), the improvement workflow RFC that builds on it.

## Part 1: Trace-Aware Webhook Events

[part-1-trace-webhooks.md](part-1-trace-webhooks.md)

MLflow's webhook system currently supports [15 event types](https://mlflow.org/docs/latest/self-hosting/webhooks/), and every one of them belongs to the model registry, prompt registry, or gateway budgets. The observability side of MLflow cannot notify anyone of anything: an evaluation score can collapse, issue detection can find a critical problem, traces can start erroring, and the only way to find out is to open the UI.

Part 1 extends the existing webhook system with events for exactly those situations: an evaluation score crossing a threshold, issue detection finding or updating an issue, and traces completing with errors. It reuses the delivery infrastructure MLflow already ships (HMAC signing, retries, SSRF protection) and adds nothing else. This is the piece maintainers have already asked for, and it is useful on its own even if nothing from Part 2 is ever built.

## Part 2: Improvement Workflow

[part-2-improvement-workflow.md](part-2-improvement-workflow.md)

Part 2 is the full loop: a new **Improve** tab in the experiment UI. The user tells MLflow where the agent's code lives. When issue detection or an evaluation threshold flags a problem, the workflow analyzes the traces together with the source code, and a coding agent — driven through the [MLflow Assistant](https://mlflow.org/docs/latest/genai/getting-started/try-assistant/) and [MCP server](https://mlflow.org/docs/latest/genai/mcp/), which already integrate with harnesses like Claude Code — applies the fix and opens a pull request. A deprecated dependency that starts failing every trace becomes a PR the engineer reviews minutes later, with links back to the traces that triggered it. The fixed failure then becomes a regression eval so it cannot silently come back.

This gets more capable as MLflow's governance work lands. With the [MCP Registry (RFC-0004)](https://github.com/mlflow/rfcs/blob/main/rfcs/0004-mcp-registry/0004-mcp-registry.md), the [Skill Registry (PR #26)](https://github.com/mlflow/rfcs/pull/26), [Extended Skill Bundles (PR #27)](https://github.com/mlflow/rfcs/pull/27), and an eventual agent registry, MLflow will know which MCP servers, skills, and repos make up an agent. The improvement workflow can then diagnose which component an issue actually lives in and open the fix against the right one — an agent's skill, its MCP server, or its own code — instead of requiring the user to wire that mapping up by hand.

The fix itself is written by a coding agent, not by MLflow. [OpenCode](https://github.com/sst/opencode), an open-source coding agent, ships as the bundled default so the loop works out of the box, and the harness is pluggable for teams that already use Claude Code, Codex, or their own tooling. Inference always runs on the user's own model access — MLflow never runs managed inference for fixes, and nothing merges without a human review. The workflow rolls out in stages, starting read-only with diagnoses, and enables server-side fix execution once RFC-0002's remote executors provide isolation. Part 1 does not wait for any of it.

## User journeys

**Journey 1 — alerting, bring your own pipeline.** A team runs a support agent in production with automatic evaluations scoring correctness on sampled traces. They register a webhook: if the rolling correctness average drops below 0.7, notify their endpoint. One Tuesday a model deprecation breaks a tool call and scores collapse. The webhook fires within minutes, lands in PagerDuty, and the on-call engineer investigates with a direct link to the failing traces. What they do next is up to them — MLflow's job was to make the signal available.

**Journey 2 — full self-healing with a coding agent.** The same team connects their GitHub repo in the Improve tab. The same failure occurs, but this time the error events trigger the improvement workflow: it pulls the failing traces, correlates the error against the source, and identifies the deprecated dependency. A coding agent gets the diagnosis and the trace context, updates the dependency, and opens a pull request whose description links every affected trace. The engineer reviews and merges. The failure is added to an evaluation dataset, so the next run of the eval suite would catch any regression. Total human effort: one code review.

## Why now

Alerting on production eval scores is standard across the ecosystem. [LangSmith](https://docs.langchain.com/langsmith/alerts), [Langfuse](https://langfuse.com/docs/metrics/features/monitors), [Arize](https://arize.com/docs/ax/machine-learning/machine-learning/how-to-ml/monitors/configure-monitors/notifications-and-integrations), [Braintrust](https://www.braintrust.dev/docs/guides/automations), [Datadog LLM Observability](https://docs.datadoghq.com/llm_observability/monitoring/), and [Galileo](https://docs.galileo.ai/how-to-guides/basics/set-up-alerts-on-logs) all ship it. MLflow has none of it, and neither does [Databricks' managed MLflow monitoring](https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/production-monitoring).

The fix side is where the industry is converging right now. [LangSmith Engine](https://docs.langchain.com/langsmith/engine) detects recurring issues in production traces, diagnoses root cause against the connected source code, and proposes fixes as GitHub pull requests — but it is closed source, runs only on LangChain-managed inference, and is metered per scan. [Raindrop 2.0](https://www.raindrop.ai/blog/introducing-raindrop-2) launched under the banner "Self-Healing Agents": Raindrop detects and root-causes the failure, the customer's own coding agent pulls the context over MCP, fixes it, and opens the PR — and the company [raised $15M from Lightspeed](https://www.prnewswire.com/news-releases/raindrop-raises-15-million-to-detect-critical-ai-agent-failures-302628853.html) with Vercel, Replit, and Speak among its customers.

No open-source platform ships this loop. MLflow already has the tracing, the online judges, the issue detection, the prompt registry, and an Assistant that drives coding agents. It is the best-positioned open-source project to be first, and most of the work is connecting pieces that already exist.
