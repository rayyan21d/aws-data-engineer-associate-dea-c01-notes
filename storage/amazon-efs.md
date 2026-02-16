# Amazon EFS

**Tags:** `#core` `#exam-tip`

Fully managed, serverless **NFS file system** that scales automatically. Shared across multiple EC2 instances and AZs. Ideal for workloads needing concurrent file access — web serving, big data, content management, dev environments.

## Key Features

- **Auto-scaling** — grows/shrinks with data; no pre-provisioning
- **Multi-AZ** — data replicated across AZs; 11 9s durability
- **NFS protocol** (NFSv4) — shared access from multiple instances
- **Linux-only** — NOT compatible with Windows (use FSx for Windows)
- **Thousands of concurrent NFS connections**
- **Pay-per-GB** — only pay for storage used

## Throughput Modes `#exam-tip`

| Mode | Behavior | Best For |
|---|---|---|
| **Bursting** (default) | Scales with file system size | Variable/spiky workloads |
| **Provisioned** | Fixed throughput independent of size | High throughput relative to small storage |
| **Elastic** | Auto-scales up to 3 GiB/s read, 1 GiB/s write | Unpredictable workloads |

## Storage Classes

| Class | Cost | Use Case |
|---|---|---|
| **EFS Standard** | Standard | Frequently accessed files |
| **EFS Infrequent Access (IA)** | Up to 92% lower | Rarely accessed; retrieval fee applies |
| **EFS Archive** | Lowest | Long-term cold storage |

- **Lifecycle Management** auto-transitions files to IA/Archive based on access patterns (e.g., after 30 days)
- Lifecycle Management **moves files, does NOT delete them**

## Security & Access Control

- **VPC Security Groups** — control network access to mount targets
- **IAM Policies** — control who can mount/access the file system
- **POSIX Permissions** — UID/GID-based file-level access control
- **EFS Access Points** — enforce specific UID/GID per application; granular access
- **Encryption** — at rest and in transit supported

## EFS with Lambda `#exam-tip`

- Lambda functions can **mount EFS** for persistent shared storage
- Lambda must be **deployed in a VPC** to access EFS
- Use case: shared data across invocations, ML model loading
- **Cold start latency** may increase with EFS

## EBS vs EFS Quick Comparison `#exam-tip`

| Feature | **EBS** | **EFS** |
|---|---|---|
| Type | Block storage | File storage (NFS) |
| Access | Single EC2 (Multi-Attach io1/io2) | Multiple EC2 across AZs |
| Scale | Up to 16 TiB/volume | Petabytes (auto) |
| AZ | Single AZ | Multi-AZ |
| OS | Linux + Windows | **Linux only** |
| Pricing | Per GB + IOPS | Per GB + throughput mode |
| Protocol | Block device | NFS v4 |
| Use Case | Databases, boot volumes | Shared storage, CMS, big data |

## Use Cases

- **Web serving & CMS** — shared content across instances
- **Big data & analytics** — shared datasets, high throughput
- **Dev environments** — shared repos/build artifacts across CI/CD
- **Media workflows** — collaborative editing, rendering

## Exam Tips `#exam-tip`

- **EFS = shared file storage across AZs** — choose when multiple EC2 need same files
- **Linux only** — Windows → use FSx for Windows File Server
- **Elastic throughput** = best for unpredictable workloads
- **Lifecycle Management** = auto-move to IA for cost savings (up to 92%)
- **Access Points** = per-application UID/GID enforcement
- **Lambda + EFS** = persistent storage for serverless (requires VPC)
- **EFS vs EBS**: EFS = multi-instance/multi-AZ shared; EBS = single instance/single AZ

## Gotchas `#gotcha`

- **Linux only** — no Windows support (common trick question)
- **NFS protocol** — not block storage; different performance characteristics
- **IA tier has retrieval fees** — not free to access infrequently stored files
- **Lifecycle Management doesn't delete** — only moves between tiers
- **Lambda + EFS increases cold start latency**
- **No support for Windows** even through workarounds — use **Amazon FSx**
- Bursting throughput scales with **file system size**, not request volume

## Related Topics

- [Amazon EBS](./amazon-ebs.md) — Block storage
- [Amazon S3](./amazon-s3.md) — Object storage
- [Amazon EC2](../compute/amazon-ec2.md) — Compute instances
- [AWS Lambda](../compute/aws-lambda.md) — Serverless compute
