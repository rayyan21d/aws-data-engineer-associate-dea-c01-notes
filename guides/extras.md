# Exam Quick Facts

**Tags:** `#exam-tip` `#core`

Quick-reference facts, mnemonics, and gotchas for the AWS Data Engineer Associate (DEA-C01) exam. Review these before exam day.

---

## Data Formats & Storage `#exam-tip`

| Format | Type | Splittable | Schema Evolution | Best For |
|--------|------|------------|------------------|----------|
| **Parquet** | Columnar | Yes | Yes | Analytics, Athena, Redshift Spectrum |
| **ORC** | Columnar | Yes | Yes | Hive/EMR workloads |
| **Avro** | Row-based | Yes | Yes (best) | Schema evolution, streaming |
| **JSON** | Row-based | Yes (line-delimited) | No | APIs, semi-structured data |
| **CSV** | Row-based | Yes | No | Simple data exchange |

- **Parquet is the default answer** for analytical queries on S3 `#exam-tip`
- **Avro** when schema evolution is the priority
- **Compression:** Snappy (speed) vs GZIP (size) -- Snappy is default for Parquet

---

## S3 Quick Facts `#exam-tip`

- **Object size:** 0 bytes to 5 TB; multipart upload required >5 GB
- **S3 Select / Glacier Select** -- query data in place without full retrieval
- **Encryption defaults:** SSE-S3 is default; SSE-KMS for key control; SSE-C for customer keys
- **Versioning** -- once enabled, can only be suspended (not disabled)
- **Replication** -- requires versioning enabled on both buckets
- **S3 Lifecycle** -- transition rules (days) + expiration rules (delete)
- **S3 Event Notifications** -- can trigger Lambda, SQS, SNS, or EventBridge
- **S3 Inventory** -- async listing of objects (replaces LIST API for large buckets)

---

## Key Limits to Know `#exam-tip`

| Service | Limit | Value |
|---------|-------|-------|
| **Lambda** | Timeout | 15 minutes max |
| **Lambda** | Memory | 128 MB - 10 GB |
| **Lambda** | Package size | 50 MB zipped / 250 MB unzipped |
| **Kinesis Data Streams** | Record size | 1 MB max |
| **Kinesis Data Streams** | Shard write | 1 MB/s or 1,000 records/s |
| **Kinesis Data Streams** | Shard read | 2 MB/s (shared) or 2 MB/s per consumer (enhanced) |
| **Kinesis Firehose** | Buffer | 1-15 min or 1-128 MB |
| **SQS Standard** | Throughput | Unlimited |
| **SQS FIFO** | Throughput | 3,000 msg/s with batching |
| **DynamoDB** | Item size | 400 KB max |
| **Redshift** | Node types | RA3 (managed storage), DC2 (SSD) |
| **Glue** | DPU default | 10 DPUs (standard) |
| **Step Functions** | Execution time | 1 year max (Standard), 5 min (Express) |

---

## Streaming Decision Quick Reference `#exam-tip`

- **Real-time + custom processing** → Kinesis Data Streams
- **Real-time + delivery to S3/Redshift** → Kinesis Data Firehose
- **Real-time + SQL on streams** → Managed Apache Flink
- **Kafka compatibility needed** → Amazon MSK
- **Event routing + filtering** → Amazon EventBridge
- **Decouple microservices** → SQS
- **Fan-out notifications** → SNS

---

## ETL/Orchestration Decision Quick Reference `#exam-tip`

- **Serverless ETL + Data Catalog** → AWS Glue
- **Spark/Hadoop clusters** → Amazon EMR
- **Simple workflow orchestration** → Step Functions
- **Complex DAG-based orchestration** → Amazon MWAA (Airflow)
- **SaaS data integration** → Amazon AppFlow
- **Batch processing at scale** → AWS Batch
- **Event-driven transforms** → Lambda

---

## Database Selection Quick Reference `#exam-tip`

- **Data warehouse + SQL analytics** → Amazon Redshift
- **Key-value, millisecond latency** → DynamoDB
- **Relational, managed** → RDS
- **Relational, high-performance** → Aurora
- **Full-text search + logs** → OpenSearch
- **Graph relationships** → Neptune
- **Document store (MongoDB)** → DocumentDB
- **Wide-column (Cassandra)** → Keyspaces
- **In-memory caching + durability** → MemoryDB for Redis

---

## Migration Quick Facts `#exam-tip`

| Scenario | Service |
|----------|---------|
| Database to database (schema conversion) | **DMS** + **SCT** |
| On-prem files to S3/EFS | **DataSync** |
| Petabytes offline transfer | **Snow Family** (Snowball Edge, Snowcone) |
| SFTP/FTPS to S3 | **Transfer Family** |
| Discover on-prem servers | **Application Discovery Service** |
| Lift-and-shift servers | **Application Migration Service** |

---

## Security Quick Facts `#exam-tip`

- **IAM Policy evaluation:** Explicit DENY > Explicit ALLOW > Implicit DENY
- **KMS key types:** AWS managed, customer managed, AWS owned
- **KMS rotation:** Automatic yearly rotation (customer managed keys only)
- **Secrets Manager** -- auto-rotates credentials (RDS, Redshift, DocumentDB)
- **Lake Formation** -- column-level, row-level, cell-level security + LF-Tags
- **Macie** -- ML-based PII/sensitive data discovery in S3
- **S3 bucket policies** -- resource-based; IAM policies are identity-based
- **VPC endpoints** -- Gateway (S3, DynamoDB) vs Interface (everything else)

---

## Glue Quick Facts `#exam-tip`

- **Glue Crawlers** populate the **Data Catalog** automatically
- **DynamicFrame** -- extends Spark DataFrame with schema resolution (`ResolveChoice`, `ApplyMapping`)
- **Glue Job Bookmarks** -- track previously processed data (no re-processing)
- **Glue Schema Registry** -- schema versioning for Avro, JSON Schema, Protobuf
- **Glue Elastic Views** -- materialized views across data stores
- **Glue DataBrew** -- visual data preparation (no-code)
- **FindMatches ML transform** -- fuzzy deduplication

---

## Redshift Quick Facts `#exam-tip`

- **COPY** is the fastest way to load data (from S3, DynamoDB, EMR)
- **UNLOAD** exports query results to S3
- **Distribution styles:** EVEN, KEY, ALL, AUTO
- **Sort keys:** Compound (prefix) vs Interleaved (equal weight)
- **Redshift Spectrum** -- query S3 data without loading into Redshift
- **Concurrency Scaling** -- auto-adds clusters for burst read queries
- **WLM (Workload Management)** -- prioritize queries by queue
- **Redshift Serverless** -- no cluster management, pay per query

---

## Athena Quick Facts `#exam-tip`

- **Partitioning** -- reduces data scanned = lower cost (`WHERE year=2024 AND month=01`)
- **Bucketing** -- hash-based data organization within partitions
- **CTAS** (CREATE TABLE AS SELECT) -- saves query results as new table
- **Workgroups** -- separate query execution, enforce cost controls
- **Federated queries** -- query RDS, DynamoDB, Redshift via Lambda connectors
- **Pricing** -- $5 per TB scanned; use columnar formats + partitions to reduce cost

---

## Common Exam Traps `#gotcha`

- **Kinesis vs SQS** -- Kinesis retains data (1-365 days), SQS deletes after consumption
- **Glue vs EMR** -- Glue is serverless and simpler; EMR for complex Spark/Hadoop with full cluster control
- **Step Functions vs MWAA** -- Step Functions for AWS-native orchestration; MWAA for existing Airflow DAGs
- **DynamoDB Streams vs Kinesis Data Streams for DynamoDB** -- DynamoDB Streams has 24-hour retention; Kinesis adapter allows longer retention and KCL consumption
- **Redshift COPY vs INSERT** -- COPY is always preferred for bulk loads; INSERT is row-by-row (slow)
- **S3 Standard-IA** -- 30-day minimum storage charge; 128 KB minimum object charge
- **Lambda@Edge vs CloudFront Functions** -- Lambda@Edge for complex logic; CloudFront Functions for simple header manipulation
- **RDS Read Replicas** -- async replication (not strongly consistent); promote to standalone for DR

---

## Number Mnemonics `#exam-tip`

- **5** -- max S3 object size in TB
- **15** -- Lambda max timeout in minutes
- **400** -- DynamoDB max item size in KB
- **1** -- Kinesis max record size in MB
- **10** -- default Glue DPUs
- **3000** -- SQS FIFO throughput with batching (msg/s)
- **128** -- Kinesis Firehose max buffer size in MB
- **365** -- Kinesis Data Streams max retention in days

---

## Exam Tips `#exam-tip`

- Read the question for **keywords**: "real-time" → Kinesis, "serverless ETL" → Glue, "SQL on S3" → Athena
- **Least privilege** is always the correct IAM approach
- **Cost optimization** questions: look for right-sizing, reserved capacity, S3 lifecycle, Athena partitioning
- **"Minimal operational overhead"** usually means serverless (Glue, Lambda, Athena, Firehose)
- **"Existing Spark jobs"** → EMR or Glue (both run Spark)
- **"Schema evolution"** → Avro format or Glue Schema Registry
- **"Cross-account access"** → IAM roles (assume role), resource-based policies, or Lake Formation

## Gotchas `#gotcha`

- Firehose is **near real-time** (1-15 min buffer) -- NOT real-time
- Glue crawlers can **overwrite** manual schema changes if not configured properly
- DynamoDB **eventually consistent** reads are default -- specify `ConsistentRead=true` for strong consistency
- Redshift **VACUUM** and **ANALYZE** must be run after bulk loads for performance
- CloudFormation **stack deletion** may fail if resources have dependencies or deletion protection

## Related Topics
- [Study Guide](./study-guide.md)
- [Cheat Sheet](./cheat-sheet.md)
- [AWS Glue](../ingestion-transformation/aws-glue.md)
- [Amazon Kinesis Data Streams](../ingestion-transformation/amazon-kinesis-data-streams.md)
- [Amazon S3](../data-store/amazon-s3.md)
- [Amazon Redshift](../data-store/amazon-redshift.md)
- [Amazon Athena](../data-store/amazon-athena.md)
- [AWS IAM](../security/aws-iam.md)
- [AWS Lambda](../ingestion-transformation/aws-lambda.md)
