# Durgaprasad Sunkara

**DevOps / Platform Engineer | Kubernetes | SRE | Cloud Infrastructure**

I build and operate Kubernetes platforms, production infrastructure and automated delivery workflows. My work focuses on reliable deployments, cluster operations, observability, secure automation and practical incident response.

Hamburg, Germany · Open to DevOps, Platform, SRE and Cloud Engineering roles across Germany and Europe · Open to relocation

**Core stack:** Kubernetes (k3s) · Docker · Helm · Kustomize · Terraform · AWS · Hetzner Cloud · Linux · Python · GitHub Actions · Prometheus · Grafana · Loki

## Selected engineering work

### [AlertScope — Kubernetes incident investigation](https://github.com/sunkaradp/alertscope)
An incident-investigation service that correlates Alertmanager alerts with Prometheus metrics, Loki logs and Kubernetes context, then produces an evidence-based diagnosis and sends findings to Slack. Includes a Helm chart, local observability stack, incident console and integrations for Amazon Bedrock and Vertex AI. The deterministic stub provider supports local development without cloud credentials.

### [Oncall Guard — bounded AI operations agent](https://github.com/sunkaradp/oncall-guard)
An AWS Bedrock AgentCore prototype for read-only CloudWatch incident investigation. It enforces tool-level boundaries and requires human approval before a rollback can be proposed for execution. Includes adversarial tests and a documented live security-control test result (37/37).

### [Kubernetes Incident Remediation for k3s](https://github.com/sunkaradp/k3s-ai-remediation)
A policy-controlled remediation prototype connecting alert context, diagnosis and predefined Kubernetes runbooks. Defaults to observe and dry-run modes; medium-risk actions require approval, and the model cannot execute arbitrary shell or Kubernetes commands. End-to-end cluster deployment and chaos-test measurements are still in progress.

### [Deployment Dash Intelligence — Kubernetes manifest analysis](https://github.com/sunkaradp/deployment-dash-intelligence)
A read-only analyzer for Kubernetes YAML and JSON that reports explainable configuration and security findings, evidence paths and remediation guidance. Includes browser-side analysis, a CLI, SARIF import and a composite GitHub Action. The public demo runs analysis locally in the browser.

### [Kubernetes Platform Intelligence](https://github.com/sunkaradp/k8s-platform-intelligence)
An observe-only Kubernetes operator experiment that estimates node memory pressure from Prometheus time-series data and emits native Kubernetes Warning Events. Tested on Minikube; predictions are investigation signals, not automated remediation or production guarantees.

## Technical focus

- **Kubernetes & containers:** k3s, Kubernetes, Docker, Helm, Kustomize, StatefulSets, RBAC
- **Cloud & infrastructure:** Hetzner Cloud, AWS, Terraform, IAM, Linux
- **Delivery & GitOps:** GitHub Actions, self-hosted runners, GHCR, Argo CD
- **Observability & reliability:** Prometheus, Grafana, Loki, alerting, incident troubleshooting, backup and recovery
- **Platform services:** Python, FastAPI, PostgreSQL, TypeScript

## Experience

**MLOps / DevOps Intern — AIcoo GmbH, Hamburg** · April 2026 – September 2026

- Owned the DevOps environment end-to-end for a coordinator platform running FastAPI, frontend and PostgreSQL services on k3s hosted by Hetzner Cloud.
- Built and maintained 28 Kubernetes manifests with Kustomize, including development and staging overlays, Deployments and a PostgreSQL StatefulSet.
- Implemented GitHub Actions CI/CD with a self-hosted runner to build images, publish to GHCR, run database migrations and deploy to development and staging.
- Worked on secrets management, observability, operational runbooks and disaster-recovery procedures.

**Master's Thesis — AIcoo GmbH / SRH University** · October 2026 – Present

Building a Docker-based pipeline for LLM-assisted extraction and analysis of emails from the Enron corpus, with a focus on data processing, evaluation and reproducibility.

**Previous experience**
- DevOps Engineer — Skillmine Technology Consulting · April 2023 – August 2024
- Junior DevOps Engineer — Test Yantra · November 2021 – February 2023
- Software Associate — Tech Mahindra · March 2020 – September 2021

## Education

**MSc Applied Data Science and Analytics — SRH University of Applied Sciences Hamburg** · Expected March 2027

## Engineering principles

- Prefer repeatable infrastructure and reviewable delivery workflows.
- Make systems observable and operationally understandable.
- Keep automation bounded by explicit policy and least-privilege access.
- Document trade-offs, setup steps and known limitations.
- Distinguish verified outcomes from planned work.

## Contact

[Portfolio](https://sunkaradp.github.io) · [LinkedIn](https://www.linkedin.com/in/dpcloud) · [GitHub](https://github.com/sunkaradp)

---

*Project descriptions link to their repositories. Check each README for implementation scope, verification evidence and known limitations.*
