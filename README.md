# Modular Terraform CI/CD & Kubernetes Deployment Pipeline

Modular Terraform project that provisions an AWS CI/CD stack (`IAM`, `S3`, `CodeBuild`, `CodePipeline`, `CodeStar`, `EC2`) with S3 remote state, automated GitHub Actions validation + `tfsec` security scanning, and Kubernetes manifests for a containerized Vite frontend.

## Architecture Overview

```mermaid
flowchart LR
    GH[GitHub Push to main] --> GHA[GitHub Actions: fmt / validate / plan / apply]
    GH --> TFSEC[tfsec Security Scan]
    GHA --> TF[Modular Terraform + S3 Remote Backend]
    TF --> AWS[IAM + S3 + CodeStar + CodeBuild + CodePipeline + EC2]
    Vite[vite-app Docker + Nginx] --> K8s[Kubernetes Deployment, Service & SealedSecret]
```

## Key Features
- **Modular Terraform (`modules/`)**: Separates concerns across reusable `iam`, `s3`, `codebuild`, `codepipeline`, `codestar`, and `ec2` modules.
- **Remote State (`backend.tf`)**: Stores Terraform state encrypted in Amazon S3 (`ap-south-1`).
- **Automated CI & Security (`main.yml`)**: Runs `terraform fmt -check`, `terraform validate`, `terraform plan`, `terraform apply`, and `tfsec` on pushes to `main`.
- **Kubernetes & Frontend (`Kubernetes/manifests/`, `vite-app/`)**: Packages a Vite React app with `Dockerfile` + `nginx.conf` and deploys via Kubernetes `deployment.yaml`, `service.yaml`, and `mysealedsecret.yaml`.

## Repository Structure
```text
├── .github/workflows/main.yml   # Terraform CI + tfsec security scan
├── modules/                     # Reusable Terraform modules (iam, s3, codebuild, codepipeline, codestar, ec2)
├── Kubernetes/manifests/        # K8s deployment, service, and SealedSecret manifests
├── vite-app/                    # Containerized React + Vite frontend with Nginx
├── backend.tf                   # Encrypted S3 remote backend configuration
├── buildspec.yaml               # AWS CodeBuild specification
└── main.tf                      # Root Terraform module wiring
```

## Getting Started

```bash
# Initialize remote backend & providers
terraform init

# Format check and validate
terraform fmt -check
terraform validate

# Preview and apply infrastructure
terraform plan
terraform apply
```

```bash
# Deploy Kubernetes manifests
kubectl apply -f Kubernetes/manifests/
```
