# Day 5 — ClaimDesk: Aurora PostgreSQL, HPA & NetworkPolicies

**Region:** `ap-south-2` (Hyderabad) | **Status:** Completed

## 1. Infrastructure Overview

| Component | Configuration |
|---|---|
| Kubernetes | kubeadm v1.37.4 |
| EC2 Nodes | Master: `i-073ed8b4e8688f8c1`, Worker: `i-0727abbec73f6b971` |
| VPC | `172.31.0.0/16` |
| Database | Aurora PostgreSQL 17.9, Serverless v2 (0.5–4 ACU) |
| DB Cluster | `claimdesk-pg-cluster` |
| DB Port | 5432, private access |
| ECR Image | `945752100047.dkr.ecr.ap-south-2.amazonaws.com/dev/claimdesk:hyderabad-v1` |
| Kubernetes | Namespace: `claimdesk`, 2 replicas |
| Service | Port 80 → 8000 |
| HPA | CPU 70%, minimum 2, maximum 4 replicas |
| Security | Default-deny NetworkPolicies |

**Endpoints:**
- Writer: `claimdesk-pg-cluster.cluster-cfucuaq82hl6.ap-south-2.rds.amazonaws.com`
- Reader: `claimdesk-pg-cluster.cluster-ro-cfucuaq82hl6.ap-south-2.rds.amazonaws.com`

## 2. Managed Database Setup

- Created DB subnet group `claimdesk-db-subnets` across three AZs.
- Writer in `ap-south-2c`, reader in `ap-south-2a`.
- Private database, encrypted storage and 1-day backups.
- Security group allows TCP 5432 only from Kubernetes nodes.

```bash
aws rds describe-db-clusters --db-cluster-identifier claimdesk-pg-cluster --region ap-south-2
aws rds describe-db-instances --region ap-south-2 --filters Name=db-cluster-id,Values=claimdesk-pg-cluster
```

## 3. Database Secrets

Credentials stored in AWS Secrets Manager (`claimdesk/database`) and synchronised to Kubernetes Secret `claimdesk-db-secret`.

```bash
DATABASE_URL=$(aws secretsmanager get-secret-value --secret-id claimdesk/database --query SecretString --output text | jq -er '.DATABASE_URL')
printf '%s' "$DATABASE_URL" | kubectl -n claimdesk create secret generic claimdesk-db-secret --from-file=DATABASE_URL=/dev/stdin --dry-run=client -o yaml | kubectl apply -f -
kubectl -n claimdesk rollout restart deployment/claimdesk
```

Connection uses PostgreSQL port `5432` with `sslmode=require`.

## 4. Docker and ECR

Built and published the non-root ClaimDesk image to Amazon ECR.

```bash
docker build -t claimdesk:hyderabad-v1 ./claims-app
aws ecr get-login-password --region ap-south-2 | docker login --username AWS --password-stdin 945752100047.dkr.ecr.ap-south-2.amazonaws.com
docker tag claimdesk:hyderabad-v1 945752100047.dkr.ecr.ap-south-2.amazonaws.com/dev/claimdesk:hyderabad-v1
docker push 945752100047.dkr.ecr.ap-south-2.amazonaws.com/dev/claimdesk:hyderabad-v1
```

## 5. Kubernetes Deployment

Manifests in `claims-app/k8s/`: namespace, configmap, secret template, deployment, service, HPA and network policy.

```bash
kubectl apply -f claims-app/k8s/namespace.yaml
kubectl apply -f claims-app/k8s/configmap.yaml
kubectl apply -f claims-app/k8s/deployment.yaml
kubectl apply -f claims-app/k8s/service.yaml
kubectl rollout status deployment/claimdesk -n claimdesk
kubectl get all -n claimdesk
```

Application initialises the database through `init_db()` during startup.

## 6. Horizontal Pod Autoscaler (HPA)

Installed Metrics Server and configured CPU-based autoscaling.

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.2/components.yaml
kubectl top nodes
kubectl top pods -n claimdesk
kubectl apply -f claims-app/k8s/hpa.yaml
kubectl get hpa -n claimdesk
kubectl describe hpa claimdesk-hpa -n claimdesk
```

**Configuration:** CPU target 70%, minimum 2 replicas, maximum 4, scale-down stabilisation 300 seconds. Replicas increase under load and decrease when demand drops.

## 7. NetworkPolicies

Implemented default-deny security with explicit permissions.

| Policy | Purpose |
|---|---|
| `claimdesk-default-deny` | Blocks ingress and egress by default |
| `claimdesk-allow-ingress` | Allows approved clients and node probes on TCP 8000 |
| `claimdesk-allow-egress` | Allows DNS and PostgreSQL TCP 5432 |
| `claimdesk-client-allow-egress` | Allows approved clients to access ClaimDesk |

```bash
kubectl apply -f claims-app/k8s/network-policy.yaml
kubectl get networkpolicy -n claimdesk
kubectl describe networkpolicy -n claimdesk
```

**Expected Traffic:**

| Traffic | Result |
|---|---|
| Approved client → ClaimDesk (8000) | Allowed |
| ClaimDesk → DNS (53) | Allowed |
| ClaimDesk → Aurora (5432) | Allowed |
| Unauthorised pod → Aurora | Denied |
| ClaimDesk → Internet (443) | Denied |

Database egress is restricted to TCP 5432 within VPC CIDR `172.31.0.0/16`; the RDS security group adds protection.

## 8. Application and Database Testing

```bash
kubectl -n claimdesk port-forward service/claimdesk 8080:80
curl http://localhost:8080/health
curl http://localhost:8080/ready
curl http://localhost:8080/info
curl http://localhost:8080/claims
```

**Submit a Claim:**

```bash
curl -X POST http://localhost:8080/claims -H 'Content-Type: application/json' -d '{"policy_number":"MM-POL-10234","customer_name":"Priya Nair","claim_type":"motor","amount":"45000.00","description":"Car damaged in an accident"}'
```

**Database Verification:**

```bash
psql "host=<RDS_WRITER_ENDPOINT> port=5432 dbname=postgres user=claimdesk_app sslmode=require" -c '\dt' -c 'SELECT COUNT(*) FROM claims;'
```

**Self-Healing:**

```bash
kubectl -n claimdesk delete pods -l app=claimdesk
kubectl -n claimdesk get pods -w
```

Kubernetes recreates deleted pods while existing claims remain stored in Aurora.

## 9. Production Considerations

- Vertical scaling: Increase Aurora ACU capacity.
- Multi-AZ: Provides availability and automatic failover.
- Read replicas: Improve read scalability.
- Cross-region replication: Supports disaster recovery.
- Replica promotion: Update `DATABASE_URL` and restart Deployment.

Standard PostgreSQL does not support active-active cross-region writes.

## 10. Final Verification

**Local:** Python compilation passed, Docker build successful, PostgreSQL tests: **4 passed**.

**AWS:** Both EC2 nodes operational, Kubernetes v1.37.4 running, Aurora private and encrypted, writer and reader across two AZs, ECR image published.

**Outcome:** ClaimDesk successfully deployed with managed database persistence, automatic scaling, restricted network access and Kubernetes self-healing.

No credentials or decoded Secrets included.