# Deployment Guide

## Purpose

This guide explains how to take the sample Flask app from source code to a running container on AWS ECS Fargate. It covers the Git repository, GitHub Actions, Jenkins, Docker, Amazon ECR and Amazon ECS.

## Prerequisites

**Accounts**
- GitHub account
- AWS account with an IAM user (not the root account)

**Tools on your computer**
- Git (with Git Bash on Windows)
- Docker Desktop (the engine must show "Engine running")
- AWS CLI v2

**IAM permissions for the user**
- `AmazonEC2ContainerRegistryFullAccess`
- `AmazonECS_FullAccess`

**Values used in this guide**

| Item | Value |
|---|---|
| AWS region | `ap-south-1` (Mumbai) |
| ECR repository | `cicd-app` |
| ECS cluster | `cicd-cluster` |
| Task definition | `cicd-task` |
| ECS service | `cicd-service` |
| Container port | `5000` |

Replace `<ACCOUNT_ID>` below with your 12-digit AWS account ID. Find it with `aws sts get-caller-identity`.

---

## Step 1: Create the Git repository

1. Create a new public repository named `cicd-foundation` on GitHub with a README.
2. Clone it:
   ```bash
   git clone https://github.com/<your-username>/cicd-foundation.git
   cd cicd-foundation
   ```
3. Add `app.py`, `requirements.txt` and `test_app.py`.
4. Commit and push:
   ```bash
   git add .
   git commit -m "Add sample app"
   git push origin main
   ```

## Step 2: Set up GitHub Actions

1. Create `.github/workflows/ci.yml` that checks out the code, sets up Python 3.12, installs `requirements.txt` and runs `pytest`.
2. Push it to `main`.
3. Open the **Actions** tab. A green tick means the tests passed.

## Step 3: Set up Jenkins

1. Start Jenkins in Docker:
   ```bash
   MSYS_NO_PATHCONV=1 docker run -d -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home --name jenkins jenkins/jenkins:lts
   ```
2. Install Python inside the container:
   ```bash
   docker exec -u root jenkins bash -c "apt-get update && apt-get install -y python3 python3-pip python3-venv"
   ```
3. Get the admin password:
   ```bash
   MSYS_NO_PATHCONV=1 docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
   ```
4. Open `http://localhost:8080`, enter the password, install the suggested plugins and create the admin user.
5. Add a `Jenkinsfile` to the repository with Checkout, Install and Test stages.
6. Create a Pipeline job named `cicd-foundation`:
   - Definition: Pipeline script from SCM
   - SCM: Git, with the repository URL
   - Branch specifier: `*/main`
   - Script path: `Jenkinsfile`
7. Click **Build Now**. The build should finish with SUCCESS.

## Step 4: Containerize the application

1. Create a `Dockerfile`:
   ```dockerfile
   FROM python:3.12-slim
   WORKDIR /app
   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt
   COPY . .
   EXPOSE 5000
   CMD ["python", "app.py"]
   ```
2. Create `.dockerignore` with `.git`, `__pycache__` and `venv`.
3. Build and test locally:
   ```bash
   docker build -t cicd-app .
   docker run -d -p 5000:5000 --name cicd-app cicd-app
   ```
4. Open `http://localhost:5000`. You should see: `Hello from CI/CD pipeline!`
5. Stop and remove the test container:
   ```bash
   docker stop cicd-app
   docker rm cicd-app
   ```

## Step 5: Push the image to Amazon ECR

1. Configure the CLI with the IAM user's access key:
   ```bash
   aws configure
   ```
   Use region `ap-south-1` and output `json`.
2. Create the repository:
   ```bash
   aws ecr create-repository --repository-name cicd-app --region ap-south-1
   ```
3. Log in to ECR:
   ```bash
   aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com
   ```
4. Tag and push:
   ```bash
   docker tag cicd-app:latest <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/cicd-app:latest
   docker push <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/cicd-app:latest
   ```
5. In the AWS Console, open **ECR → cicd-app** and confirm the `latest` image is there.

## Step 6: Deploy to Amazon ECS (Fargate)

1. **Cluster:** ECS → Clusters → Create cluster. Name `cicd-cluster`, infrastructure AWS Fargate.
2. **Task definition:** ECS → Task definitions → Create new.
   - Family: `cicd-task`
   - Launch type: AWS Fargate, 0.25 vCPU, 0.5 GB memory
   - Task execution role: `ecsTaskExecutionRole`
   - Container name `cicd-app`, image URI `<ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/cicd-app:latest`, port `5000` TCP
3. **Service:** Cluster → Services → Create.
   - Launch type: FARGATE
   - Task definition: `cicd-task`, latest revision
   - Service name: `cicd-service`, desired tasks `1`
   - Networking: default VPC, public subnets, **Public IP turned on**
   - Security group: inbound rule TCP `5000` from `0.0.0.0/0` (learning only)

---

## How to verify success

1. In ECS, open **cicd-cluster → Tasks**. The task status must be **Running**.
2. Open the task and copy the **Public IP** from the Networking section.
3. In a browser, open `http://<public-ip>:5000` (use `http`, not `https`).
4. Expected output:
   ```
   Hello from CI/CD pipeline!
   ```

## Rollback

Use rollback when a new version fails or behaves badly.

**Option A: go back to a previous task definition revision**
```bash
aws ecs update-service \
  --cluster cicd-cluster \
  --service cicd-service \
  --task-definition cicd-task:1 \
  --region ap-south-1
```
Replace `1` with the revision that worked. ECS replaces the running task with the older version.

**Option B: redeploy a previous image tag**
1. Push images with a version tag (for example `v1`, `v2` or the Git commit ID), not only `latest`.
2. Create a new task definition revision that points to the earlier tag.
3. Update the service to use that revision.

**Force a fresh deployment of the same task definition**
```bash
aws ecs update-service --cluster cicd-cluster --service cicd-service --force-new-deployment --region ap-south-1
```

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `failed to connect to the docker API` | Docker Desktop is not running | Open Docker Desktop and wait for "Engine running" |
| Docker says "Virtual Machine Platform is not enabled" | Windows feature is off | Run `Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform` as administrator, then restart Windows |
| `No such file` for `/var/jenkins_home/...` in Git Bash | Git Bash rewrites Linux paths | Put `MSYS_NO_PATHCONV=1` in front of the command |
| Jenkins build fails at checkout | Branch is set to `*/master` | Change the branch specifier to `*/main` |
| `no basic auth credentials` on push | ECR login expired | Run the `aws ecr get-login-password ...` command again |
| ECR repository looks empty | Console is in the wrong region | Switch the console to Asia Pacific (Mumbai), `ap-south-1` |
| ECS task keeps stopping | App crash or wrong image URI | Open the stopped task, read **Stopped reason**, and check the **Logs** tab |
| Task cannot pull the image | Public IP is off, or the execution role is missing | Turn on Public IP in the service networking and check `ecsTaskExecutionRole` |
| Page does not open | Port 5000 is blocked | Add the inbound rule TCP 5000 to the security group, and use `http` |
| `AccessDenied` from AWS CLI | Missing IAM permission | Attach the ECR and ECS policies to `cicd-user` |

## Cleanup (to avoid charges)

Fargate bills while a task is running. When you finish:

1. ECS → Clusters → `cicd-cluster` → Services.
2. Select `cicd-service` and choose **Delete service** (tick **Force delete**).
3. Optionally delete the ECR images and the cluster.
4. Stop local containers with `docker stop jenkins` if you no longer need them.

## Security reminders

- Never commit AWS access keys, passwords or tokens.
- Use an IAM user with limited permissions, not the root account.
- Opening port 5000 to `0.0.0.0/0` is for learning only. Restrict it in real projects.
