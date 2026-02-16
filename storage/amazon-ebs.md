# Amazon EBS

**Tags:** `#core` `#exam-tip`

High-performance **block storage** for Amazon EC2. Persistent, AZ-scoped volumes for databases, boot volumes, and transactional workloads. Automatically replicated within its AZ.

## Volume Types `#exam-tip`

| Type | Category | Max IOPS | Max Throughput | Use Case |
|---|---|---|---|---|
| **gp3** (General Purpose SSD) | SSD | 16,000 | 1,000 MiB/s | Default; most workloads |
| **gp2** (General Purpose SSD) | SSD | 16,000 | 250 MiB/s | Legacy general purpose |
| **io2 Block Express** | SSD | 256,000 | 4,000 MiB/s | Mission-critical, highest IOPS |
| **io1** (Provisioned IOPS) | SSD | 64,000 | 1,000 MiB/s | Databases, latency-sensitive |
| **st1** (Throughput Optimized HDD) | HDD | 500 | 500 MiB/s | Big data, data warehouses, logs |
| **sc1** (Cold HDD) | HDD | 250 | 250 MiB/s | Infrequent access, lowest cost |

> **Cannot use HDD (st1/sc1) as boot volumes** — only SSD types.

## Key Features

- **AZ-scoped** — volume and EC2 instance must be in same AZ
- **Persistent** — data survives instance stop/restart (unlike instance store)
- **Elastic Volumes** — change size, type, IOPS on-the-fly without detaching or downtime
- **Encryption** — KMS-managed; encrypts data at rest, in transit, snapshots, and volumes from snapshots
- **Auto-replication** — within the AZ for hardware failure protection

## Instance Store vs EBS `#exam-tip`

| Feature | **EBS** | **Instance Store** |
|---|---|---|
| Persistence | Persists after stop | **Ephemeral** — lost on stop/terminate |
| Network | Network-attached (slight latency) | Physically attached (lowest latency) |
| Use Case | Databases, persistent data | Cache, temp data, scratch space |
| Boot Volume | Yes | Yes (but data lost on stop) |

> Default: root EBS volume **deleted on termination** (can be changed). Non-root EBS volumes persist.

## EBS Multi-Attach `#exam-tip`

- **Only io1/io2** volumes
- Attach to **multiple Linux Nitro EC2 instances** in **same AZ**
- Read/write access from all attached instances
- Use case: clustered applications needing shared block storage

## Snapshots & Backups

- **Incremental** — only changed blocks are stored
- Stored in **S3** (managed by AWS)
- Enable **point-in-time recovery**
- Automated backup retention: **up to 35 days**
- Use **Amazon DLM** (Data Lifecycle Manager) to automate snapshot creation, retention, and deletion

## RAID Configurations

| Config | Purpose | Trade-off |
|---|---|---|
| **RAID 0** (Striping) | Higher performance | No redundancy |
| **RAID 1** (Mirroring) | Fault tolerance | Lower usable capacity |

## CloudWatch Recovery

- CloudWatch alarms can **auto-recover impaired EC2 instances**
- Recovered instance retains: instance ID, private IPs, EIPs, metadata
- **In-memory data is lost** during recovery (instance reboots)

## Exam Tips `#exam-tip`

- **EBS = single AZ, single instance** (unless Multi-Attach io1/io2)
- **gp3** is the default recommendation — independent IOPS and throughput provisioning
- **io2 Block Express** for highest IOPS (up to 256K) — mission-critical databases
- **st1** for sequential throughput (big data); **sc1** for cold infrequent data
- **Elastic Volumes** = resize/change type without downtime
- **Instance Store** = ephemeral, highest I/O; use for cache/temp only
- **Snapshots are incremental** and stored in S3
- **DLM** automates snapshot lifecycle for compliance

## Gotchas `#gotcha`

- EBS volumes **cannot span AZs** — must be same AZ as EC2 instance
- **Multi-Attach only works** with io1/io2 on Linux Nitro instances
- **Root EBS volume deleted by default** on instance termination
- Instance Store data **lost on stop, terminate, or hardware failure**
- **HDD volumes (st1/sc1) cannot be boot volumes**
- Snapshot retention for automated backups: **max 35 days**
- **Network-attached** = slightly higher latency than instance store

## Related Topics

- [Amazon EC2](../compute/amazon-ec2.md) — Compute instances
- [Amazon EFS](./amazon-efs.md) — Shared file storage
- [Amazon S3](./amazon-s3.md) — Object storage
