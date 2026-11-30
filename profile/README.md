# Viktoryia Vada · DevOps Portfolio

This organization holds the hands-on DevOps portfolio of **Viktoryia Vada**. It contains six self-contained
learning labs, each built end to end in a disposable local or sandbox environment, covering the core of a modern
infrastructure and operations toolchain.

## What is here

| Repository | Focus | Main tools |
|---|---|---|
| `linux-ansible-automation` | Idempotent server configuration of a disposable Ubuntu host, with a health check | Ansible, Docker, Bash |
| `aws-terraform-infrastructure` | Isolated AWS sandbox: VPC, public/private subnets, SSM-managed EC2 without inbound SSH, encrypted EBS, private S3 | Terraform, AWS |
| `devsecops-cicd-pipeline` | CI/CD for a small Python service: tests, non-root image, vulnerability scan, smoke test, SHA-tagged image publishing | GitHub Actions, Docker, GHCR |
| `kubernetes-gitops-platform` | Replicated app on a local Kubernetes cluster with probes, resource limits, rolling update and rollback; optional Argo CD | Kubernetes (kind), Helm, Argo CD |
| `sre-observability-platform` | Metrics, dashboards and alert rules for a demo service, with a synthetic incident drill and incident report | Prometheus, Grafana, Docker Compose |
| `disaster-recovery-lab` | PostgreSQL logical backup and a verified restore into an independent database, with RPO/RTO observations | PostgreSQL, Docker Compose, Bash |

## How to read this portfolio

- **Scope.** Every lab is a learning exercise built with AI assistance. The implementation is complete and reviewed;
  the `EVIDENCE.md` file in each repository records the commands, output and retrospective from actually running it,
  and is being filled in lab by lab. Nothing here claims production use, uptime figures or business results.
- **Safety.** No production systems, customer data, credentials or proprietary code are used. Cloud labs run only in a
  separate sandbox account with budgets and are destroyed after use.
- **Visibility.** The repositories are private. Recruiters and hiring managers can request **read-only access**, which
  is granted per person as an outside collaborator and removed again after the review.

## Contact

Open a request through the GitHub profile [@vikavada](https://github.com/vikavada).
