# AWS Database Migration Service (DMS)

**Tags:** `#core` `#exam-tip` `#important`

Fully managed service for **migrating databases** to AWS quickly, securely, and with minimal downtime. Supports **homogeneous** and **heterogeneous** migrations with **continuous data replication** via CDC.

## Migration Types `#exam-tip`

| Type | Example | Schema Tool |
|---|---|---|
| **Homogeneous** | Oracle → Oracle, MySQL → MySQL | DMS handles automatically |
| **Heterogeneous** | SQL Server → Aurora, Oracle → PostgreSQL | **AWS SCT** (Schema Conversion Tool) |

## Supported Sources & Targets `#core`

| Sources | Targets |
|---|---|
| On-prem: Oracle, SQL Server, MySQL, MariaDB, PostgreSQL, MongoDB, SAP, DB2 | AWS: RDS, Aurora, Redshift, DynamoDB, S3 |
| AWS: RDS (incl. Aurora), S3, DocumentDB | Streaming: Kinesis, MSK (Kafka) |
| Azure: Azure SQL Database | Other: OpenSearch, Neptune, Redis, Babelfish |
| EC2: Any of the above self-managed | On-prem: Oracle, SQL Server, MySQL, etc. |

## Replication Architecture `#exam-tip`

```mermaid
graph LR
    Source[Source DB<br/>On-prem / AWS / Azure] --> RI[Replication Instance<br/>EC2 in VPC]
    RI --> Target[Target DB<br/>AWS Service]
    Source -.->|CDC: Read DB logs| RI
    RI -.->|Full Load + Changes| Target
```

- **Replication Instance**: EC2 instance in VPC performing the migration
- Source DB **remains operational** during migration (minimal downtime)

## Migration Tasks `#exam-tip`

| Task Type | Description |
|---|---|
| **Full Load** | Migrate all existing data |
| **Full Load + CDC** | Migrate existing data + **replicate ongoing changes** |
| **CDC Only** | Only replicate changes (after initial migration) |

### Change Data Capture (CDC) `#important`
- Captures changes from **database transaction logs**
- Uses source engine's **native APIs**
- Enables **near real-time synchronization**
- Supports continuous replication (not just one-time migration)

## Schema Conversion `#exam-tip`

| Workload | Source | Target | Tool |
|---|---|---|---|
| **OLTP** | SQL Server, Oracle | MySQL, PostgreSQL, Aurora | **AWS SCT** |
| **OLAP** | Teradata, Oracle | **Amazon Redshift** | **AWS SCT** |
| **Homogeneous** | Any → Same engine | Same engine | DMS (built-in) |

- **AWS SCT** (Schema Conversion Tool) runs locally, converts schemas before DMS migration
- DMS handles **data type conversions** automatically

## Target-Specific Details `#exam-tip`

### Migration to S3
- Default format: **CSV**
- Optional: **Apache Parquet** (compact, faster queries)
- Useful for data lake ingestion

### Migration to Redshift
- Cluster must be in **same account and region** as replication instance
- Data flows: Source → S3 bucket → Redshift tables
- Two-stage process (S3 staging)

## High Availability `#important`

| Feature | Details |
|---|---|
| **Multi-AZ** | Synchronous standby replica in different AZ |
| **Failover** | Automatic failover to standby |
| **SSL** | Encrypted connections between source and target |

## DMS vs DataSync vs Snow Family `#exam-tip`

| Feature | DMS | DataSync | Snow Family |
|---|---|---|---|
| **Purpose** | **Database migration** | **File/object transfer** | **Offline bulk transfer** |
| **Data type** | Databases (schema + data) | Files (NFS, SMB, HDFS, S3) | Any data (physical device) |
| **CDC/Replication** | **Yes** | Scheduled sync | No |
| **Schema conversion** | **Yes (with SCT)** | No | No |
| **Network** | Online | Online (agent-based) | **Offline** (ship device) |
| **Speed** | Depends on DB size | Up to 10 Gbps | Ship device |
| **Use case** | DB-to-DB migration | Large file transfers | >1 week to transfer online |

## Exam Tips `#exam-tip`

- **"Database migration"** → **DMS**
- **"Heterogeneous migration"** → DMS + **SCT**
- **"Continuous replication"** or **"CDC"** → DMS ongoing replication
- **"Source stays online"** during migration → DMS feature
- **"Teradata to Redshift"** → SCT + DMS
- **"S3 as target"** → DMS writes CSV or **Parquet**
- **"Redshift target"** → staged through S3, same account/region
- **Multi-AZ** for HA replication instances

## Gotchas `#gotcha`

- **Heterogeneous** migrations need **SCT first** to convert schema
- Redshift target must be **same account and region** as replication instance
- DMS is for **databases** — use DataSync for file transfers
- CDC reads **transaction logs** — source DB must have logging enabled
- Replication instance is an **EC2 instance** (not serverless) — size matters
- **Cannot** directly migrate to S3 Glacier — land in S3 first, then lifecycle

## Related Topics
- [Amazon RDS](../databases/amazon-rds.md) - Relational database service
- [Amazon Redshift](../databases/amazon-redshift.md) - Data warehouse target
- [Amazon S3](../storage/amazon-s3.md) - Object storage target
- [Amazon Aurora](../databases/amazon-aurora.md) - MySQL/PostgreSQL compatible
