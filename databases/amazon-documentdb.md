# Amazon DocumentDB

**Tags:** `#core` `#exam-tip`

Fully managed **MongoDB-compatible** document database. Uses same MongoDB drivers, tools, and application code. Built on **Aurora-style architecture** with decoupled compute and storage.

## Key Features

- **MongoDB compatibility** — seamless migration from MongoDB
- Up to **16 instances** per cluster (1 primary + 15 read replicas)
- Storage auto-scales in **10 GB increments** up to **128 TiB**
- **6-way replication** across 3 AZs (Aurora storage layer)
- Continuous backup to **S3** with PITR
- **Regional service** — operates within a single AWS region

## Architecture

```mermaid
flowchart TB
    App[Application] --> CE[Cluster Endpoint<br/>Read-Write]
    App --> RE[Reader Endpoint<br/>Load-Balanced Reads]
    CE --> Primary[Primary Instance]
    RE --> R1[Replica 1]
    RE --> R2[Replica 2]
    RE --> R3[Replica ...]
    subgraph Storage["Cluster Volume (6 copies, 3 AZs)"]
        S1[AZ1] & S2[AZ2] & S3[AZ3]
    end
    Primary --> Storage
    R1 --> Storage
```

| Component | Details |
|-----------|---------|
| **Primary Instance** | Handles all read-write operations |
| **Read Replicas** | Up to 15, read-only, failover targets |
| **Cluster Volume** | Shared storage, 6 copies across 3 AZs |
| **Cluster Endpoint** | Routes to primary (read-write) |
| **Reader Endpoint** | Load-balanced across replicas (read-only) |

## High Availability

- **Automatic failover** to one of up to 15 replicas in other AZs
- If no replicas exist → DocumentDB creates a **new instance** automatically
- Scaling compute/memory completes in **minutes**

## Security

- **Encryption at rest:** AWS KMS
- **Encryption in transit:** TLS (MongoDB wire protocol)
- **Network isolation:** Amazon VPC
- **Access control:** IAM-based authentication
- Backups, snapshots, and replicas are **encrypted within the cluster**

## Backup & Recovery

| Feature | Details |
|---------|---------|
| **Continuous Backup** | Automatic to S3 |
| **PITR** | Restore to any second within retention period (up to last 5 min) |
| **Retention Period** | Up to **35 days** |
| **Snapshots** | Manual snapshots available |

## TTL (Time to Live)

- Set expiration time on documents (seconds since Unix epoch)
- Expired items **auto-deleted** without write costs
- Keeps database lean by removing stale data

## Instance Classes

- Configurable memory/compute per instance
- Can be **modified** as workload evolves
- Not all classes available in every region

## Exam Tips `#exam-tip`

- **MongoDB-compatible** = use when migrating from MongoDB to AWS
- **Aurora-style storage** = 6 copies, 3 AZs, decoupled compute/storage
- Up to **15 read replicas** with automatic failover
- Storage scales automatically up to **128 TiB**
- **Regional service** — not global like DynamoDB Global Tables
- PITR retention up to **35 days**
- TTL deletes don't incur **write costs**

## Gotchas `#gotcha`

- **Regional only** — no built-in cross-region replication
- Not all instance classes available in all regions
- MongoDB compatibility is **not 100%** — some features may differ
- TTL expiration uses Unix epoch seconds (not date objects)

## Related Topics

- [Amazon DynamoDB](./amazon-dynamodb.md)
- [AWS DMS](../migration/aws-dms.md)
