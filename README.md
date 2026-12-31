# ai-platform-lab

A Kubernetes platform that lets several teams use LLMs safely: scoped access, budgets, observability, evals and GitOps, all provisioned as code.

> **Status: just started.** This README describes the target design. Nothing below is built until it is checked off in the [roadmap](#roadmap).

## Why

When every team calls an LLM provider directly, API keys spread, nobody can attribute the spend, and a prompt change can break production unnoticed. This lab puts a shared platform between the teams and the models, so those problems are solved once.

The platform is the project. The first application running on it, [`it-helpdesk-agent`](https://github.com/Nickotronz7/it-helpdesk-agent), is its first tenant: an agent that will answer questions about Jenkins builds and Jira tickets.

## Target architecture

```mermaid
flowchart LR
    Git[Git repository] --> Argo[Argo CD]
    Argo -->|deploys| K8s

    subgraph K8s[Kubernetes: kind or k3s locally, EKS on AWS]
        A[team-a<br/>it-helpdesk-agent] -->|virtual key| GW[LiteLLM gateway]
        B[team-b<br/>second tenant] -->|virtual key| GW
        GW --> DB[(PostgreSQL)]
        GW -.->|metrics| Obs[Prometheus, Grafana,<br/>OpenTelemetry]
        A -.->|traces| Obs
    end

    GW --> Claude[Claude API]
    GW --> Local[vLLM<br/>self-hosted model]
```

| Concern | Approach |
|---|---|
| Tenant isolation | One namespace per team, with RBAC, ResourceQuota and NetworkPolicy |
| Model access | LiteLLM gateway with a virtual key per team; apps never hold the provider key |
| Cost control | Budget per team, with spend tracked by team and model |
| Reliability | Model aliases, retries and fallback; SLOs with burn-rate alerts |
| Quality and safety | Evals on every pull request that changes prompts, tools or models |
| Infrastructure | Terraform for AWS, Helm for packaging, Argo CD for delivery |

## Roadmap

Each phase is done only when its proof can be reproduced from this repo or the tenant's.

| | Phase | Proof that it works |
|---|---|---|
| ☐ | **0. Repo and CI** | A pull request with a broken manifest can't be merged |
| ☐ | **1. Kubernetes and Helm** | The cluster is recreated with one command, and `team-a` can't read `team-b` secrets |
| ☐ | **2. LLM gateway** | `team-b` is blocked after crossing its budget while `team-a` keeps working |
| ☐ | **3. First tenant: agent and MCP** | Revoking the agent's key stops the agent and nothing else |
| ☐ | **4. Observability and cost** | A simulated outage fires the SLO alert, and one trace shows the slow step |
| ☐ | **5. Terraform, EKS and GitOps** | Everything is destroyed and rebuilt from the repo, with the time recorded here |
| ☐ | **6. Evals and guardrails** | A deliberately bad prompt fails the pull request |
| ☐ | **7. Self-hosted model** | The agent switches to a local model by changing only the model alias |
| ☐ | **8. Governance** | A new team gets LLM access in 15 minutes by following the onboarding guide |

## Planned layout

```text
cluster/        Local cluster script, namespaces, RBAC, quotas, network policies
gateway/        LiteLLM configuration, teams, budgets, routing
observability/  Prometheus, Grafana dashboards, OpenTelemetry, alerts
terraform/      VPC and EKS modules, remote state
docs/           Decision records, troubleshooting log, guides
```

## Ground rules

- Test data and personal accounts only.
- No secrets in Git; CI scans every pull request once Phase 0 is done.
- Chart, image and package versions are pinned.
- Cloud resources sit behind a budget alert and are destroyed after each session.

## License

[MIT](LICENSE)
