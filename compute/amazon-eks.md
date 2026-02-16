# Amazon EKS

**Tags:** `#core` `#exam-tip`

**Amazon Elastic Kubernetes Service (EKS)** is a fully managed Kubernetes service for deploying, managing, and scaling containerized applications. **Cloud-agnostic** Kubernetes makes EKS ideal for multi-cloud/hybrid strategies.

## Key Features

- **Managed Kubernetes** - AWS manages control plane; minimal operational overhead
- **EC2 + Fargate** - Run worker nodes on EC2 or serverless Fargate
- **Multi-Cloud Compatible** - Standard Kubernetes; portable from on-premises or other clouds
- **Regional Deployment** - One cluster per region for HA/DR

## EKS vs ECS `#exam-tip`

| Feature | **EKS** | **ECS** |
|---|---|---|
| **Orchestrator** | Kubernetes (open source) | AWS-proprietary |
| **Portability** | Multi-cloud / hybrid | AWS only |
| **Complexity** | Higher (Kubernetes ecosystem) | Lower (simpler to start) |
| **Scaling Unit** | Pods | Tasks |
| **Node Management** | Managed/Self-managed/Fargate | EC2/Fargate |
| **Best For** | Kubernetes-native, multi-cloud, advanced scheduling | AWS-native, simpler container workloads |

## Node Management Options `#exam-tip`

| Type | Description | Management |
|---|---|---|
| **Managed Node Groups** | EKS creates/manages EC2 nodes in ASG | Automatic |
| **Self-Managed Nodes** | You provision EC2 and register to cluster | Manual |
| **Fargate** | Serverless; no nodes to manage | None |

- Managed Node Groups support **On-Demand** and **Spot Instances** for cost optimization

## Storage Integration (CSI) `#exam-tip`

| Storage | Type | Fargate Compatible |
|---|---|---|
| **Amazon EBS** | Block storage (persistent volumes) | No |
| **Amazon EFS** | Shared file storage | **Yes** |
| **FSx for Lustre** | High-performance file system | No |
| **FSx for NetApp ONTAP** | Enterprise storage | No |

- Use **StorageClass manifest** to configure storage in cluster
- **Ephemeral volumes** tied to pod lifecycle for low-latency (node RAM)

## Scaling `#exam-tip`

### Horizontal Pod Autoscaler (HPA)
- Auto-adjusts pod count based on **CPU/memory** metrics
- Scale up during high traffic; scale down during low traffic

### Karpenter (formerly Carpenter)
- Dynamically provisions **right-sized nodes** (GPU, memory-optimized, etc.)
- Reduces waste by matching node type to workload demands

### Cluster Autoscaler (ASG)
- Scales **EC2 node count** based on pending pod resource requests
- Adds nodes when pods can't be scheduled; removes underutilized nodes

## Security & Access Control `#exam-tip`

### IAM Roles for Service Accounts (IRSA)
- Assign **IAM roles directly to Kubernetes pods**
- Granular, least-privilege access to AWS resources (S3, DynamoDB, etc.)

### Taints & Tolerations
- **Taints** on nodes repel most pods
- **Tolerations** on pods allow scheduling on tainted nodes
- Use for workload isolation and resource segregation

## Monitoring

- **CloudWatch Container Insights** - Metrics, logs, real-time dashboards
- Auto-collects data from EKS clusters
- Troubleshooting and performance optimization

## When to Choose EKS `#exam-tip`

- **Kubernetes-native** workloads with existing K8s expertise
- **Migrating** from on-premises or multi-cloud Kubernetes
- Need **advanced scheduling** (taints, tolerations, affinity rules)
- **GPU workloads** requiring specific EC2 instance types
- **HPA** for responsive, metric-based pod scaling

## Exam Tips `#exam-tip`

- Choose **EKS** when question mentions Kubernetes, multi-cloud, or on-prem migration
- Choose **ECS** for simpler, AWS-native container workloads
- **IRSA** = IAM roles attached to pods (not nodes) for least-privilege access
- **Fargate** mode = serverless Kubernetes (no node management)
- **EFS** = only storage option compatible with **Fargate** on EKS
- **Karpenter** = intelligent node provisioning (right-sizes automatically)
- **HPA** = pod-level scaling; **Cluster Autoscaler** = node-level scaling

## Gotchas `#gotcha`

- EKS is more complex than ECS; requires Kubernetes knowledge
- **EBS volumes** are AZ-scoped and NOT compatible with Fargate
- Fargate on EKS has limitations (no DaemonSets, limited storage options)
- One EKS cluster per region for HA (not cross-region by default)
- Self-managed nodes require manual patching and upgrades

## Related Topics

- [Amazon ECS](./amazon-ecs.md)
- [Amazon ECR](./amazon-ecr.md)
- [Amazon EC2](./amazon-ec2.md)
