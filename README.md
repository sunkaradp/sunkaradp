# Durgaprasad Sunkara

**DevOps / Platform Engineer | Kubernetes | Cloud Infrastructure | SRE**

I work on Kubernetes platforms, production infrastructure and CI/CD. I enjoy building systems that are reliable, observable and straightforward to operate.

Based in Hamburg, Germany. Open to DevOps, Platform, SRE and Cloud Engineering roles across Germany and Europe. Open to relocation.

**Technologies:** Kubernetes, k3s, Docker, Helm, Kustomize, Terraform, AWS, Hetzner Cloud, Linux, Python, GitHub Actions, Prometheus, Grafana and Loki.

## Selected projects

### [AlertScope](https://github.com/sunkaradp/alertscope)
Incident investigation for Kubernetes environments. It collects alert context, Prometheus metrics, Loki logs and pod information, then prepares a first-pass diagnosis for Slack. **Engineering:** Docker Compose, Docker, Helm, Terraform (AWS/GCP), GitHub Actions, Prometheus, Alertmanager, Loki, Grafana and Tempo. Includes integrations for Amazon Bedrock and Vertex AI.

### [Oncall Guard](https://github.com/sunkaradp/oncall-guard)
A read-only incident investigation prototype using AWS Bedrock AgentCore. It reads scoped CloudWatch metrics and logs, applies tool-level access checks and requires human approval before a rollback can be proposed. **Engineering:** Python, boto3, AWS Lambda, IAM and CloudWatch. This is intentionally serverless; Docker is not required for its deployment model.

### [Kubernetes AI Remediation](https://github.com/sunkaradp/k3s-ai-remediation)
A policy-controlled remediation prototype for k3s. It uses predefined runbooks, scoped RBAC and dry-run defaults. The model can choose an approved runbook, not generate arbitrary commands. **Engineering:** Docker, GHCR, Kustomize, Terraform for Hetzner, GitHub Actions, Trivy and Prometheus.

### [Deployment Dash Intelligence](https://github.com/sunkaradp/deployment-dash-intelligence)
A read-only Kubernetes manifest analyzer. It checks YAML and JSON for configuration and security risks and reports the relevant file paths with suggested fixes. **Engineering:** TypeScript, Python/FastAPI, Docker for the optional API, GitHub Actions, SARIF and Kubescape integration. The public browser analyzer remains static and local-first.

### [Kubernetes Platform Intelligence](https://github.com/sunkaradp/k8s-platform-intelligence)
An observe-only Kubernetes operator experiment. It reads Prometheus metrics, estimates possible node memory pressure and emits Kubernetes Warning Events. **Engineering:** Python, Docker, Helm, Kubernetes CRDs, RBAC, Prometheus and GitHub Actions. Tested on Minikube.

## Experience

**MLOps / DevOps Intern, AIcoo GmbH, Hamburg** | April 2026 to September 2026

- Managed the DevOps environment for a coordinator platform running FastAPI, a frontend and PostgreSQL on k3s in Hetzner Cloud.
- Created 28 Kubernetes manifests with Kustomize for development and staging, including Deployments and a PostgreSQL StatefulSet.
- Built GitHub Actions pipelines with a self-hosted runner to build images, publish to GHCR, run database migrations and deploy both environments.
- Worked on secrets, monitoring, operational runbooks and disaster recovery.

**Master's Thesis, AIcoo GmbH / SRH University** | October 2026 to present

Building a Docker-based pipeline for LLM-assisted extraction and analysis of emails from the Enron corpus. The work focuses on data processing, evaluation and reproducibility.

**Earlier roles**

- DevOps Engineer, Skillmine Technology Consulting | April 2023 to August 2024
- Junior DevOps Engineer, Test Yantra | November 2021 to February 2023
- Software Associate, Tech Mahindra | March 2020 to September 2021

## Education

**MSc Applied Data Science and Analytics, SRH University of Applied Sciences Hamburg** | Expected March 2027

## Contact

[Portfolio](https://sunkaradp.github.io) · [LinkedIn](https://www.linkedin.com/in/dpcloud) · [GitHub](https://github.com/sunkaradp)
