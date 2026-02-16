# Amazon EC2

**Tags:** `#core` `#exam-tip`

**Amazon Elastic Compute Cloud (EC2)** provides scalable virtual servers in the cloud. Part of AWS IaaS offering with full control over OS, networking, and storage.

## Architecture Overview

```mermaid
graph TB
    subgraph VPC
        subgraph Public Subnet
            ALB[Application Load Balancer]
            NAT[NAT Gateway]
        end
        subgraph Private Subnet AZ-1
            EC2A[EC2 Instance]
            EBS1[EBS Volume]
            EC2A --- EBS1
        end
        subgraph Private Subnet AZ-2
            EC2B[EC2 Instance]
            EBS2[EBS Volume]
            EC2B --- EBS2
        end
    end
    ALB --> EC2A
    ALB --> EC2B
    EC2A --> EFS[Amazon EFS - Shared]
    EC2B --> EFS
    EC2A --> NAT --> Internet
```

## Instance Types `#exam-tip`

| Family | Series | Optimized For | Example Use Case |
|---|---|---|---|
| **General Purpose** | T-series (t4g, t3), M-series (m6i, m5) | Balanced compute/memory/network | Web servers, small DBs |
| **Compute Optimized** | C-series (c7g, c5) | High-performance processors | Batch processing, video encoding |
| **Memory Optimized** | R-series (r6g, r5) | High memory capacity | In-memory caches, real-time analytics |
| **Storage Optimized** | I-series (i3, i3en) | High sequential read/write | Data warehouses, distributed file systems |
| **Accelerated Computing** | P-series (p4d), Inf1 | GPUs/FPGAs | ML training, HPC, deep learning inference |

## Auto Scaling `#exam-tip`

- **Scaling Policies** - Add/remove instances based on metrics (CPU, memory, custom)
- **Health Checks** - EC2 status checks (default) + ELB health checks
- **Health Check Grace Period** - Waits before terminating unhealthy instances `#gotcha`
- **Launch Templates** - Define AMI, instance type, key pair, security groups, etc.

### Launch Template Tenancy Rules
- Template tenancy = **shared** (default) + VPC tenancy = **dedicated** → **dedicated** instances
- Template tenancy = **dedicated** + VPC tenancy = **default** → **dedicated** instances
- Can only change tenancy: **dedicated ↔ host** (after launch)

## Networking

### VPC Components
- **Subnets** - Public and private segments
- **Security Groups** - Stateful instance-level firewall (allow rules only)
- **Network ACLs** - Stateless subnet-level firewall (allow + deny rules)

### Load Balancers `#exam-tip`
| Type | Layer | Best For |
|---|---|---|
| **ALB** (Application) | Layer 7 | HTTP/HTTPS, path/host routing |
| **NLB** (Network) | Layer 4 | TCP, ultra-high throughput, low latency |
| **CLB** (Classic) | Layer 4/7 | Legacy (not recommended) |

### Elastic IP (EIP)
- Static IPv4 address; reassignable within region
- Maintains IP continuity if instance fails

## Storage Options `#exam-tip`

| Storage | Type | Persistence | Use Case |
|---|---|---|---|
| **EBS** | Block (network) | Persistent | Databases, boot volumes |
| **Instance Store** | Block (physical) | **Ephemeral** | Cache, temp data, buffers |
| **S3** | Object (API) | Persistent | Backups, data lake, logs |

- Instance Store = highest I/O performance but **data lost on stop/terminate** `#gotcha`

## Security

- **Security Groups** - Stateful; inbound allow auto-allows outbound response
- **Key Pairs** - SSH access; keep private key safe
- **IAM Roles** - Attach to EC2 for accessing other AWS services (no embedded credentials)
- **VPC Endpoints** - Secure data-in-transit between EC2 and EBS

## Pricing Models `#exam-tip`

| Model | Discount | Commitment | Best For |
|---|---|---|---|
| **On-Demand** | None | None | Short-term, unpredictable workloads |
| **Reserved Instances** | Up to **75%** | 1 or 3 years | Stable, predictable workloads |
| **Spot Instances** | Up to **90%** | None (can be interrupted) | Fault-tolerant, flexible workloads |
| **Savings Plans** | Up to **72%** | 1 or 3 years | Flexible or instance-specific commitment |

### Spot Instance Details
- **Spot Fleet** - Manage a set of Spot Instances to meet target capacity
- **Spot Blocks** - Fixed duration (1-6 hours) uninterrupted
- **2-minute warning** before termination `#exam-tip`

### Savings Plans Types
- **Compute Savings Plans** - Any instance, any region
- **EC2 Instance Savings Plans** - Specific instance family + region

## AWS Graviton `#exam-tip`

- Custom ARM-based processors by AWS
- **Up to 7x performance** vs first-gen Graviton
- Better **price/performance** than x86 instances
- Available in general purpose, compute, memory, storage optimized families
- **c6g.2xlarge** recommended for cost-effective data processing

## Tenancy Options

| Option | Description | Use Case |
|---|---|---|
| **Shared** | Default; multi-tenant hardware | Most workloads |
| **Dedicated Instance** | Single-tenant hardware | Compliance requirements |
| **Dedicated Host** | Full server control | License compliance, regulatory |

## AMI (Amazon Machine Image)

- Template for launching instances
- Includes: EBS snapshots, launch permissions, block device mapping
- **EBS-backed** vs **Instance Store-backed** AMIs

## Exam Tips `#exam-tip`

- **Spot Instances** = cheapest but can be interrupted with 2-min warning
- **Reserved Instances** = biggest savings for steady workloads
- **Graviton** instances = best price/performance for ARM-compatible workloads
- **Instance Store** = ephemeral; use for cache/temp only
- **Security Groups** are stateful; NACLs are stateless
- **Auto Scaling** uses launch templates; default health check = EC2 status
- **EBS volumes** are AZ-scoped; snapshots enable cross-AZ migration

## Gotchas `#gotcha`

- Instance Store data is **lost** on stop, terminate, or hardware failure
- Auto Scaling won't terminate unhealthy instance until **grace period expires**
- EBS root volume **deleted on terminate** by default
- Security Groups only support **allow** rules (no deny)
- Spot Instances can be terminated **anytime** by AWS
- Cannot change tenancy from shared to dedicated after launch

## Related Topics

- [Amazon EBS](../storage/amazon-ebs.md)
- [Amazon EFS](../storage/amazon-efs.md)
- [AWS Lambda](./aws-lambda.md)
- [Amazon ECS](./amazon-ecs.md)
