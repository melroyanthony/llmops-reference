# LLMOps Reference Pipeline

> Production deployment patterns for LLM applications

This repository demonstrates end-to-end production deployment patterns for large language model (LLM) applications. It serves as a reference architecture for teams building reliable, observable, and scalable LLM services on Kubernetes.

## Architecture

```
                        +------------------+
                        |   Source Code    |
                        |   (GitHub)       |
                        +--------+---------+
                                 |
                          push / PR
                                 |
                        +--------v---------+
                        |  GitHub Actions  |
                        |  CI Pipeline     |
                        |  (lint, test,    |
                        |   build, push)   |
                        +--------+---------+
                                 |
                    +------------+------------+
                    |                         |
           +--------v---------+     +--------v---------+
           |  ECR (Docker     |     |  S3 (Model       |
           |  Image Registry) |     |  Artifacts)      |
           +--------+---------+     +------------------+
                    |
                    |  image updated
                    |
           +--------v---------+
           |    ArgoCD        |
           |    (GitOps       |
           |     Sync)        |
           +--------+---------+
                    |
                    |  deploy
                    |
           +--------v---------+
           |   AWS EKS        |
           |   Cluster        |
           |  (staging /      |
           |   production)    |
           +--------+---------+
                    |
                    |  metrics
                    |
           +--------v---------+
           |   Monitoring     |
           |   (Prometheus +  |
           |    Grafana)      |
           +------------------+
```

## Components

| Component | Purpose | Location |
|-----------|---------|----------|
| **GitHub Actions CI** | Lint, test, build, and push Docker images | `.github/workflows/ci.yml` |
| **GitHub Actions CD** | Tag-triggered deployment with ArgoCD sync | `.github/workflows/deploy.yml` |
| **Terraform** | Provision EKS cluster, ECR, S3, and IAM roles | `terraform/` |
| **Kubernetes Manifests** | Deployment, service, config with Kustomize overlays | `k8s/` |
| **ArgoCD** | GitOps-based continuous delivery | `argocd/` |
| **Prometheus & Grafana** | Alerting rules and dashboards for LLM metrics | `monitoring/` |

## Directory Structure

```
.
├── .github/workflows/
│   ├── ci.yml                  # CI pipeline (lint, test, build, push)
│   └── deploy.yml              # CD pipeline (tag-triggered deploy)
├── argocd/
│   └── application.yml         # ArgoCD Application manifest
├── k8s/
│   ├── base/
│   │   ├── configmap.yml       # LLM runtime configuration
│   │   ├── deployment.yml      # Deployment with probes and resource limits
│   │   ├── kustomization.yml   # Kustomize base
│   │   └── service.yml         # ClusterIP service
│   └── overlays/
│       ├── production/
│       │   └── kustomization.yml
│       └── staging/
│           └── kustomization.yml
├── monitoring/
│   ├── grafana-dashboard.json  # Grafana dashboard definition
│   └── prometheus-rules.yml    # Alerting rules for LLM metrics
├── terraform/
│   ├── main.tf                 # EKS, ECR, S3, IAM resources
│   ├── outputs.tf              # Cluster endpoint, ECR URL, S3 bucket
│   └── variables.tf            # Configurable input variables
├── Dockerfile                  # Multi-stage Python 3.12 slim build
├── .gitignore
└── README.md
```

## Usage

### Provision Infrastructure

```bash
cd terraform
terraform init
terraform plan -var="cluster_name=llm-prod" -var="region=us-west-2"
terraform apply
```

### Build and Run Locally

```bash
docker build -t llm-service .
docker run -p 8000:8000 llm-service
```

### Deploy to Staging

Push to `main` to trigger the CI pipeline. The staging overlay is applied automatically via ArgoCD sync.

### Deploy to Production

Tag a release to trigger the CD pipeline:

```bash
git tag v1.0.0
git push origin v1.0.0
```

### Customize per Environment

Kustomize overlays in `k8s/overlays/` control environment-specific settings:

- **staging** - Lower resource limits, single replica, debug logging
- **production** - Higher resource limits, multiple replicas, info logging

### Monitor

Import `monitoring/grafana-dashboard.json` into Grafana. Prometheus alerting rules in `monitoring/prometheus-rules.yml` fire on:

- P99 latency exceeding 5 seconds
- Error rate exceeding 5%
- Token usage spikes (sudden increase in consumption)

## Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| GitHub Actions | v2 | CI/CD orchestration |
| Terraform | >= 1.5 | Infrastructure as Code |
| ArgoCD | v2.9+ | GitOps continuous delivery |
| Prometheus | v2.x | Metrics collection and alerting |
| Grafana | v10+ | Observability dashboards |
| AWS EKS | 1.29 | Managed Kubernetes |
| AWS ECR | - | Container image registry |
| AWS S3 | - | Model artifact storage |
| Python | 3.12 | Application runtime |
| uv | latest | Python package management |
| Ruff | latest | Python linting |
| pytest | latest | Test framework |

## License

MIT
