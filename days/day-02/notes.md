
# ClaimDesk Deployment on AWS EKS

## 1. Objective

My objective was to deploy the ClaimDesk application on Amazon EKS using a containerized Docker image stored in Amazon ECR.

I configured the Kubernetes resources required to run ClaimDesk and PostgreSQL, explored worker node management, and tested application availability.

## 2. What I Achieved
1. I created an EKS cluster in the ap-southeast-2 region.
2. I created a managed node group using t3.micro EC2 instances.
3. I built a production-ready Docker image for ClaimDesk.
4. I tagged and pushed the Docker image to Amazon ECR.
5. I configured Kubernetes access using AWS CLI and kubeconfig.
6. I created Kubernetes manifests for ConfigMap, Secret, PostgreSQL and ClaimDesk.
7. I deployed PostgreSQL and ClaimDesk on EKS.
8. I successfully configured and deployed 2 ClaimDesk replicas.
9. I inspected worker nodes, Pods, Deployments and Services using kubectl.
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

## 3. Step-by-Step Implementation

### Step 1: Configure EKS Access

Updated the local kubeconfig to connect to the EKS cluster.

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

Configured the ClaimDesk Deployment in `k8s/app.yaml` with two replicas.

```yaml
spec:
  replicas: 2
```

Applied the Deployment:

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

In another terminal:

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

## 4. Issues Encountered

### 4.1 Worker Node Pod Capacity

- Each worker node had a configured Pod capacity of 4.
- Three registered workers provided 12 Pod slots.
- Kubernetes system Pods, PostgreSQL and ClaimDesk occupied these slots.
- Initially, the second ClaimDesk replica remained Pending.
- The scheduler reported `Too many pods`.
- I resolved the scheduling limitation and successfully created the second ClaimDesk replica.

### 4.2 AWS vCPU Quota

When attempting to scale the managed node group to four workers, the fourth worker failed to launch.

AWS reported:

```text
VcpuLimitExceeded

You have requested more vCPU capacity than your current vCPU limit of 8 allows.
```

The node group entered the `DEGRADED` state.

The applicable EC2 vCPU quota needs to be checked in AWS Service Quotas for `ap-southeast-2`.

### 4.3 Python Dependency Installation

- The default `python` command was unavailable.
- Using `python3` revealed that `httpx` was missing.
- Installing packages into system Python was blocked by PEP 668.
- A Python virtual environment was prepared to resolve this.

## 5. Important Concepts Learned

| Concept | Understanding |
|---|---|
| Amazon EKS | Managed Kubernetes service provided by AWS. |
| Amazon ECR | Stores Docker images for deployment. |
| Worker Node | EC2 instance that runs Kubernetes Pods. |
| Instance Type | Defines worker hardware resources, such as `t3.micro`. |
| Pod | Smallest deployable unit in Kubernetes. |
| Deployment | Manages application Pods and desired replicas. |
| Service | Provides a stable network endpoint to access Pods. |
| ConfigMap | Stores non-sensitive application configuration. |
| Secret | Stores sensitive configuration values. |
| Scheduler | Assigns Pods to suitable worker nodes. |
| Pod Capacity | Maximum number of Pods supported by a worker node. |
| `emptyDir` | Temporary storage associated with a Pod's lifetime. |
