# Amazon Athena

**Tags:** `#core` `#exam-tip`

Serverless interactive query service that runs **SQL queries directly on Amazon S3** data. Pay only for data scanned ($5/TB). Integrates with **AWS Glue Data Catalog** for schema/metadata management.

## Architecture `#core`

```mermaid
graph LR
    S3[Amazon S3] --> GlueCatalog[Glue Data Catalog]
    GlueCatalog --> Athena[Amazon Athena]
    Athena --> QuickSight[QuickSight / BI Tools]
    Athena --> Federated[Federated Sources]
```

- **Serverless** — no infrastructure to manage
- **Glue Data Catalog** — stores table definitions, schema, partitions
- **Glue Crawlers** — auto-discover schema and populate catalog
- Supports **federated queries** to RDS, Redshift, DynamoDB, and more

## Supported Data Formats

| Format | Type | Key Benefit |
|--------|------|-------------|
| **CSV/TSV** | Row-based | Simple, widely used |
| **JSON** | Semi-structured | Nested data support |
| **Parquet** | Columnar | Best query performance, lowest cost |
| **ORC** | Columnar | Similar to Parquet, Hive-optimized |
| **Avro** | Row-based | Schema evolution, streaming-friendly |

> **Best practice:** Use **Parquet or ORC** for lowest cost and best performance `#exam-tip`

## Cost Optimization `#exam-tip`

- **Columnar formats** (Parquet/ORC) — scan only needed columns
- **Compress data** — reduces bytes scanned
- **Partition data** in S3 (e.g., by `year/month/day`) — skip irrelevant partitions
- **CTAS** (Create Table As Select) — convert formats, create summary tables
- **Query result reuse** — cache results with expiration time
- **Fewer large files > many small files** — better performance

## Key Features

### Workgroups
- Segregate users, queries, and **cost controls**
- Set **data scan limits** per workgroup — auto-stops queries when exceeded `#exam-tip`
- Separate query history and access permissions

### Federated Queries
- Query across **multiple data sources** (RDS, Redshift, DynamoDB, S3) in one SQL statement
- Uses **data source connectors** (Lambda-based)
- No ETL needed — query in place

### ACID Transactions (Apache Iceberg)
- Supports **INSERT, UPDATE, DELETE, MERGE** on S3 data
- **Time travel queries** — view data at any point in time
- **Schema evolution** — modify schema without rewriting data
- Uses `OPTIMIZE` command to compact small files

### Athena Notebooks
- Interactive **Apache Spark** environment (Python)
- Combine SQL queries + calculations + visualizations
- Ideal for iterative data exploration

### User Defined Functions (UDFs)
- Custom functions via **AWS Lambda**
- Extend SQL with custom logic (e.g., geospatial indexing)

### MSCK REPAIR TABLE
- Syncs partition metadata with actual S3 directory structure
- Run after adding new partitions outside of Glue `#exam-tip`

## Security

- **IAM** policies for query and data access control
- **S3 bucket policies** for data-level access
- **Encryption at rest**: SSE-S3, SSE-KMS, CSE
- **Encryption in transit**: SSL/TLS
- **Lake Formation** for fine-grained column/row/cell-level security

## Use Cases

- **Log analysis** — CloudTrail, VPC Flow Logs, ALB logs
- **Cost & usage reports** — query AWS billing data in S3
- **BI & reporting** — integrate with QuickSight, Tableau
- **Data lake exploration** — ad-hoc queries on raw data
- **Federated analytics** — cross-source queries without ETL

## Exam Tips `#exam-tip`

- Athena charges **per TB scanned** — columnar + compression + partitioning = lowest cost
- **Workgroup data scan limits** prevent runaway query costs
- Use **MSCK REPAIR TABLE** to sync new partitions
- **Federated queries** eliminate need to move data for cross-source analysis
- **CTAS** is the go-to for format conversion and creating optimized tables
- **Apache Iceberg** enables ACID transactions on S3 data lake
- Athena **cannot** query Kinesis Data Streams directly (use Firehose → S3 → Athena)

## Gotchas `#gotcha`

- Many small files degrade performance — use CTAS or Glue to compact
- CSV/JSON = full scan = expensive; always prefer columnar formats
- Partition metadata must be in Glue Catalog — new S3 folders need `MSCK REPAIR TABLE` or crawler
- Workgroup limits are per-workgroup, not per-query
- Federated queries require Lambda connectors deployed in your account

## Related Topics
- [AWS Glue](./aws-glue.md) - Serverless ETL and Data Catalog
- [Amazon S3](../storage/amazon-s3.md) - Object storage
- [AWS Lake Formation](./aws-lake-formation.md) - Data lake governance
