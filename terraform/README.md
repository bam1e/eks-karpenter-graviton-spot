# EKS Cluster with Karpenter — Terraform

This Terraform module deploys a production-ready EKS cluster on AWS with Karpenter autoscaling, supporting both x86 (amd64) and arm64 (Graviton) instances using Spot and On-Demand capacity.

## Architecture Overview

- **EKS Cluster** — Latest Kubernetes version in a dedicated VPC
- **Karpenter v1.0.6** — Node autoscaler with a NodePool covering both x86 and arm64
- **Graviton instances** — arm64 supported in NodePool for better price/performance
- **Spot instances** — NodePool prefers Spot with automatic On-Demand fallback
- **VPC** — Dedicated VPC with public and private subnets across 3 AZs

## Prerequisites

- AWS CLI configured with sufficient permissions
- Terraform >= 1.5.0
- kubectl installed
- helm installed

## Usage

### 1. Clone and initialise

```bash
git clone <repo-url>
cd terraform
terraform init
```

### 2. Configure variables (optional)

Create a `terraform.tfvars` file:

```hcl
aws_region      = "eu-west-1"
cluster_name    = "my-eks-cluster"
cluster_version = "1.29"
environment     = "production"
```

### 3. Deploy

```bash
terraform plan
terraform apply
```

### 4. Configure kubectl

```bash
aws eks --region eu-west-1 update-kubeconfig --name my-eks-cluster
```

### 5. Verify Karpenter is running

```bash
kubectl get pods -n karpenter
kubectl get nodepools
kubectl get ec2nodeclasses
```

---

## Running Pods on Specific Architectures

### Run a pod on x86 (amd64) instance

Use `nodeSelector` with `kubernetes.io/arch: amd64` to target an x86 node:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-x86-app
  namespace: default
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-x86-app
  template:
    metadata:
      labels:
        app: my-x86-app
    spec:
      nodeSelector:
        kubernetes.io/arch: amd64
      containers:
        - name: my-app
          image: nginx:latest
          resources:
            requests:
              cpu: "500m"
              memory: "256Mi"
            limits:
              cpu: "1"
              memory: "512Mi"
```

Apply and verify:

```bash
kubectl apply -f x86-deployment.yaml
kubectl get pods -o wide
# The NODE column will show an amd64 instance
```

---

### Run a pod on arm64 (Graviton) instance

Use `nodeSelector` with `kubernetes.io/arch: arm64` to target a Graviton node:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-graviton-app
  namespace: default
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-graviton-app
  template:
    metadata:
      labels:
        app: my-graviton-app
    spec:
      nodeSelector:
        kubernetes.io/arch: arm64
      containers:
        - name: my-app
          image: nginx:latest   # nginx official image is multi-arch
          resources:
            requests:
              cpu: "500m"
              memory: "256Mi"
            limits:
              cpu: "1"
              memory: "512Mi"
```

Apply and verify:

```bash
kubectl apply -f arm64-deployment.yaml
kubectl get pods -o wide
# The NODE column will show an arm64 (Graviton) instance
```

> **Important:** When targeting arm64/Graviton, always use multi-architecture container images. Official images from Docker Hub (nginx, python, node, etc.) are multi-arch by default. For custom images, build with `docker buildx build --platform linux/amd64,linux/arm64`.

---

### Force Spot vs On-Demand capacity type

To explicitly request a Spot instance:

```yaml
nodeSelector:
  kubernetes.io/arch: arm64
  karpenter.sh/capacity-type: spot
```

To explicitly request On-Demand (for production-critical workloads):

```yaml
nodeSelector:
  kubernetes.io/arch: amd64
  karpenter.sh/capacity-type: on-demand
```

---

## How Karpenter Works Here

1. A pod is scheduled with `nodeSelector: kubernetes.io/arch: arm64`
2. Karpenter detects the pod is pending (no node matches)
3. Karpenter reads the NodePool — sees arm64 and Spot are both allowed
4. Karpenter launches a Graviton Spot instance (e.g., m6g.xlarge) in seconds
5. Pod is scheduled on the new node automatically
6. When the pod is deleted, Karpenter consolidates and terminates the node

---

## Cleanup

```bash
terraform destroy
```

---

## Cost Optimisation Notes

- Graviton (arm64) instances offer up to **40% better price/performance** vs x86
- Spot instances offer up to **90% discount** vs On-Demand
- Karpenter consolidation removes underutilised nodes automatically
- Use Spot for stateless/fault-tolerant workloads, On-Demand for stateful or critical workloads

---

## Variables

| Variable | Description | Default |
|---|---|---|
| `aws_region` | AWS region | `eu-west-1` |
| `cluster_name` | EKS cluster name | `opsfleet-eks` |
| `cluster_version` | Kubernetes version | `1.29` |
| `vpc_cidr` | VPC CIDR block | `10.0.0.0/16` |
| `environment` | Environment name | `production` |

## Outputs

| Output | Description |
|---|---|
| `cluster_name` | EKS cluster name |
| `cluster_endpoint` | EKS API endpoint |
| `cluster_version` | Kubernetes version |
| `vpc_id` | VPC ID |
| `configure_kubectl` | Command to configure kubectl access |
