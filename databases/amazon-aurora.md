# Amazon Aurora

**Tags:** `#core` `#exam-tip`

Fully managed relational database compatible with **MySQL** and **PostgreSQL**. Separates **compute from storage**, auto-scales storage up to **128 TiB**. Delivers up to **5x MySQL** and **3x PostgreSQL** throughput.

## Key Features

- **6 copies of data** across 3 AZs (synchronous replication)
- Up to **15 read replicas** with sub-10ms replica lag
- **Continuous backup** to S3, no performance impact
- **Serverless** option for intermittent workloads
- **Global Database** for cross-region DR
- **Zero-ETL integration** with Amazon Redshift

## Architecture

```mermaid
flowchart TB
    subgraph Compute
        W[Writer Instance]
        R1[Reader 1]
        R2[Reader 2]
        R3[Reader ...]
    end
    subgraph Storage["Shared Storage Volume (up to 128 TiB)"]
        S1[AZ1: 2 copies]
        S2[AZ2: 2 copies]
        S3[AZ3: 2 copies]
    end
    W --> Storage
    R1 --> Storage
    R2 --> Storage
    R3 --> Storage
```

- **No standby instances** (unlike RDS Multi-AZ) — read replicas serve as failover targets
- 6 storage nodes are at the **storage layer**, not compute nodes

## Data Replication `#important`

- Writes to primary → **synchronously replicated** to 6 storage nodes across 3 AZs
- Data survives even if **all** DB instances go down (storage is independent)
- Read replicas share the **same underlying storage volume** as the primary

## Read Replicas

- Up to **15** replicas (vs 5 for RDS)
- **Asynchronous** visibility of new data (slight delay)
- Can be deployed **cross-region** (Aurora MySQL)
- **Two purposes:** read scaling + automatic failover

### Failover Priority `#exam-tip`

1. **Lowest tier number** (0–15) promoted first
2. If tied → **largest instance size**
3. If still tied → arbitrary selection within same tier

## Endpoints

| Endpoint | Purpose |
|----------|---------|
| **Cluster (Writer)** | Read-write → primary instance |
| **Reader** | Load-balanced reads across replicas |
| **Custom** | Route to subset of instances (different configs) |
| **Instance** | Direct connection to specific instance (debugging) |

## Aurora Serverless

- **Auto start/stop** and scale capacity based on demand
- **Pay per second** of active usage
- Ideal for: **infrequent, intermittent, unpredictable** workloads
- Switch between standard and serverless via console

## Aurora Global Database `#important`

| Feature | Details |
|---------|---------|
| **Replication** | Cross-region, typically < 1 second lag |
| **RTO** | Minutes |
| **RPO** | Seconds (unplanned), **0** (managed planned failover) |
| **Managed Planned Failover** | Syncs secondary before switching, RPO = 0 |
| **Unplanned Failover** | Manual cross-region failover, RPO in seconds |

## Cloning & Backtracking

### Cloning
- **Copy-on-write** protocol — fast, space-efficient
- Much faster than manual snapshots
- **Same region only**, max **15 clones** per source
- Great for testing/development environments

### Backtracking `#exam-tip`
- **Rewinds** DB cluster to a point in time (minutes, not hours)
- Does **not** create a new cluster (unlike PITR or snapshot restore)
- Only available for **Aurora MySQL**

## Backup & Restore

- **Continuous incremental** backups to S3
- **Retention:** 1–35 days
- **Latest restorable time:** within ~5 minutes of current time
- Backup window used for daily system backup within retention period
- No performance impact during backup

## Auto Scaling

- Automatically adds/removes read replicas based on demand
- Reduces over/under-provisioning costs
- No manual intervention needed

## Integrations

| Service | Integration |
|---------|-------------|
| **Amazon Redshift** | **Zero-ETL** — transactional data available in Redshift within seconds |
| **S3** | Continuous backup, export |
| **CloudWatch** | Monitoring and alarms |
| **Secrets Manager** | Credential rotation |

## Limitations

- **No native Amazon Cognito integration** for authentication
- Zero-ETL with Redshift is one-directional (Aurora → Redshift)

## Exam Tips `#exam-tip`

- **6 copies across 3 AZs** — highest durability among RDS engines
- **No standby instance** — replicas serve dual purpose (reads + failover)
- **Backtracking** rewinds in minutes without new cluster (Aurora MySQL only)
- **Cloning** uses copy-on-write, same region only
- **Global Database**: managed planned failover = **RPO 0**
- **Zero-ETL to Redshift** = near real-time analytics on transactional data
- **Serverless** = pay-per-second, auto scale to zero
- Failover promotes **lowest tier → largest size → arbitrary**

## Gotchas `#gotcha`

- Backtracking is **Aurora MySQL only** — not PostgreSQL
- Cloning is **same region only**, max 15 clones
- Read replicas share storage but have **slight read delay** (async visibility)
- Aurora does **not** have a standby like RDS Multi-AZ — don't confuse them
- Global Database unplanned failover is **manual**, not automatic

## Related Topics

- [Amazon RDS](./amazon-rds.md)
- [Amazon Redshift](./amazon-redshift.md)
- [AWS DMS](../migration/aws-dms.md)
