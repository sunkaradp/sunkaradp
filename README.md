# Durga Prasad Sunkara

**DevOps / Platform Engineer | Kubernetes | Cloud Infrastructure | SRE**

I build and operate Kubernetes environments, delivery pipelines and reliability tooling. My work covers production Kubernetes operations, container platforms, CI/CD, infrastructure automation, observability and incident response.

Based in Hamburg, Germany. Open to DevOps, Platform, SRE and Cloud Engineering roles across Germany and Europe.

## Flagship engineering projects

### [AlertScope](https://github.com/sunkaradp/alertscope)
**Kubernetes incident investigation and observability**

An Alertmanager webhook service that collects Prometheus metrics, Loki logs and Kubernetes events, then prepares an evidence-based incident analysis for Slack. The local environment includes Docker Compose, Prometheus, Alertmanager, Loki, Grafana and Tempo. The repository also contains Helm, Terraform and Argo CD deployment examples, plus CI image scanning. The default LLM provider is a deterministic stub; Bedrock and Vertex AI are optional integrations.

### [Kubernetes Incident Remediation for k3s](https://github.com/sunkaradp/k3s-ai-remediation)
**Policy-controlled incident remediation**

A FastAPI service that combines alert context, rule-based and LLM-assisted diagnosis, policy evaluation and predefined runbooks. The model can select an allowlisted action, not generate shell commands. It includes `OBSERVE`, `APPROVAL` and `AUTO` modes, dry-run defaults, namespace-scoped RBAC and a workload namespace allowlist. The service, policy layer, runbooks and CI are implemented; end-to-end cluster validation and approval integration remain tracked work.

### [Kubernetes Platform Intelligence](https://github.com/sunkaradp/k8s-platform-intelligence)
**Observe-only Kubernetes operator experiment**

A Python operator that reads Prometheus memory metrics, estimates possible node memory pressure and emits a native Kubernetes Warning Event. It is configured through a custom resource and has been tested on Minikube. It does not automatically change workloads or node configuration.

## Additional engineering tools

### [Oncall Guard](https://github.com/sunkaradp/oncall-guard)
A security-focused incident investigation prototype using Amazon Bedrock AgentCore. Its operations tools are read-only, access checks run at the tool boundary, and a rollback requires human approval. The repository includes adversarial tests and a live control-test report.

### [Deployment Dash Intelligence](https://github.com/sunkaradp/deployment-dash-intelligence)
A read-only Kubernetes manifest analyzer with a browser interface, Node.js CLI and composite GitHub Action. It checks YAML and JSON manifests, reports evidence paths and remediation guidance, and can import SARIF 2.1.0 reports. It does not connect to or modify a live cluster.

## Professional experience

**MLOps / DevOps Intern | AIcoo GmbH, Hamburg**  
*April 2026 – September 2026*

- Operated Kubernetes workloads and maintained the DevOps environment for an LLM-based coordinator platform on k3s in Hetzner Cloud.
- Built 28 Kustomize manifests for development and staging, including Deployments and a PostgreSQL StatefulSet.
- Built GitHub Actions pipelines with a self-hosted runner to build container images, publish to GHCR, run database migrations and deploy services.
- Worked across secrets management, monitoring, operational runbooks and disaster recovery.

**Master's Thesis | AIcoo GmbH / SRH University**  
*October 2026 – present*

- Building a Docker-based, reproducible pipeline for LLM-assisted extraction and analysis of emails from the Enron corpus.

**Earlier experience**

- DevOps Engineer | Skillmine Technology Consulting | April 2023 – August 2024
- Junior DevOps Engineer | Test Yantra | November 2021 – February 2023
- Software Associate | Tech Mahindra | March 2020 – September 2021

## Technical focus

- **Containers and orchestration:** Kubernetes, k3s, Docker, Helm, Kustomize
- **Cloud and infrastructure:** Hetzner Cloud, AWS, Terraform, Linux
- **CI/CD and GitOps:** GitHub Actions, self-hosted runners, GHCR, Artifact Registry, Argo CD
- **Observability and operations:** Prometheus, Alertmanager, Grafana, Loki, Tempo, OpenTelemetry
- **Development:** Python, FastAPI, PostgreSQL, Bash

## Education

**MSc Applied Data Science and Analytics | SRH University of Applied Sciences Hamburg**  
Expected March 2027

## Contact

[Portfolio](https://sunkaradp.github.io) · [LinkedIn](https://www.linkedin.com/in/dpcloud) · [GitHub](https://github.com/sunkaradp)
