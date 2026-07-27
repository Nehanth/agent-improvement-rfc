# Agent Improvement RFC

**RFC: Agent Improvement — Trace-Driven Webhooks and Self-Improving Workflows for MLflow**

## Overview

This RFC proposes adding agent improvement capabilities to MLflow in two phases:

- **[Phase 1: Trace-Aware Webhook Events](phase-1-webhooks.md)** — Extend MLflow's webhook system to cover trace and evaluation events, enabling users to trigger external remediation pipelines when quality degrades.

- **[Phase 2: Built-in Improvement Workflow](phase-2-improvement-workflow.md)** — Provide an optional guided improvement workflow that analyzes traces, surfaces actionable suggestions, and can trigger a code agent to produce fixes.

## Motivation

MLflow already provides strong primitives for observing agent behavior: tracing captures every step of execution, automatic scorers evaluate quality continuously, and issue detection surfaces problems across sessions. However, there is a gap between **observing** that something is wrong and **acting** on it.

We consistently hear from customers that users collect traces but don't know what to do with them. The pieces to close this loop are largely in place — what's missing is the connective tissue between detection and remediation.

## Phased Approach

Phase 1 ships independently and is not blocked on any other RFC. It provides the webhook foundation that enables both external integrations and the built-in workflow in Phase 2.

Phase 2 depends on [RFC-0002: Job Executor Plugins](https://github.com/mlflow/rfcs/tree/main/rfcs/0002-job-executor-plugins) for scalable async execution. It is enhanced by (but not blocked on) [RFC-0008: Skill Registry](https://github.com/mlflow/rfcs/pull/26) and [RFC-0009: Extended Skill Bundles](https://github.com/mlflow/rfcs/pull/27) for agent metadata.

## Related Work

- [MLflow Automatic Issue Detection](https://mlflow.org/docs/latest/genai/eval-monitor/ai-insights/detect-issues/) — existing building block for the first step of the analysis pipeline
- [RFC-0002: Job Executor Plugins](https://github.com/mlflow/rfcs/tree/main/rfcs/0002-job-executor-plugins) — scalable job execution framework
- [RFC-0008: Skill Registry (PR #26)](https://github.com/mlflow/rfcs/pull/26) — governed registry for agent skills
- [RFC-0009: Extended Skill Bundles (PR #27)](https://github.com/mlflow/rfcs/pull/27) — extending bundles to non-skill content (agents, MCP servers, hooks)
- [Docker and Kubernetes Job Executors (PR #3)](https://github.com/mlflow/rfcs/pull/3) — remote job execution plugins
