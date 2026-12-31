# observability

Metrics, traces and alerts for the platform and its tenants.

> **Status:** planned (Phase 4).

## What will live here

- Prometheus and Grafana, from the `kube-prometheus-stack` chart
- A gateway dashboard: requests, errors, latency, tokens and cost, by team and model
- OpenTelemetry tracing for the agent: request, model call, tool call
- One availability SLO and one latency SLO, with alerts on error budget burn and daily spend

## Done when

- One trace shows which step was slow.
- A simulated outage fires the SLO alert.
