# CI/CD Pipeline

CloudAura implements a complete Continuous Integration and Continuous Deployment (CI/CD) pipeline using GitHub Actions.

The objective of this pipeline is to automate the build, testing, containerization, deployment, and verification processes for cloud-native applications hosted on the CloudAura platform.

---

## Pipeline Overview

The workflow is automatically triggered when changes are pushed to the repository.

### Main Stages

1. Detect modified services
2. Build backend application
3. Execute automated tests
4. Build frontend application
5. Build AI service
6. Build Docker images
7. Push images to Docker Hub
8. Deploy updated services to Kubernetes
9. Verify deployment health
10. Perform rollback on deployment failure

---

## Technologies Used

- GitHub Actions
- Docker
- Docker Hub
- Kubernetes
- Maven
- Angular
- Linux

---

## Workflow Architecture

![CI/CD Flow](diagrams/cicd-flow.png)

---

## GitHub Actions Workflow

The pipeline is implemented using GitHub Actions and defined in:

```text
.github/workflows/deploy.yml
```

The workflow includes:

- Change detection using path filters
- Automated builds
- Automated testing
- Docker image creation
- Image publication to Docker Hub
- Kubernetes deployment
- Health verification
- Automatic rollback mechanism

---

## Workflow Execution Evidence

The following screenshot shows successful executions of the GitHub Actions workflow during project development:

![Workflow Runs](diagrams/github-actions-runs.png)

---

## Benefits

The CI/CD pipeline provides:

- Faster deployments
- Reduced manual intervention
- Consistent build process
- Automated verification
- Improved reliability
- Faster issue detection

---

## Lessons Learned

Through the implementation of this pipeline, we gained practical experience with:

- Continuous Integration
- Continuous Deployment
- GitHub Actions
- Docker image lifecycle management
- Kubernetes deployments
- Deployment verification strategies
- Rollback mechanisms