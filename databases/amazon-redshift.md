# Amazon Redshift

**Tags:** `#core` `#exam-tip`

Fully managed, **petabyte-scale** cloud data warehouse optimized for **OLAP** (analytics and reporting). Uses **columnar storage**, **MPP** (massively parallel processing), and integrates with S3, Glue, Athena, and Kinesis.

## Architecture

```mermaid
flowchart TB
    Client[Client Apps / BI Tools] --> LN[Leader Node]
    LN --> CN1[Compute Node 1]
    LN --> CN2[Compute Node 2]
    LN --> CN3[Compute Node N]
    CN1 --> S1[Slice 1] & S2[Slice 2]
    CN2 --> S3[Slice 3] & S4[Slice 4]
```

| Component | Role |
|-----------|------|
| **Leader Node** | Parses SQL, creates execution plans, coordinates compute nodes |
| **Compute Nodes** | Execute queries, each has dedicated CPU/memory |
| **Slices** | Partitions within compute nodes for parallel processing |

## Data Distribution Styles `#important`

| Style | Description | Best For |
|-------|-------------|----------|
| **AUTO** | Redshift picks KEY or ALL based on table size | Default, let Redshift decide |
| **KEY** | Rows with same key value on same slice | Tables frequently joined on that column |
| **EVEN** | Round-robin across all slices | No natural join key, prevents skew |
| **ALL** | Full table copy on every node | Small dimension tables, eliminates network joins |

## Data Loading & Export

### COPY Command `#exam-tip`
- **Fastest way** to bulk load data into Redshift
- Sources: **S3, EMR, DynamoDB, SSH remote hosts**
- Formats: JSON, CSV, Avro, **Parquet**, ORC
- Requires: table name, data source, **IAM role**
- Uses **parallel processing** across slices

```sql
COPY my_table
FROM 's3://bucket/data/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftRole'
FORMAT AS PARQUET;
```

### UNLOAD Command
- Exports query results to **S3** (text, JSON, **Parquet**)
- Supports SSE-S3, SSE-KMS, and client-side encryption
- **Parquet** is fastest to unload and saves most S3 storage
- Requires SELECT privileges + S3 write permission

```sql
UNLOAD ('SELECT * FROM my_table')
TO 's3://bucket/output/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftRole'
FORMAT AS PARQUET;
```

## Redshift Spectrum

- Query data **directly in S3** without loading into Redshift
- Supports structured and semi-structured data (JSON, Parquet, ORC)
- Uses external data catalog (AWS Glue, Athena, Hive metastore)
- Leverages MPP for fast execution
- **Does not support UPDATE operations** on external tables

## Federated Queries

- Query **external databases** (e.g., RDS PostgreSQL, Aurora) from Redshift
- No data movement or duplication required
- **Amazon Timestream not supported** as federated source

## Data Sharing

- Share **live data** between Redshift clusters / Serverless endpoints
- No data replication or copying needed
- Cross-account and cross-region capable

## Redshift Serverless

- **Auto-scales** compute up/down based on usage
- **No charges** during idle periods
- Ideal for **sporadic, unpredictable** workloads
- No cluster management overhead

## Performance Optimization

### Sort Keys
- Columns used in **WHERE, JOIN, ORDER BY** → set as sort keys
- Reduces data scanned → faster queries

### Materialized Views `#exam-tip`
- **Precomputed** query results stored in Redshift
- Ideal for repeated, complex queries
- Can be auto-refreshed via **Query Editor v2** schedules
- Enables near real-time analytics on large datasets

### Concurrency Scaling
- Automatically adds **transient clusters** for burst read/write demand
- Users see current data regardless of which cluster processes query
- Pay only for time concurrency clusters are active

### Result Caching
- Repeated identical queries served from cache
- No compute cost for cached results

### VACUUM Command

| Command | Purpose |
|---------|---------|
| `VACUUM FULL` | Reclaim space + rebuild indexes + re-sort |
| `VACUUM DELETE ONLY` | Reclaim space only (auto-runs) |
| `VACUUM SORT ONLY` | Re-sort rows without reclaiming space |
| `VACUUM REINDEX` | Analyze interleaved sort keys + full vacuum |

## Workload Management (WLM)

- **Automatic WLM** (recommended): Redshift dynamically allocates resources
- Prioritizes **shorter queries** over long-running ones
- Routes queries to main cluster or **concurrency scaling cluster**
- Measure success with **queries per second** (system throughput)
- Configure queues by **user groups** or **query groups**

## System Tables & Views `#exam-tip`

| Table/View | Purpose |
|------------|---------|
| **STL_ALERT_EVENT_LOG** | Identifies queries with potential performance issues |
| **STL_QUERY_METRICS** | Query text, start/end time, execution duration |
| **STL_WLM_QUERY** | CPU time, rows read, disk spills |
| **STL_USAGE_CONTROL** | WLM config changes, paused/canceled queries |
| **STV_BLOCKLIST** | Blocks marked for deletion (vacuum operations) |
| **STV_TBL_PERM** | Permanent table disk space usage |
| **SVV** views | DB objects with transient STV references |
| **SYS** views | Query/workload monitoring (provisioned + serverless) |
| **SVCS** views | Queries on main + concurrency scaling clusters |

## Locking `#gotcha`

| Lock Mode | Acquired By | Blocks |
|-----------|-------------|--------|
| **AccessExclusiveLock** | DDL (ALTER, DROP, TRUNCATE) | All other locks |
| **AccessShareLock** | SELECT, UPDATE, DELETE, UNLOAD | Only AccessExclusive |
| **ShareRowExclusiveLock** | COPY, INSERT, UPDATE, DELETE | AccessExclusive + ShareRowExclusive |

- **Table-level locks** (not row-level like most RDBMS)
- TRUNCATE hanging? → Find PID with `pg_terminate_backend`, or reboot cluster

## Security & Access

- **RBAC:** hierarchical roles with inherited permissions
- **Row-level security:** restrict access to specific rows by role
- **Database groups:** manage permissions at group level
- **GRANT/REVOKE:** fine-grained table/view/schema permissions
- **Amazon Cognito** integration for user authentication
- **ODBC/JDBC** connections for third-party tools
- **Data API:** run SQL without managing connections (async, ideal for microservices)

## Logging & Auditing

| Log | Records |
|-----|---------|
| **Connection Log** | Auth attempts, connections, disconnections |
| **User Log** | DB user definition changes |
| **User Activity Log** | Queries executed by users |

- Logs stored in **S3** — no DB permissions needed to access
- **CloudTrail** integration for API-level audit trail

## Reliability & Scaling

| Feature | Details |
|---------|---------|
| **Multi-AZ** | Run across multiple AZs simultaneously (RA3) |
| **Cluster Relocation** | Move cluster to another AZ in one step (RA3, no cost) |
| **Elastic Resize** | Add/remove nodes in minutes |
| **Concurrency Scaling** | Auto-add transient clusters for burst queries |
| **Automated Snapshots** | Free, cross-region copy supported |
| **RA3 Managed Storage** | Hot data on SSD, cold data auto-offloaded to S3 |

## Lambda UDF

- Create **scalar UDFs** in any Lambda-supported language
- Use `CREATE EXTERNAL FUNCTION` linked to Lambda ARN
- Requires IAM role with Lambda invoke permissions

## Extras for Exam

- **Star schema** = fact table + dimension tables (ideal for Redshift)
- **Streaming Ingestion** from Kinesis Data Streams (near real-time, high volume, low latency)
- **MERGE** = combined INSERT + UPDATE in one operation

---

## Database Selection Guide `#exam-tip`

| Criteria | Service | Why |
|----------|---------|-----|
| **OLTP relational** | Amazon RDS / Aurora | Transactional workloads, row-based |
| **OLAP analytics** | **Amazon Redshift** | Columnar, MPP, petabyte-scale |
| **Key-value / document NoSQL** | Amazon DynamoDB | Serverless, single-digit ms latency |
| **MongoDB compatible** | Amazon DocumentDB | Managed MongoDB, JSON documents |
| **Cassandra compatible** | Amazon Keyspaces | Serverless Cassandra, wide-column |
| **Graph relationships** | Amazon Neptune | Billions of relationships, ms latency |
| **In-memory / caching** | Amazon MemoryDB | Redis-compatible, durable, sub-ms |
| **Query S3 directly** | Athena / Redshift Spectrum | Serverless SQL on S3 data |
| **Real-time analytics** | Redshift + Kinesis Streaming Ingestion | Near real-time from streams |
| **Cross-DB analytics** | Redshift Federated Queries | Query RDS/Aurora from Redshift |
| **Zero-ETL analytics** | Aurora → Redshift Zero-ETL | Transactional data in Redshift in seconds |

## Exam Tips `#exam-tip`

- **COPY** = fastest bulk load; **UNLOAD** = export to S3
- **Spectrum** = query S3 without loading; **no UPDATE** on external tables
- **Distribution KEY** = co-locate joined data; **ALL** = small dimension tables
- **Concurrency Scaling** = burst queries; **Elastic Resize** = change node count
- **STL_ALERT_EVENT_LOG** for performance issues; **STL_QUERY_METRICS** for query analysis
- **Serverless** = best for sporadic workloads, no idle charges
- **VACUUM** auto-runs DELETE ONLY; run FULL/SORT ONLY manually for sort optimization
- **RA3 + Managed Storage** = independent compute/storage scaling
- **WLM automatic mode** is recommended — prioritizes short queries
- **Parquet** = preferred format for both COPY and UNLOAD (fastest, smallest)

## Gotchas `#gotcha`

- Redshift uses **table-level locks** (not row-level)
- **Spectrum cannot UPDATE** external S3 tables
- Federated queries **don't support Timestream**
- Engine upgrades cause **downtime**
- VACUUM must be run manually for SORT ONLY and FULL operations
- **Leader node** handles queries that don't need compute nodes — can be a bottleneck
- Data skew from poor distribution key choice degrades performance

## Related Topics

- [Amazon S3](../storage/amazon-s3.md)
- [AWS Glue](../analytics/aws-glue.md)
- [Amazon Athena](../analytics/amazon-athena.md)
- [Amazon QuickSight](../analytics/amazon-quicksight.md)
