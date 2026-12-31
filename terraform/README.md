# terraform

The AWS infrastructure, as code.

> **Status:** planned (Phase 5).

## What will live here

- Remote state in S3, with locking
- A VPC module with variables, outputs and validation
- An EKS cluster where pods reach AWS through IAM roles, never static keys

GitHub Actions will run `plan` on pull requests and `apply` after approval, using OIDC.

## Cost warning

EKS, NAT gateways and load balancers bill by the hour. Set an AWS budget alert before the first `apply`, and run `terraform destroy` at the end of every session.

## Done when

- Two simultaneous applies can't both run.
- No AWS key is stored in GitHub.
- Everything can be destroyed and rebuilt from this repo.
