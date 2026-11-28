# devops_project1

A hands-on learning project: a Flask + PostgreSQL to-do app on AWS, used to practice a full DevOps workflow end to end — networking, infrastructure as code, configuration management, a security-focused CI/CD pipeline, backups and monitoring.

It is not production-ready: a single app instance, no caching, no autoscaling. The infrastructure is torn down to avoid AWS costs; the code is kept as a reference.

## Architecture

```mermaid
flowchart LR
    U[User] -->|HTTPS| CF[Cloudflare]

    subgraph VPC["AWS VPC 10.0.0.0/16 (eu-north-1)"]
        subgraph PUB["Public subnet"]
            NG[Nginx] --> APP[Flask + Gunicorn]
            PROM[Prometheus] --> GRAF[Grafana]
            NAT[NAT instance]
        end
        subgraph PRIV["Private subnet"]
            DB[(PostgreSQL)]
        end
    end

    CF --> NG
    APP --> DB
    APP -.metrics.-> PROM
    DB -.outbound only.-> NAT
    DB -.nightly pg_dump.-> S3[(S3 backups)]

    GH[GitHub Actions] -->|OIDC, no static keys| IAM[AWS IAM role]
    GH -->|SSH + Ansible| NG
```

## What's inside

- **Networking:** custom VPC with a public subnet for the app and a private subnet for the database (no public IP, reached via SSM Session Manager, outbound traffic through a NAT instance). SSH, Grafana and Prometheus are open only to the operator's IP.
- **Infrastructure as code:** Terraform with remote state in S3 and a DynamoDB lock; Ansible roles `common`, `docker`, `nginx`, `app`, `postgres`, `certbot`.
- **Security-focused CI/CD** (GitHub Actions): gitleaks secret scan → tests and flake8 → Docker build → Trivy scan (blocks on fixable CVEs) → SBOM (Syft, CycloneDX) → push → keyless image signing with Cosign → Checkov and OPA/Conftest on the Terraform plan → deploy. AWS access goes through OIDC, and port 22 is opened only for the runner during the deploy.
- **Policy as code:** an OPA rule rejects any security group open to `0.0.0.0/0` on ports other than 80 and 443.
- **Backups:** nightly `pg_dump` to S3 with SSE-S3 encryption, versioning and 30-day expiration; the database server's IAM role can only write to the bucket.
- **Monitoring and cost control:** Prometheus, Grafana and node exporter; an AWS budget alert.
- **Kubernetes (practice track):** Helm chart with Sealed Secrets, GitOps deploys with ArgoCD on minikube.

## Project structure

```
├── app/                      # Flask application and tests
├── infra/
│   ├── terraform/            # VPC, EC2, IAM, S3 backups, budgets, OPA policy
│   ├── terraform_bootstrap/  # remote state bucket and lock table
│   └── ansible/              # server configuration roles
├── k8s/                      # Helm chart and ArgoCD app
└── monitoring/               # Prometheus config
```

## Run locally

```bash
git clone https://github.com/Tiffea/devops_project1.git && cd devops_project1
POSTGRES_PASSWORD=<password> docker compose up --build
```
