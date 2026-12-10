# Kubernetes Manifests

This directory contains the Kubernetes manifests for deploying the Container Vulnerability Scanner.

## Files

| File | Description |
|------|-------------|
| `namespace.yaml` | Namespace, NetworkPolicy, ResourceQuota, LimitRange |
| `postgres.yaml` | PostgreSQL StatefulSet with PVC |
| `api.yaml` | FastAPI Deployment, Service, HPA, PDB |
| `worker.yaml` | Trivy Worker Deployment with cache volume |
| `ingress.yaml` | Ingress with TLS and rate limiting |
| `argocd-app.yaml` | ArgoCD Application and AppProject |

## Create Secrets

The workload manifests only reference Secret names; they do not contain credential values. Create the required Secrets out of band before deployment. The commands below read values from your shell environment so the credentials do not appear in this repository:

```bash
kubectl create namespace vulnscan
kubectl -n vulnscan create secret generic postgres-secrets \
  --from-literal=POSTGRES_USER="$POSTGRES_USER" \
  --from-literal=POSTGRES_PASSWORD="$POSTGRES_PASSWORD" \
  --from-literal=POSTGRES_DB="$POSTGRES_DB"
kubectl -n vulnscan create secret generic api-secrets \
  --from-literal=DATABASE_URL="$DATABASE_URL"
kubectl -n vulnscan create secret generic worker-secrets \
  --from-literal=DATABASE_URL="$DATABASE_URL"
```

Use a secret manager or encrypted GitOps workflow for real deployments. Avoid entering secrets directly into shell history.

## Deployment Order

```bash
# 1. Apply namespace policies (the namespace already exists from secret setup)
kubectl apply -f namespace.yaml

# 2. Deploy PostgreSQL
kubectl apply -f postgres.yaml

# 3. Wait for PostgreSQL to be ready
kubectl wait --for=condition=ready pod -l app=postgres -n vulnscan --timeout=120s

# 4. Deploy API
kubectl apply -f api.yaml

# 5. Deploy Worker
kubectl apply -f worker.yaml

# 6. Deploy Ingress (optional)
kubectl apply -f ingress.yaml
```

## GitOps with ArgoCD

```bash
# Install ArgoCD Application
kubectl apply -f argocd-app.yaml
```

## Configuration

### Secrets

`postgres.yaml`, `api.yaml`, and `worker.yaml` expect the three Secrets created above. Rotate them through your secret-management workflow rather than editing the workload manifests.

### Ingress

Update `ingress.yaml`:
- Replace `vulnscan.example.com` with your domain
- Configure cert-manager issuer if using TLS

## Resource Requirements

| Component | CPU Request | CPU Limit | Memory Request | Memory Limit |
|-----------|-------------|-----------|----------------|--------------|
| PostgreSQL | 250m | 1000m | 512Mi | 1Gi |
| API | 100m | 500m | 256Mi | 512Mi |
| Worker | 250m | 1000m | 512Mi | 1Gi |

## Scaling

- **API**: Automatically scales 2-10 replicas based on CPU/memory
- **Worker**: Scales 1-5 replicas based on CPU/memory
- **PostgreSQL**: Single replica (use managed DB for HA)

## Monitoring

All pods expose Prometheus metrics:
- API: `:8000/metrics`
- PostgreSQL: `:9187/metrics` (with postgres_exporter sidecar)
