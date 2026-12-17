# Node.js Demo App – CI/CD with GitHub Actions & Docker

## Project Overview

This project demonstrates an automated CI/CD pipeline using GitHub Actions and Docker.

Whenever code is pushed to the GitHub repository, GitHub Actions automatically builds the Docker image and pushes it to Docker Hub.

## Tools & Technologies

- Git & GitHub
- Node.js
- Docker
- Docker Hub
- GitHub Actions (CI/CD)

## CI/CD Pipeline Workflow

1. Developer pushes code to GitHub.
2. GitHub Actions workflow gets triggered automatically.
3. Application dependencies are installed.
4. Application test step is executed.
5. Docker Buildx is configured.
6. GitHub Actions logs in to Docker Hub using GitHub Secrets.
7. Docker image is built and pushed to Docker Hub.
8. Docker container is pulled and tested locally.

## Docker Hub Image

**Repository:** [saaimf5/nodejs-demo-app](https://hub.docker.com/r/saaimf5/nodejs-demo-app)

**Image Tag:** `latest`

Pull the image:

```bash
docker pull saaimf5/nodejs-demo-app:latest
```

## Run Application Using Docker

Run the container:

```bash
docker run -d -p 5000:5000 --name nodejs-test saaimf5/nodejs-demo-app:latest
```

Open in browser:

```text
http://localhost:5000
```

Check running containers:

```bash
docker ps
```

Stop the container:

```bash
docker stop nodejs-test
```

## GitHub Actions Workflow

Workflow file location:

`.github/workflows/main.yml`

The workflow automatically builds and pushes the Docker image whenever changes are pushed to the `main` branch.

Docker Hub credentials are securely configured using GitHub Repository Secrets:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

## Project Screenshots

### 1. GitHub Actions – Successful Pipeline

![GitHub Actions](screenshots/github-actions.png)

### 2. Docker Hub – Published Image

![Docker Hub Image](screenshots/dockerhub-image.png)

### 3. Docker Container – Running Application

![Docker Container](screenshots/docker-container.png)

### 4. Application Running in Browser

![Application](screenshots/application.png)

## Conclusion

Successfully implemented an automated CI/CD pipeline using GitHub Actions and Docker. The Docker image was successfully published to Docker Hub and the application was tested locally using a Docker container.

---

## Task 2: Jenkins CI/CD Pipeline

### Objective
Created a simple Jenkins pipeline to automate the build and deployment of a Node.js application using Docker.

### Tools Used
- Jenkins
- Docker
- Git & GitHub
- Ubuntu (WSL)

### Pipeline Stages

1. **Checkout:** Retrieved the application source code from the GitHub repository.
2. **Build Docker Image:** Built the Docker image using the project's Dockerfile.
3. **Deploy Application:** Removed the previous container and deployed a new container using the latest image.

### Execution Result
- Jenkins pipeline executed successfully.
- Docker image built successfully.
- Application deployed successfully on port `5000`.
- Final Build Status: **SUCCESS**

### Screenshots

**1. Jenkins Pipeline Stage View**
![Jenkins Stage View](task-2-screenshots/01-jenkins-stage-view.png)

**2. Jenkins Console Output**
![Jenkins Console Output](task-2-screenshots/02-console-output.png)

**3. Application Running in Browser**
![Running Application](task-2-screenshots/03-running-application.png)

**4. Jenkinsfile**
![Jenkinsfile](task-2-screenshots/04-jenkinsfile.png)

### Jenkins Pipeline
The pipeline configuration is maintained in the `Jenkinsfile` at the root of this repository.

---

## Task 3: Infrastructure as Code (IaC) with Terraform

### Objective
Provisioned a local Docker container using Terraform.

### Tools Used
- Terraform
- Docker
- Ubuntu (WSL)

### Implementation
1. Configured the Docker provider in Terraform.
2. Created an Nginx Docker image resource.
3. Created a Docker container using Terraform.
4. Executed terraform init, validate and plan.
5. Used terraform apply to provision the container.
6. Verified the Nginx application at localhost:8080.
7. Checked Terraform state.
8. Executed terraform destroy to remove resources.

### Execution Result
- Terraform initialization successful.
- Configuration validation successful.
- Docker image and container created successfully.
- Nginx application accessed successfully.
- Terraform destroy completed successfully.

### Project Files
- main.tf
- .terraform.lock.hcl

### Screenshots

![Terraform Init](task-3-terraform/screenshots/terraform-init.png)

![Terraform Validate](task-3-terraform/screenshots/terraform-validate.png)

![Terraform Plan](task-3-terraform/screenshots/terraform-plan.png)

![Terraform Apply](task-3-terraform/screenshots/terraform-apply.png)

![Nginx Browser](task-3-terraform/screenshots/nginx-browser.png)

![Terraform State](task-3-terraform/screenshots/terraform-state.png)

![Terraform Destroy](task-3-terraform/screenshots/terraform-destroy.png)

## Task 4: Version-Controlled DevOps Project with Git

### Work Completed
- Created and pushed main, dev, and feature branches.
- Created and merged a Pull Request from feature into dev.
- Merged dev into main.
- Updated .gitignore to exclude dependencies, environment files, logs, and Terraform state.
- Created and pushed Git tag: v1.0-task4.
- Followed meaningful commit messages and Markdown documentation.

### Screenshots

![Branches](task-4-git/screenshots/task4-branches.png)
![Feature into Dev PR](task-4-git/screenshots/task4-feature-into-dev-merged.png)
![Git History](task-4-git/screenshots/task4-git-history.png)
![Git Ignore](task-4-git/screenshots/task4-gitignore.png)
![Git Tag](task-4-git/screenshots/task4-git-tag.png)
