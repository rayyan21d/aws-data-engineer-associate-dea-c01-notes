# Amazon RDS

**Tags:** `#core` `#exam-tip`

Fully managed relational database service supporting six engines: **Aurora, PostgreSQL, MySQL, MariaDB, Oracle, SQL Server**. Handles provisioning, patching, backups, and scaling. **Not meant for Big Data** workloads.

## Key Features

- **Managed service** — no OS/engine patching by user
- **Multi-AZ** for HA, **Read Replicas** for read scaling
- **Automated backups** to S3 with point-in-time recovery
- **Storage Auto Scaling** — grows automatically, zero downtime
- **Supports up to 5 read replicas** (engine-dependent)

## High Availability `#important`

### Multi-AZ Deployments

- **Synchronous** replication to standby in another AZ
- Failover: **60–120 seconds**, standby takes over primary DNS
- Standby **cannot serve reads/writes** during normal operations
- **Cross-region Multi-AZ not supported** — use Cross-Region Read Replicas instead

### Read Replicas

- **Asynchronous** replication
- Same-region or **cross-region**
- Can be **promoted** to standalone DB for DR
- Up to **5 replicas** per source instance

```mermaid
flowchart LR
    A[Primary DB] -->|sync| B[Multi-AZ Standby]
    A -->|async| C[Read Replica 1]
    A -->|async| D[Read Replica 2]
    A -->|async cross-region| E[Cross-Region Replica]
```

## Backup & Recovery

| Feature | Details |
|---------|---------|
| **Automated Backups** | Enabled by default, stored in S3, PITR to any second in retention window |
| **Manual Snapshots** | User-initiated, persist until deleted, shareable across accounts |
| **Cross-Region Backups** | Automated backups + snapshots can be copied cross-region |
| **Retention** | 0–35 days (automated), indefinite (manual) |

## Security

- **Encryption at rest:** AWS KMS (must enable at creation)
- **Encryption in transit:** SSL/TLS (auto-created certs)
- **Access control:** VPC Security Groups, IAM roles
- **VPC support:** Yes — isolate in private subnets

### Encrypting an Existing Unencrypted DB `#gotcha`

> Snapshot unencrypted DB → Copy snapshot **with encryption** → Restore from encrypted snapshot

## Scaling

| Method | Description |
|--------|-------------|
| **Vertical** | Change instance type (involves downtime) |
| **Horizontal** | Add Read Replicas for read traffic |
| **Storage Auto Scaling** | Automatic, no downtime |

## Caching with ElastiCache

- Place **ElastiCache** (Redis/Memcached) in front of RDS
- Reduces read load, improves latency
- Minimally invasive to implement

## Upgrades & Maintenance `#gotcha`

- **Engine upgrades require downtime** — both primary & standby upgraded simultaneously
- **OS patches** use rolling approach: patch standby → promote → patch old primary
- Set **DNS TTL < 30 seconds** to ensure fast failover resolution

## DR Strategies

| Strategy | RTO | Description |
|----------|-----|-------------|
| **Pilot Light** | Minutes–hours | Minimal critical systems always running in AWS |
| **Warm Standby** | Minutes | Scaled-down but fully functional environment |
| **Multi-Site** | Near-zero | Active-active across AWS and on-prem |

## Best Practices

- Monitor with **CloudWatch** (CPU, memory, replica lag, storage)
- Enable **Enhanced Monitoring** for OS-level metrics
- Schedule backups during **low write IOPS** periods
- **PostgreSQL:** enable `autovacuum`, supports `LOCK` command, PostGIS for spatial data
- **MySQL/MariaDB:** partition tables approaching 16 TiB, keep < 10,000 tables per instance

## Exam Tips `#exam-tip`

- **Multi-AZ ≠ read scaling** — standby is for failover only
- **Read Replicas = read scaling + DR** (can be promoted)
- **Cannot encrypt existing DB directly** — must snapshot → copy encrypted → restore
- **RDS is for OLTP**, not Big Data or OLAP (use Redshift for that)
- **Storage Auto Scaling** = automatic, no downtime, no manual intervention
- **Cross-Region Read Replicas** for DR, not Cross-Region Multi-AZ
- Aurora offers **5x MySQL / 3x PostgreSQL** throughput vs standard RDS

## Gotchas `#gotcha`

- Multi-AZ standby **cannot serve read traffic**
- Engine version upgrades cause downtime **even with Multi-AZ**
- Encryption must be enabled at **creation time** (workaround: snapshot + copy)
- Read Replicas use **async** replication — slight lag possible
- DNS caching can delay failover — set TTL < 30s

## Related Topics

- [Amazon Aurora](./amazon-aurora.md)
- [AWS DMS](../migration/aws-dms.md)
- [AWS IAM](../security/aws-iam.md)
