# DevOps Bootcamp Starter

This repo is a minimal, *batteries-included* starter for your bootcamp. It includes:

- **Terraform** (AWS provider) with a sample S3 bucket.
- **Kubernetes (kind/EKS-ready)** manifests for an NGINX deployment & service.
- **Docker**: a tiny Flask app + Dockerfile and docker-compose.
- **GitHub Actions**: CI for Terraform fmt/validate, build & push Docker images (Docker Hub or GHCR).

> Rename things as you like. Start by reading the comments in each file.

## Quick start

```bash
# Terraform (dry-run validate)
cd terraform
terraform init -backend=false
terraform fmt -check
terraform validate
```

```bash
# Docker local
cd app
docker build -t devops-starter:local .
docker run -p 8080:8080 devops-starter:local
# open http://localhost:8080
```

```bash
# Kubernetes on kind
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get pods -n demo
```

## GitHub Actions secrets to set

- `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` (for Docker Hub pushes), **or**
- `GHCR_USERNAME` (usually your GitHub username) and `GHCR_TOKEN` (a PAT with `write:packages`).

Optional for Terraform against AWS later (not used by default here):
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION` (e.g., `us-east-1`)

Enjoy!
