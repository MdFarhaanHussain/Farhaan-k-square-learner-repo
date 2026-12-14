
# Day 1 – EC2 Setup and Docker Productionization

## 1. Objective

The objective of Day 1 was to understand AWS EC2 and Docker, containerize the application, improve the existing Dockerfile to meet production standards, and publish the optimized Docker image to Docker Hub.

---

## 2. Creating an AWS EC2 Instance

Created an EC2 instance using AWS.

### What I learned

- EC2 (Elastic Compute Cloud) provides virtual servers in the AWS cloud.
- An EC2 instance can be used to host and run applications.
- Connected to the EC2 instance remotely using SSH.
- Understood the role of the `.pem` private key in establishing a secure SSH connection.
- Learned that EC2 instances can run Linux distributions such as Ubuntu.

---

## 3. Understanding Docker and Dockerfile

Learned what Docker is and how it helps package applications into containers.

### What is a Dockerfile?

A Dockerfile is a text file containing instructions that Docker uses to build a Docker image.

It defines:
- The base image.
- The application working directory.
- Required dependencies.
- Application source code.
- Environment variables.
- The command used to start the application.

### Understanding the relationship

- **Dockerfile:** Instructions to build an image.
- **Docker Image:** A packaged application containing its dependencies and runtime environment.
- **Docker Container:** A running instance of a Docker image.

---

## 4. Creating the Initial Docker Image

Created an initial Docker image using the existing Dockerfile.

### Build command

```bash
docker build -t claimdesk:before .
```

### Initial image size

**1.75 GB**

### Why was the initial image not production-ready?

The initial Dockerfile had several limitations:

- Used a relatively large Python base image.
- Did not optimize image size.
- Installed dependencies without optimizing the build process.
- Did not implement a dedicated non-root application user.
- Did not follow an optimized multi-stage build approach.
- Did not adequately address production security and efficiency.

This helped me understand why a Dockerfile that works on a developer's laptop may not be suitable for production.

---

## 5. Understanding Production-Ready Dockerfiles

Learned about the practices involved in creating production-ready Docker images.

### Improvements implemented

| Practice | Purpose |
|---|---|
| Slim base image | Reduces the base image size |
| Multi-stage builds | Separates dependency preparation from the runtime environment |
| Non-root user | Improves container security |
| Dependency optimization | Avoids unnecessary files and caches |
| Layer optimization | Improves Docker build caching |
| `.dockerignore` | Excludes unnecessary files from the build context |
| Health checks | Monitors application health |
| Python environment variables | Improves Python runtime behavior |

### Multi-stage builds

Understood how multi-stage builds help reduce image size.

The builder stage prepares dependencies, while the runtime stage contains the components required to execute the application.

This avoids carrying unnecessary build-time tools into the final image.

### Non-root execution

Learned why running applications as root is a security risk.

Created a dedicated application user and configured Docker to execute the application using that user.

### Health checks

Learned how Docker's `HEALTHCHECK` instruction can periodically verify whether the application is responding correctly.

---

## 6. Modifying the Dockerfile

Updated the existing Dockerfile to incorporate production-oriented practices.

The improvements included:

- Switching to a slim Python base image.
- Implementing multi-stage builds.
- Creating a dedicated non-root user.
- Optimizing dependency installation.
- Copying application files with appropriate ownership.
- Adding a health check.
- Configuring Python environment variables.

The updated Dockerfile was also pushed to GitHub.

---

## 7. Creating the Production Docker Image

Built a new Docker image using the improved Dockerfile.

### Build command

```bash
docker build -t claimdesk:optimized .
```

### Final image size

**Approximately 270 MB**

### Image size comparison

| Version | Image Size |
|---|---:|
| Initial image | 1.75 GB |
| Optimized image | 270 MB |

The optimized image is approximately 85% smaller than the original image.

### Percentage reduction

```text
((1.75 GB - 0.27 GB) / 1.75 GB) * 100
= 84.57%
```

This demonstrated the impact of Dockerfile optimization and multi-stage builds on image size.

---

## 8. Publishing the Image to Docker Hub

Learned how Docker Hub works as a remote container image registry.

It allows Docker images to be stored, shared, and downloaded by other machines.

### Steps performed

**1. Created a Docker Hub repository.**

**2. Authenticated using a Docker Hub Personal Access Token.**

```bash
docker login -u YOUR_USERNAME
```

**3. Tagged the local Docker image.**

```bash
docker tag claimdesk:optimized YOUR_USERNAME/REPOSITORY:optimized
```

**4. Pushed the image to Docker Hub.**

```bash
docker push YOUR_USERNAME/REPOSITORY:optimized
```

**5. Verified the image in Docker Hub.**

Learned the difference between:
- `docker build` – Builds an image.
- `docker tag` – Assigns an image name and tag.
- `docker push` – Uploads an image to a remote registry.
- `docker pull` – Downloads an image from a remote registry.

---

## 9. GitHub and File Management

Learned how to manage project files and Docker configuration using GitHub.

Topics covered:

- Git repositories and remote repositories.
- Difference between local and remote repositories.
- Understanding `origin` and `upstream`.
- Forking and cloning repositories.
- Pushing modified files to GitHub.
- Transferring files between a local Windows machine and EC2 using SCP.

Also learned about `.dockerignore` and how it differs from `.gitignore`.

---

## 10. Key Learnings

By the end of Day 1, I understood:

1. How to create and access an AWS EC2 instance.
2. How SSH works and the importance of PEM keys.
3. What Docker and Dockerfiles are.
4. How Docker images and containers differ.
5. Why a working Dockerfile may not be production-ready.
6. How multi-stage builds help optimize Docker images.
7. Why applications should run as non-root users.
8. How to use `.dockerignore`.
9. How Docker health checks work.
10. How to build, tag, and push Docker images.
11. How Docker Hub acts as a remote container registry.
12. How to manage project changes using GitHub.

---

## 11. Final Outcome

Successfully completed the initial Docker containerization and image optimization workflow.

| Task | Result |
|---|---|
| Created AWS EC2 instance | Completed |
| Understood Docker and Dockerfiles | Completed |
| Built initial Docker image | 1.75 GB |
| Identified production-readiness issues | Completed |
| Improved Dockerfile | Completed |
| Pushed updated Dockerfile to GitHub | Completed |
| Built optimized Docker image | Approximately 270 MB |
| Published image to Docker Hub | Completed |

The optimized Docker image is approximately 85% smaller than the original image.

---

## 12. Next Steps

The next stage involves learning Kubernetes and deploying ClaimDesk using Kubernetes.

Topics to explore:

- Kubernetes architecture.
- Kubernetes Pods.
- Deployments and ReplicaSets.
- Kubernetes Services.
- Running multiple application replicas.
- PostgreSQL deployment.
- Pod failure testing.
- Automatic Pod recovery.

The objective is to understand how Kubernetes manages application deployment, scaling, and availability.
