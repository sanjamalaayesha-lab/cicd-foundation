# Code Review Checklist

Use this checklist on every Pull Request before merging into `main`. The author checks the items first, then the reviewer confirms them.

## 1. Build and tests
- [ ] The GitHub Actions pipeline is green
- [ ] The Jenkins build passes (if it is used for this change)
- [ ] All existing tests pass
- [ ] New code has tests, and bug fixes include a test that would have caught the bug

## 2. Code quality
- [ ] Names of files, functions and variables are clear
- [ ] Code is easy to read, with comments only where the reason is not obvious
- [ ] No unused code, debug prints or commented-out blocks
- [ ] No copy-pasted code that should be a shared function
- [ ] The change does one thing and the pull request is small enough to review

## 3. Security
- [ ] No passwords, tokens, access keys or other secrets in the code, config or Git history
- [ ] Secrets come from environment variables or a secret store (GitHub Secrets, AWS Secrets Manager)
- [ ] User input is validated
- [ ] No new open ports or wide permissions (for example `0.0.0.0/0`) without a written reason

## 4. Dependencies
- [ ] Every new dependency is needed and from a trusted source
- [ ] Versions are pinned in `requirements.txt`
- [ ] No known vulnerable packages

## 5. Docker and container
- [ ] The Dockerfile uses a small, specific base image (for example `python:3.12-slim`)
- [ ] `.dockerignore` excludes `.git`, `venv` and `__pycache__`
- [ ] No secrets are copied into the image
- [ ] The container starts and the app responds locally
- [ ] The exposed port matches the port in the task definition

## 6. AWS and infrastructure
- [ ] IAM permissions follow least privilege
- [ ] Region and resource names are correct (`ap-south-1`, `cicd-app`, `cicd-cluster`)
- [ ] The task definition has a valid image URI and the right CPU and memory
- [ ] There is a rollback plan (previous task definition revision or image tag)
- [ ] Resources used for testing are deleted afterwards to avoid cost

## 7. Errors and logging
- [ ] Errors are handled and give a useful message
- [ ] Logs are written to stdout so CloudWatch can collect them
- [ ] Logs do not contain secrets or personal data

## 8. Git and documentation
- [ ] Commit messages are clear (for example "Add health check route")
- [ ] The branch is up to date with `main` and has no merge conflicts
- [ ] The README or `DEPLOYMENT.md` is updated if behaviour or steps changed

## 9. Approval
- [ ] At least one reviewer has approved the pull request
- [ ] All review comments are resolved
- [ ] Merge using the agreed method (squash or merge commit)

---

**Reviewer notes**

| Item | Comment |
|---|---|
| | |
| | |
