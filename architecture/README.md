# Cloud Architecture Design — Innovate Inc.

## Overview

This document outlines the cloud infrastructure architecture for Innovate Inc., a startup deploying a web application with a Python/Flask REST API backend, React SPA frontend, and PostgreSQL database. The design prioritises security, scalability, cost efficiency, and CI/CD readiness.

**Cloud Provider: AWS**

AWS is recommended over GCP for Innovate Inc. due to its mature ecosystem, extensive managed service offerings, broader documentation and community, and the availability of EKS as a production-grade managed Kubernetes service.

---

## 1. Cloud Environment Structure

### Recommended Account Structure: 3 AWS Accounts

| Account | Purpose |
|---|---|
| **Management** | Billing, IAM identity, AWS Organizations, audit logs |
| **Non-Production** | Development and staging environments |
| **Production** | Live customer-facing environment |

### Justification

Separating accounts provides:
- **Security isolation** — a breach in one environment cannot affect another
- **Billing clarity** — separate cost tracking per environment
- **Blast radius reduction** — mistakes in non-production cannot affect production
- **Compliance** — production data is fully isolated from development

All accounts are managed under a single AWS Organization with consolidated billing and centralised SCPs (Service Control Policies) applied from the Management account.

---

## 2. Network Design

### VPC Architecture

Each environment (non-production and production) has its own dedicated VPC:

```
Production VPC (10.0.0.0/16)
├── Public Subnets (10.0.1.0/24, 10.0.2.0/24, 10.0.3.0/24)
│   └── Application Load Balancer
│   └── NAT Gateway
├── Private Subnets (10.0.10.0/24, 10.0.11.0/24, 10.0.12.0/24)
│   └── EKS Worker Nodes
│   └── Application Pods
└── Database Subnets (10.0.20.0/24, 10.0.21.0/24, 10.0.22.0/24)
    └── RDS PostgreSQL (Multi-AZ)
```

- **3 Availability Zones** — all resources distributed across 3 AZs for high availability
- **Public subnets** — only the load balancer and NAT gateways are public
- **Private subnets** — EKS nodes never have public IPs
- **Database subnets** — isolated subnet group with no internet access whatsoever

### Network Security

- **Security Groups** — least privilege, only necessary ports between tiers
- **NACLs** — subnet-level firewall rules as additional layer
- **No public IPs on nodes** — all outbound traffic via NAT Gateway
- **WAF** — AWS WAF attached to the Application Load Balancer to block OWASP Top 10
- **AWS Shield Standard** — enabled by default for DDoS protection
- **VPC Flow Logs** — all network traffic logged to CloudWatch and S3 for audit

---

## 3. High-Level Architecture Diagram

```
                         INTERNET
                            |
                     [Route 53 DNS]
                            |
                    [CloudFront CDN]
                    (React SPA + Cache)
                            |
                   [WAF + AWS Shield]
                            |
              [Application Load Balancer]
              (Public Subnet — HTTPS only)
                    /               \
           [EKS Node]           [EKS Node]
           (Private)            (Private)
              |                     |
    [Flask API Pod]         [Flask API Pod]
    [React Pod]             [React Pod]
              \                   /
               \                 /
            [RDS PostgreSQL]
         (Database Subnet — Multi-AZ)
              Primary | Replica
                      |
              [AWS Secrets Manager]
              (DB credentials)
                      |
              [S3 — DB Backups]
```

---

## 4. Compute Platform — Kubernetes (EKS)

### EKS Cluster Setup

- **Managed Node Groups** — AWS manages node lifecycle, patching and upgrades
- **Private endpoint** — EKS API server accessible only from within VPC
- **IRSA** — IAM Roles for Service Accounts for pod-level AWS permissions
- **Cluster Autoscaler or Karpenter** — automatic node scaling based on pod demand

### Node Groups Strategy

| Node Group | Purpose | Instance Type | Scaling |
|---|---|---|---|
| **System** | CoreDNS, metrics-server, ingress | m5.large | 2–3 nodes fixed |
| **Application** | Flask API and React pods | m5.xlarge Spot + On-Demand | 2–20 nodes auto |
| **Graviton** | Cost-optimised workloads | m6g.xlarge Spot | 0–10 nodes auto |

### Scaling Strategy

- **Horizontal Pod Autoscaler (HPA)** — scales pods based on CPU and memory metrics
- **Cluster Autoscaler / Karpenter** — adds or removes nodes based on pending pods
- **Pod Disruption Budgets** — ensure minimum availability during node changes
- Start small (2 nodes) and let autoscaling handle growth to millions of users

### Containerisation Strategy

**Image Building:**
- Dockerfiles for both Flask API and React frontend
- Multi-stage builds to minimise image size
- Images stored in **Amazon ECR (Elastic Container Registry)**
- ECR image scanning enabled — blocks vulnerable images from deploying

**Deployment Process:**
- Helm charts for all application deployments
- Separate values files per environment (dev, staging, production)
- Rolling update strategy — zero downtime deployments
- Readiness and liveness probes on all pods

---

## 5. Database — Amazon RDS PostgreSQL

### Recommended Service: Amazon RDS for PostgreSQL

**Justification over self-managed PostgreSQL:**
- Automated patching and minor version upgrades
- Built-in Multi-AZ failover (automatic, typically under 60 seconds)
- Automated daily backups with point-in-time recovery
- Performance Insights for query monitoring
- Storage auto-scaling — no manual disk management
- Native AWS integration with Secrets Manager and IAM

### Configuration

| Setting | Value |
|---|---|
| **Instance class** | db.t4g.medium (start small, scale up) |
| **Multi-AZ** | Enabled — automatic failover to standby replica |
| **Storage** | 100GB gp3, auto-scaling enabled up to 1TB |
| **Encryption** | AES-256 at rest via AWS KMS |
| **SSL** | Required for all connections |
| **Backups** | Automated daily snapshots, 35-day retention |

### Backups and High Availability

- **Automated snapshots** — daily, stored in S3, 35-day retention
- **Point-in-time recovery** — restore to any second within retention period
- **Cross-region snapshot copy** — production snapshots copied to secondary region
- **Read replica** — optional for analytics workloads to offload primary

### Disaster Recovery

| Scenario | Recovery Method | RTO | RPO |
|---|---|---|---|
| Instance failure | Multi-AZ automatic failover | < 60 seconds | 0 |
| Data corruption | Point-in-time restore | < 30 minutes | < 5 minutes |
| Region failure | Cross-region snapshot restore | < 2 hours | < 24 hours |

---

## 6. CI/CD Pipeline

```
Developer Push
      |
[GitHub / GitLab]
      |
[CI Pipeline — GitHub Actions / GitLab CI]
  ├── Run tests (pytest, jest)
  ├── Build Docker images
  ├── Scan images (ECR scanning / Trivy)
  ├── Push to Amazon ECR
  └── Update Helm chart values
      |
[CD — ArgoCD on EKS]
  ├── Detects chart change in Git
  ├── Deploys to non-production first
  ├── Runs smoke tests
  └── Promotes to production (manual gate or automatic)
```

---

## 7. Security Summary

| Layer | Control |
|---|---|
| Network | VPC isolation, private subnets, WAF, Security Groups |
| Identity | IAM least privilege, IRSA for pods, MFA for humans |
| Data at rest | RDS encrypted with KMS, ECR images encrypted |
| Data in transit | TLS everywhere, SSL required for DB connections |
| Secrets | AWS Secrets Manager — no hardcoded credentials |
| Container | ECR image scanning, non-root containers, read-only filesystems |
| Audit | CloudTrail, VPC Flow Logs, RDS audit logs |
| Compliance | AWS Config rules for continuous compliance monitoring |

---

## 8. Cost Optimisation

- **Spot instances** for non-critical application pods — up to 90% savings
- **Graviton instances** — up to 40% better price/performance
- **RDS t4g** (Graviton) — 20% cheaper than equivalent x86
- **CloudFront** — reduces ALB traffic and costs for static assets
- **S3 lifecycle policies** — move old backups to Glacier automatically
- **Resource requests/limits** — prevent pod resource waste
- **Karpenter consolidation** — removes underutilised nodes automatically

---

## 9. Scaling Path — From Hundreds to Millions of Users

| Phase | Users | Changes |
|---|---|---|
| **Launch** | Hundreds/day | 2 nodes, db.t4g.medium, basic monitoring |
| **Growth** | Thousands/day | HPA active, read replica added, CloudFront tuned |
| **Scale** | Hundreds of thousands | Multi-region considered, caching layer (ElastiCache) |
| **Millions** | Millions/day | Global CloudFront, Aurora PostgreSQL, multi-region active-active |
