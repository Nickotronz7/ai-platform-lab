# cluster

The local Kubernetes cluster and the rules that keep tenants apart.

> **Status:** planned (Phase 1).

## What will live here

- One script to create and delete a multi-node `kind` or `k3s` cluster
- One namespace per team, with RBAC, ResourceQuota and NetworkPolicy
- A Helm chart for a small sample API, with probes, resource limits, Ingress, TLS and autoscaling

## Done when

- The cluster can be deleted and recreated with one command.
- A `team-a` service account can't read `team-b` secrets.
- The sample API answers over HTTPS, and `helm rollback` works.
- Pods scale out under load and back in afterwards.
