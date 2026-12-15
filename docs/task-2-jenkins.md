# Task 2: Jenkins Pipeline

**Goal:** build, test and deploy a Node.js app with a Jenkins pipeline and Docker.

## How it works

- Jenkins runs on an AWS EC2 Ubuntu server.
- The `Jenkinsfile` is a declarative pipeline with four stages: Build, Test, Docker Build and Deploy.
- Jenkins checks GitHub every minute (Poll SCM) and starts a build when there is a new commit.
- The Deploy stage runs the container on port 3000 and checks `/health`.

**Repo:** https://github.com/Ananya884/jenkins-cicd-pipeline
