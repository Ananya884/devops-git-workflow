# Task 3: Infrastructure as Code with Terraform

**Goal:** create a local Docker container using Terraform.

## How it works

- `main.tf` uses the `kreuzwerker/docker` provider.
- It creates an `nginx:latest` image and a container named `terraform-nginx` on port 8080.
- Commands used: `init`, `validate`, `plan`, `apply`, `state list`, `state show`, `destroy`.
- The container depends on the image, so Terraform creates the image first.

**Repo:** https://github.com/Ananya884/terraform-docker-container
