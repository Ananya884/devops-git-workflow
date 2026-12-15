# Task 1: CI/CD Pipeline with GitHub Actions

**Goal:** automatically test a Node.js app, build a Docker image and push it to Docker Hub on every push to `main`.

## How it works

Push to `main` -> `test` job -> `build-and-push` job -> image on Docker Hub

- The workflow is `.github/workflows/main.yml`.
- The image is built only if the test passes (`needs: test`).
- Docker Hub login details are stored as GitHub Secrets.

**Repo:** https://github.com/Ananya884/nodejs-demo-app
