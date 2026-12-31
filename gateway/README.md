# gateway

The LLM gateway: the single entry point between the teams and the models.

> **Status:** planned (Phase 2).

## What will live here

- LiteLLM and PostgreSQL, deployed with Helm
- Teams, virtual keys, allowed models and budgets
- Model aliases (`default-fast`, `default-smart`) with retries and fallback
- TLS, and a NetworkPolicy that admits only approved namespaces

Provider and master keys live in Kubernetes Secrets, never in this folder.

## Done when

- A request through the gateway gets an answer, and no app holds the provider key.
- `team-b` is blocked after crossing its budget while `team-a` keeps working.
- The caller still gets an answer when the first model is forced to fail.
