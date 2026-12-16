
# ClaimDesk Deployment on AWS EKS

## 1. Objective

My objective was to deploy the ClaimDesk application on Amazon EKS using a containerized Docker image stored in Amazon ECR.

I configured the Kubernetes resources required to run ClaimDesk and PostgreSQL, explored worker node management, and tested application availability.

## 2. What I Achieved

1. I created an EKS cluster in the `ap-southeast-2` region.
2. I created a managed node group using `t3.micro` EC2 instances.
3. I built a production-ready Docker image for ClaimDesk.
4. I tagged and pushed the Docker image to Amazon ECR.
5. I configured Kubernetes access using AWS CLI and kubeconfig.
6. I created Kubernetes manifests for ConfigMap, Secret, PostgreSQL and ClaimDesk.
7. I deployed PostgreSQL and ClaimDesk on EKS.
8. I successfully configured and deployed 2 ClaimDesk replicas.
9. I inspected worker nodes, Pods, Deployments and Services using `kubectl`.
10. I investigated and resolved Pod scheduling and capacity limitations.
11. I accessed ClaimDesk through port forwarding and successfully verified its health endpoint.

### AWS Resources

| Resource | Configuration |
|---|---|
| Region | `ap-southeast-2` |
| EKS Cluster | `vilas-clust2er` |
| Node Group | `vilas-nodegroup` |
| Instance Type | `t3.micro` |
| ECR Repository | `claimdesk` |
| Worker Nodes Registered | 3 |
| Desired Worker Nodes | 4 |
| ClaimDesk Replicas | 2 |
| PostgreSQL Replicas | 1 |

## 3. Amazon Elastic Container Registry (ECR)

Amazon Elastic Container Registry (ECR) is a fully managed AWS service used to store, manage and distribute Docker container images.

I used Amazon ECR to store the production-ready ClaimDesk Docker image so that the Kubernetes worker nodes in my EKS cluster could pull the image and run the application.

### Steps I Performed

1. I created an ECR repository named `claimdesk`.
2. I authenticated Docker with Amazon ECR using AWS CLI.
3. I tagged my locally built Docker image with the ECR repository URI.
4. I pushed the tagged image to Amazon ECR.
5. I verified that the image was successfully uploaded to the repository.
6. I updated the ClaimDesk Kubernetes Deployment to use the image stored in ECR.

### ECR Configuration

| Property | Value |
|---|---|
| AWS Service | Amazon ECR |
| Repository Name | `claimdesk` |
| AWS Region | `ap-southeast-2` |
| Image Tag | `latest` |
| Image URI | `704926627407.dkr.ecr.ap-southeast-2.amazonaws.com/claimdesk:latest` |

### Commands Used

**Authenticate Docker with ECR**

```bash
aws ecr get-login-password --region ap-southeast-2 | docker login --username AWS --password-stdin 704926627407.dkr.ecr.ap-southeast-2.amazonaws.com
```

**Tag the Docker image**

```bash
docker tag claimdesk:latest 704926627407.dkr.ecr.ap-southeast-2.amazonaws.com/claimdesk:latest
```

**Push the image to ECR**

```bash
docker push 704926627407.dkr.ecr.ap-southeast-2.amazonaws.com/claimdesk:latest
```

**Verify the uploaded image**

```bash
aws ecr list-images --repository-name claimdesk --region ap-southeast-2
```

### How ECR and EKS Work Together

- Amazon ECR stores the Docker image.
- Amazon EKS manages the Kubernetes cluster.
- Kubernetes worker nodes pull the required image from ECR.
- Kubernetes uses the pulled image to create and run application containers inside Pods.

This allowed me to separate container image storage from application deployment.

## 4. Step-by-Step Implementation

### Step 1: Configure EKS Access

I updated the local kubeconfig to connect to the EKS cluster.

```bash
aws eks update-kubeconfig \
  --name vilas-clust2er \
  --region ap-southeast-2 \
  --alias vilas-clust2er
```

### Step 2: Verify Worker Nodes

```bash
kubectl get nodes -o wide
```

Three worker nodes successfully registered with Kubernetes.

### Step 3: Deploy Configuration and PostgreSQL

```bash
kubectl apply -f k8s/config.yaml -f k8s/postgres.yaml
kubectl get pods
```

### Step 4: Deploy ClaimDesk

I configured the ClaimDesk Deployment in `k8s/app.yaml` with two replicas.

```yaml
spec:
  replicas: 2
```

I applied the Deployment:

```bash
kubectl apply -f k8s/app.yaml
kubectl get pods -o wide
```

The ClaimDesk application uses the Docker image stored in Amazon ECR.

Both ClaimDesk replicas were successfully created and deployed on the EKS cluster.

### Step 5: Inspect Worker Node Capacity

```bash
kubectl describe nodes
```

The output showed that each registered worker node had a Pod capacity of 4.

With three registered nodes:

- Total worker nodes: 3
- Pod capacity per node: 4
- Total Pod slots: 12

### Step 6: Investigate Pending Pods

```bash
kubectl describe pod <pod-name>
```

Initially, the scheduler reported:

```text
0/3 nodes are available: 3 Too many pods.
```

This indicated that all three worker nodes had reached their configured Pod capacity.

I investigated the scheduling limitation and resolved it, allowing the second ClaimDesk replica to be created successfully.

### Step 7: Access ClaimDesk Using Port Forwarding

```bash
kubectl port-forward svc/claimdesk 8080:80
```

In another terminal, I tested the application:

```bash
curl http://localhost:8080/health
```

Response:

```json
{"status":"ok"}
```

This confirmed that ClaimDesk was accessible through the Kubernetes Service.

### Step 8: Set Up Python Virtual Environment

While preparing to run the database seed script, I encountered a missing `httpx` module.

I used a Python virtual environment to avoid installing packages directly into the system-managed Python environment.

```bash
sudo apt update
sudo apt install -y python3-venv python3-pip

python3 -m venv venv
source venv/bin/activate

python -m pip install httpx
```

### Step 9: Run Database Seeding

```bash
python scripts/seed.py http://localhost:8080
```

Database seeding and verification of inserted claims are yet to be completed.

## 5. Issues Encountered

### 5.1 Worker Node Pod Capacity

- Each worker node had a configured Pod capacity of 4.
- Three registered workers provided 12 Pod slots.
- Kubernetes system Pods, PostgreSQL and ClaimDesk occupied these slots.
- Initially, the second ClaimDesk replica remained Pending.
- The scheduler reported `Too many pods`.
- I investigated and resolved the scheduling limitation, allowing both ClaimDesk replicas to run successfully.

### 5.2 AWS vCPU Quota

When attempting to scale the managed node group to four workers, the fourth worker failed to launch.

AWS reported:

```text
VcpuLimitExceeded

You have requested more vCPU capacity than your current vCPU limit of 8 allows.
```

The node group entered the `DEGRADED` state.

The applicable EC2 vCPU quota needs to be checked in AWS Service Quotas for `ap-southeast-2`.

### 5.3 Python Dependency Installation

- The default `python` command was unavailable.
- Using `python3` revealed that `httpx` was missing.
- Installing packages into system Python was blocked by PEP 668.
- I prepared a Python virtual environment to resolve this issue.

## 6. Important Concepts Learned

| Concept | Understanding |
|---|---|
| Amazon EKS | Managed Kubernetes service provided by AWS. |
| Amazon ECR | Stores and manages Docker images for deployment. |
| Worker Node | EC2 instance that runs Kubernetes Pods. |
| Instance Type | Defines worker hardware resources, such as `t3.micro`. |
| Pod | Smallest deployable unit in Kubernetes. |
| Deployment | Manages application Pods and desired replicas. |
| Replica | An instance of an application Pod maintained by a Deployment. |
| Service | Provides a stable network endpoint to access Pods. |
| ConfigMap | Stores non-sensitive application configuration. |
| Secret | Stores sensitive configuration values. |
| Scheduler | Assigns Pods to suitable worker nodes. |
| Pod Capacity | Maximum number of Pods supported by a worker node. |
