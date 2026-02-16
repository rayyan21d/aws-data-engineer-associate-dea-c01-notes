# AWS Glue

**Tags:** `#core` `#exam-tip`

Fully managed **serverless ETL** service built on Apache Spark. Automates data discovery, transformation, and loading. Includes the **Glue Data Catalog** — the central metadata repository used by Athena, EMR, Redshift Spectrum, and Lake Formation.

## Core Components `#core`

```mermaid
graph LR
    Sources[Data Sources<br/>S3, RDS, JDBC] --> Crawlers[Glue Crawlers]
    Crawlers --> Catalog[Glue Data Catalog]
    Catalog --> ETL[Glue ETL Jobs]
    ETL --> Targets[Targets<br/>S3, Redshift, RDS]
    Catalog --> Athena[Athena]
    Catalog --> Redshift[Redshift Spectrum]
```

| Component | Purpose |
|-----------|---------|
| **Data Catalog** | Central metadata repository (tables, schemas, partitions) |
| **Crawlers** | Auto-discover schema, create/update catalog tables |
| **ETL Jobs** | Spark-based data transformation (Python/Scala) |
| **Workflows** | Orchestrate crawlers, jobs, and triggers |
| **Schema Registry** | Schema validation for streaming data |
| **DataBrew** | Visual (no-code) data preparation |

## Glue Data Catalog `#exam-tip`

- **Central metadata store** for data lake
- Used by **Athena, EMR, Redshift Spectrum, Lake Formation**
- **Resource policies** control access to metadata (separate from S3 data policies)
- Stores: databases, tables, partitions, schema, location
- Supports **partition indexes** for faster `GetPartitions` calls

### Crawlers
- Scan S3 (or JDBC sources) → infer schema → create/update catalog tables
- Detect **schema changes** and new **partitions**
- Schedule at regular intervals to keep catalog current

## ETL Jobs

### Job Types

| Type | Engine | Use Case |
|------|--------|----------|
| **Spark** | Apache Spark | Large-scale distributed ETL |
| **Spark Streaming** | Spark Structured Streaming | Real-time ETL from Kinesis/Kafka/MSK |
| **Ray** | Ray.io | Python-heavy ML/AI workloads |
| **Python Shell** | Python | Lightweight transforms, simple scripts |

### DPUs (Data Processing Units)
- 1 DPU = **4 vCPUs + 16 GB memory**
- Billed per DPU-hour consumed
- Use **Job Run Monitoring** to right-size DPU allocation
- **Auto-scaling** adjusts DPUs dynamically

### DynamicFrames
- Extends Spark DataFrames for **semi-structured data**
- Handles schema changes, nested structures, arrays automatically
- No need to flatten complex JSON/XML before processing `#exam-tip`

### Key Transforms

| Transform | Purpose |
|-----------|---------|
| **ResolveChoice** | Handle ambiguous/mixed data types in a column |
| **FindMatches ML** | ML-powered deduplication (no common key needed) |
| **Pivot** | Convert rows to columns for analytics |
| **Server-side filtering** | Partition predicates on DynamicFrame creation |

### Job Bookmarks `#exam-tip`
- Track processed data between runs
- Enable **incremental loads** — only process new/changed data
- Avoid reprocessing entire dataset

## Glue Data Quality
- Define **custom validation rules** within ETL workflows
- Detect missing values, duplicates, outliers, inconsistencies
- Metrics, alerts, and visualizations for pipeline health

## Glue Schema Registry
- **Version-controlled schemas** for streaming data
- Validates records from Kinesis/Kafka against schema
- Prevents data corruption from schema drift
- Works with **KPL, KCL, Kafka SerDe**

## Sensitive Data Detection
- Detect **PII** using pattern matching + ML
- Scan by row or by column
- **Mask, remove, or replace** PII data
- Supports custom entity definitions
- Compliance: GDPR, HIPAA `#exam-tip`

## DataBrew (Visual ETL)
- **No-code** data preparation with 250+ built-in transforms
- **Data profiling** — auto-generate statistics, detect anomalies
- **Custom data quality rules** — duplicates, ranges, uniqueness
- **PII detection and masking** — ML-powered
- Integrates with S3, Redshift, RDS

## Security

- **Encryption at rest**: KMS for Data Catalog and job outputs
- **Encryption in transit**: SSL/TLS
- **VPC deployment** — access data privately without internet
- **JDBC/ODBC** with **Secrets Manager** for credential management
- **Catalog resource policies** — control metadata access (IAM-based)

## Best Practices

- **Partition data** by commonly queried columns (date, region)
- **Avoid small files** — Spark performance degrades; use compaction
- **Broadcast joins** — broadcast smaller DataFrame to avoid shuffle
- **Partition indexes** — speed up `GetPartitions` API calls
- **Partition projection** — calculate partitions from table properties (faster than lookup)
- **CloudWatch monitoring** — track DPU usage, job duration, errors

## Git Integration
- Sync Glue jobs with **GitHub, GitLab, Bitbucket**
- Push/pull jobs to Glue Studio
- Supports **CI/CD pipelines** for ETL development

## Exam Tips `#exam-tip`

- **Glue Data Catalog** = central metadata store for entire data lake
- **Crawlers** auto-discover schema — schedule regularly
- **Job Bookmarks** = incremental processing (avoid full reprocessing)
- **DynamicFrames** handle semi-structured data without schema definition
- **ResolveChoice** = fix mixed data types in columns
- **FindMatches ML** = deduplication without common key
- **Schema Registry** = enforce schemas on streaming data
- **DataBrew** = no-code visual data prep (exam may test vs Glue ETL)
- **Catalog resource policies** ≠ S3 data policies (separate concerns)
- **1 DPU = 4 vCPU + 16 GB** — use monitoring to right-size

## Gotchas `#gotcha`

- **Catalog policies** control metadata access; **S3 policies** control data access — must configure both
- Glue Crawlers can **overwrite manual schema changes** — be careful with scheduling
- Small files = poor Spark performance — compact before processing
- Python Shell jobs are **not** Spark-based — limited to single-node execution
- Streaming ETL has **at-least-once** delivery — design for idempotency
- Job Bookmarks don't work with all data sources — verify compatibility

## Related Topics
- [Amazon S3](../storage/amazon-s3.md) - Object storage
- [Amazon Athena](./amazon-athena.md) - Serverless query
- [AWS Lake Formation](./aws-lake-formation.md) - Data lake governance
- [Amazon Redshift](../databases/amazon-redshift.md) - Data warehouse
