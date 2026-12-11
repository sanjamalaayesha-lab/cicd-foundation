# CI/CD Architecture

## Overview

This project shows a simple CI/CD pipeline. A developer pushes code to GitHub. The code is built and tested automatically. If it passes, it is packaged as a Docker image, stored in Amazon ECR, and run on Amazon ECS Fargate.

## Diagram

```mermaid
flowchart LR
    A[Developer] -->|git push| B[GitHub repo]
    B --> C[GitHub Actions<br/>build and test]
    B --> D[Jenkins<br/>build and test]
    C --> E[Docker image]
    D --> E
    E -->|docker push| F[Amazon ECR]
    F -->|image pull| G[ECS Fargate service]
    G --> H[User browser<br/>public IP : 5000]
```

## Components

| Component | What it does | Our setup |
|---|---|---|
| Developer | Writes code and pushes it to GitHub | Git Bash on Windows |
| GitHub repository | Stores the code and its history | `cicd-foundation`, branch `main` |
| GitHub Actions | Cloud CI. Builds and tests on every push and pull request | `.github/workflows/ci.yml` |
| Jenkins | Self-hosted CI. Builds and tests from the Jenkinsfile | Runs in Docker on port 8080 |
| Docker | Packages the app and its dependencies into one image | `Dockerfile`, image `cicd-app` |
| Amazon ECR | Private storage for Docker images | Repository `cicd-app`, region `ap-south-1` |
| Amazon ECS (Fargate) | Runs the container without managing servers | Cluster `cicd-cluster`, service `cicd-service` |
| IAM user | Gives the CLI limited permission to use ECR and ECS | `cicd-user` |

## Flow, step by step

1. The developer pushes code to the `main` branch on GitHub.
2. GitHub Actions starts automatically. It installs dependencies and runs `pytest`.
3. Jenkins runs the same checks from the `Jenkinsfile`.
4. After the checks pass, the app is built into a Docker image from the `Dockerfile`.
5. The image is tagged and pushed to Amazon ECR.
6. The ECS service pulls the image from ECR and runs it as a Fargate task.
7. The user opens the task's public IP on port 5000 and sees the app.

## Security notes

- AWS access keys are kept on the developer machine through `aws configure`. They are never stored in the repository.
- The IAM user has only ECR and ECS permissions, not administrator access.
- The security group allows port 5000 from anywhere. This is for learning only. In production, put the service behind a load balancer and restrict access.
