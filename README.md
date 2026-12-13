# Durga Prasad Sunkara

DevOps / Platform Engineer in Hamburg. 3+ years running Kubernetes, CI/CD and cloud infrastructure.
Open to DevOps, Platform and SRE roles in Germany and the Netherlands from April 2027.

## What I do at work

At AIcoo I ran the DevOps side of an LLM product:

- k3s on Hetzner Cloud with Kustomize overlays for dev and staging
- GitHub Actions on a self-hosted runner: build, push to GHCR, run migrations, deploy
- Sealed Secrets, after removing a leaked secret from Git history and rotating the keys
- Prometheus, Grafana, Loki and Promtail for metrics and logs
- Restored a 158 MB PostgreSQL dump that failed with 61 schema-drift errors
- Traced an "OOMKilled" crash loop to CPU throttling at startup; fixed it with CPU limits and a startup probe

Before that: GitLab CI/CD and Kubernetes workloads at Skillmine (deploy time down 30%),
and Terraform plus Ansible on AWS at Test Yantra (15 EC2 servers, setup from 2 days to 2 hours).

## Projects

**[Deployment Dash Intelligence](https://github.com/sunkaradp/deployment-dash-intelligence)**
Checks Kubernetes manifests for risky settings before deploy. Browser, CLI and GitHub Action
share one rules engine. [Live demo](https://sunkaradp.github.io/deployment-dash-intelligence/)

**[AlertScope](https://github.com/sunkaradp/alertscope)**
Alertmanager webhook that collects metrics, logs and pod events for an alert and posts a summary
to Slack. Runs locally with Docker Compose; deploys to GKE with Terraform, Helm and Argo CD.

**[Oncall Guard](https://github.com/sunkaradp/oncall-guard)**
Read-only on-call agent on AWS with IAM, hooks and guardrails, tested against 37 attack cases.

## Tools I use

Kubernetes (k3s), Docker, Helm, Kustomize · Terraform, Ansible · AWS, Hetzner Cloud
GitHub Actions, GitLab CI · Prometheus, Grafana, Loki · Python, Bash, PostgreSQL, Linux

## Writing

Short posts on real incidents: Postgres restores with schema drift, Terraform state, CPU throttling.
[LinkedIn](https://www.linkedin.com/in/dpcloud) · [Portfolio](https://sunkaradp.github.io)
