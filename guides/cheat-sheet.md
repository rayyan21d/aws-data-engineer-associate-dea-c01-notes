# Quick Reference Cheat Sheet

**Tags:** `#important` `#exam-tip`

## AWS Service Selection

| Scenario | Service |
|----------|---------|
| Serverless ETL on Apache Spark | AWS Glue |
| Large-scale Spark/Hadoop with custom config | Amazon EMR |
| Real-time stream processing with SQL/Java | Amazon Managed Service for Apache Flink |
| Near real-time delivery to S3/Redshift/OpenSearch | Kinesis Data Firehose |
| Custom real-time stream processing (KCL) | Kinesis Data Streams |
| Managed Apache Kafka | Amazon MSK |
| Serverless event-driven processing | AWS Lambda |
| Batch processing at scale | AWS Batch |
| Serverless workflow orchestration | AWS Step Functions |
| Managed Apache Airflow (complex DAGs) | Amazon MWAA |
| SaaS data integration (Salesforce, etc.) | Amazon AppFlow |
| Event routing between AWS services | Amazon EventBridge |
| Data lake object storage | Amazon S3 |
| Data warehouse (columnar, petabyte-scale) | Amazon Redshift |
| NoSQL key-value (ms latency) | Amazon DynamoDB |
| Managed relational database | Amazon RDS / Aurora |
| Serverless SQL on S3 | Amazon Athena |
| Data lake governance (column/row security) | AWS Lake Formation |
| Search and log analytics | Amazon OpenSearch |
| MongoDB-compatible document DB | Amazon DocumentDB |
| Cassandra-compatible wide-column DB | Amazon Keyspaces |
| Graph database (relationships) | Amazon Neptune |
| Redis-compatible in-memory DB | Amazon MemoryDB for Redis |
| BI dashboards and visualization | Amazon QuickSight |
| Database migration with CDC | AWS DMS |
| File/object transfer | AWS DataSync |
| Offline large data transfer | AWS Snow Family |
| SFTP/FTPS file transfer | AWS Transfer Family |
| Detect PII in S3 | Amazon Macie |
| Store and rotate secrets | AWS Secrets Manager |
| Encryption key management | AWS KMS |

## Data Pipeline Architecture Flow

```mermaid
graph LR
 subgraph sources [Data Sources]
  S1[Databases]
  S2[SaaS Apps]
  S3[Streams/Logs]
  S4[Files/Objects]
 end

 subgraph ingestion [Ingestion Layer]
  I1[DMS]
  I2[AppFlow]
  I3["Kinesis / MSK"]
  I4["DataSync / S3"]
 end

 subgraph processing [Processing Layer]
  P1[AWS Glue]
  P2[Amazon EMR]
  P3[Apache Flink]
  P4[Lambda]
 end

 subgraph storage [Storage Layer]
  ST1["S3 Data Lake"]
  ST2[Redshift]
  ST3[DynamoDB]
 end

 subgraph analytics [Analytics Layer]
  A1[Athena]
  A2[QuickSight]
  A3[OpenSearch]
 end

 S1 --> I1
 S2 --> I2
 S3 --> I3
 S4 --> I4

 I1 --> P1
 I2 --> P1
 I3 --> P3
 I4 --> P1

 P1 --> ST1
 P2 --> ST1
 P3 --> ST1
 P4 --> ST3

 ST1 --> A1
 ST2 --> A2
 ST1 --> A3
 ST1 --> ST2
```

## ETL Service Selection Decision Tree `#exam-tip`

```mermaid
graph TB
 A[Need to Process Data] --> B{Batch or Streaming?}

 B -->|Batch| C{Serverless?}
 B -->|Streaming| D{Processing Complexity?}

 C -->|Yes| E{Data Size?}
 C -->|No| F[Amazon EMR - Full Spark/Hadoop control]

 E -->|Small files| G["Lambda + Python Shell"]
 E -->|Medium/Large| H{Need custom Spark?}

 H -->|Simple ETL| I["AWS Glue - Serverless Spark ETL"]
 H -->|Complex Spark| F

 D -->|Simple delivery to S3| J["Kinesis Data Firehose - Near real-time, no code"]
 D -->|SQL on streams| K["Managed Apache Flink - Real-time SQL/Java"]
 D -->|Custom consumers| L["Kinesis Data Streams - Custom KCL apps"]
 D -->|Need Kafka API| M["Amazon MSK - Managed Kafka"]

 A --> N{Orchestration Needed?}
 N -->|Simple sequential| O["AWS Step Functions - Serverless state machine"]
 N -->|Complex DAGs| P["Amazon MWAA - Managed Airflow"]
 N -->|Glue-only pipeline| Q["Glue Workflows - Integrated with Glue"]
```

## Database Selection Decision Tree `#exam-tip`

```mermaid
graph TB
 A[Choose a Database] --> B{Data Model?}

 B -->|Relational SQL| C{Scale Requirements?}
 B -->|Key-Value| D["Amazon DynamoDB - Single-digit ms latency"]
 B -->|Document JSON| E["Amazon DocumentDB - MongoDB compatible"]
 B -->|Graph| F["Amazon Neptune - Relationship queries"]
 B -->|Wide-Column| G["Amazon Keyspaces - Cassandra compatible"]
 B -->|Search/Analytics| H["Amazon OpenSearch - Full-text search, logs"]
 B -->|In-Memory Cache| I["MemoryDB for Redis - Microsecond latency"]

 C -->|Standard workloads| J["Amazon RDS - MySQL, PostgreSQL, etc."]
 C -->|High performance, auto-scaling| K["Amazon Aurora - 5x MySQL, 3x PostgreSQL"]
 C -->|Data Warehouse petabyte-scale| L["Amazon Redshift - Columnar, MPP"]
```

## S3 Storage Class Decision Tree `#exam-tip`

```mermaid
graph TB
 A[S3 Storage Class?] --> B{Access Pattern?}

 B -->|Frequent access| C["S3 Standard - 99.99% availability"]
 B -->|Infrequent access| D{Multi-AZ needed?}
 B -->|Unknown/changing| E["S3 Intelligent-Tiering - Auto-tiering"]
 B -->|Archive| F{Retrieval Speed?}

 D -->|Yes| G["S3 Standard-IA - 99.9% avail, multi-AZ"]
 D -->|No, save cost| H["S3 One Zone-IA - Single AZ, 20% cheaper"]

 F -->|Milliseconds| I["Glacier Instant Retrieval"]
 F -->|Minutes to hours| J["Glacier Flexible Retrieval"]
 F -->|Hours to days, cheapest| K["Glacier Deep Archive - Lowest cost"]
```

## Streaming Architecture Decision Tree `#exam-tip`

```mermaid
graph TB
 A[Need Streaming?] --> B{Requirements?}

 B -->|Simple delivery to S3/Redshift| C["Kinesis Data Firehose"]
 B -->|Custom real-time processing| D{Kafka ecosystem?}
 B -->|SQL on streaming data| E["Managed Apache Flink"]
 B -->|Event routing| F["Amazon EventBridge"]

 D -->|Yes, need Kafka API| G["Amazon MSK - Managed Kafka"]
 D -->|No, AWS-native| H["Kinesis Data Streams"]

 C --> C1["Min 60s buffer"]
 C --> C2["Built-in transforms"]
 C --> C3["Auto-scaling"]

 H --> H1["Manual shard mgmt"]
 H --> H2["KCL consumers"]
 H --> H3["7-day retention max"]

 G --> G1["Kafka topics/partitions"]
 G --> G2["Schema Registry"]
 G --> G3["Unlimited retention"]
```

## Migration Strategy Decision Tree `#exam-tip`

```mermaid
graph TB
 A[Need to Migrate?] --> B{What are you migrating?}

 B -->|Database| C["AWS DMS"]
 B -->|Files/Objects| D{Online or Offline?}
 B -->|Application| E{Discovery or Migration?}

 C --> C1{Ongoing replication?}
 C1 -->|Yes| C2["DMS with CDC - Change Data Capture"]
 C1 -->|One-time| C3["DMS Full Load"]

 D -->|Online| F{Protocol?}
 D -->|Offline, huge data| G["AWS Snow Family"]

 F -->|NFS/SMB/S3| H["AWS DataSync - Automated transfer"]
 F -->|SFTP/FTPS| I["AWS Transfer Family"]

 G --> G1["Snowcone: 8-14 TB"]
 G --> G2["Snowball Edge: 80 TB"]
 G --> G3["Snowmobile: 100 PB"]

 E -->|Discover servers| J["Application Discovery Service"]
 E -->|Migrate servers| K["Application Migration Service"]
```

## Security and Encryption Decision Tree `#exam-tip`

```mermaid
graph TB
 A[Security Decision?] --> B{What to secure?}

 B -->|Data at rest in S3| C{Key management?}
 B -->|Data in transit| D["TLS/SSL - HTTPS endpoints"]
 B -->|Database credentials| E["AWS Secrets Manager - Auto-rotation"]
 B -->|Data lake access| F["Lake Formation - Column/Row/LF-Tags"]
 B -->|API protection| G["WAF + Shield + API Gateway"]
 B -->|Detect sensitive data| H["Amazon Macie - PII scanning"]

 C -->|AWS fully manages| I["SSE-S3 - Default, AES-256"]
 C -->|Need audit trail, key control| J["SSE-KMS - CloudTrail logging"]
 C -->|Customer manages keys| K["SSE-C - Customer-provided keys"]
 C -->|Encrypt before upload| L["Client-Side Encryption"]
```

## Data Format Comparison `#exam-tip`

| Format | Type | Compression | Schema | Splittable | Best For |
|--------|------|-------------|--------|------------|----------|
| **Parquet** | Columnar | Snappy, GZIP, LZO | Embedded | Yes | Analytics, Athena, Redshift Spectrum |
| **ORC** | Columnar | Zlib, Snappy | Embedded | Yes | Hive workloads, EMR |
| **Avro** | Row-based | Deflate, Snappy | Embedded, evolves | Yes | Schema evolution, streaming |
| **JSON** | Row-based | GZIP | None | Line-delimited | APIs, semi-structured |
| **CSV** | Row-based | GZIP | None | Yes | Simple data exchange |

**Decision:** `#exam-tip`
- **Analytics/BI queries** -> Parquet (default choice)
- **Hive ecosystem** -> ORC
- **Schema changes expected** -> Avro
- **Small files, simple exchange** -> CSV
- **API data, semi-structured** -> JSON

## Streaming Comparison Table `#exam-tip`

| Feature | Kinesis Data Streams | Kinesis Data Firehose | Amazon MSK | Apache Flink |
|---------|---------------------|----------------------|------------|-------------|
| **Latency** | Real-time (~200ms) | Near real-time (60s+) | Real-time | Real-time |
| **Management** | Shard management | Fully managed | Broker management | Fully managed |
| **Scaling** | Manual (shard split/merge) | Automatic | Manual (brokers) | Automatic |
| **Retention** | 1-365 days | No retention (delivery) | Unlimited | N/A (processing) |
| **Consumers** | Custom (KCL, Lambda) | S3, Redshift, OpenSearch, Splunk | Kafka consumers | Integrated sink |
| **Use case** | Custom processing | Simple delivery | Kafka ecosystem | SQL on streams |
| **Pricing** | Per shard-hour | Per GB ingested | Per broker-hour | Per KPU-hour |

## Orchestration Comparison `#exam-tip`

| Feature | Step Functions | MWAA (Airflow) | Glue Workflows |
|---------|---------------|----------------|----------------|
| **Type** | State machine | DAG-based | ETL workflow |
| **Serverless** | Yes | No (managed) | Yes |
| **Complexity** | Simple to medium | Complex DAGs | Glue-only |
| **Integration** | 200+ AWS services | Any Python operator | Glue jobs/crawlers |
| **Best for** | AWS-native workflows | Complex dependencies | Pure Glue pipelines |
| **Cost** | Per state transition | Per environment-hour | Per job run |

## Encryption Comparison `#exam-tip`

| Method | Key Management | Audit Trail | Cost | Use When |
|--------|---------------|-------------|------|----------|
| **SSE-S3** | AWS fully managed | No | Free | Default, no requirements |
| **SSE-KMS** | AWS or customer managed | CloudTrail | $1/key/month | Compliance, audit needs |
| **SSE-C** | Customer provides each time | Customer's responsibility | Free | Full key control |
| **Client-Side** | Customer encrypts before upload | Customer's responsibility | Free | End-to-end encryption |

## Redshift Quick Reference `#exam-tip`

### Distribution Styles

| Style | When to Use |
|-------|-------------|
| **KEY** | Large fact tables joined frequently (co-locate join keys) |
| **EVEN** | No clear join key, evenly distribute |
| **ALL** | Small dimension tables (< 3M rows) broadcast to all nodes |
| **AUTO** | Let Redshift decide (default) |

### Key Commands

| Command | Purpose |
|---------|---------|
| `COPY` | Load data from S3 to Redshift (most efficient) |
| `UNLOAD` | Export Redshift data to S3 |
| `MERGE` | Upsert: INSERT or UPDATE |
| `VACUUM` | Reclaim space, resort rows |
| `ANALYZE` | Update table statistics |

### Troubleshooting

| Issue | Check |
|-------|-------|
| Query failing | `STL_ALERT_EVENT_LOG` |
| Slow queries | `STL_QUERY`, distribution key skew |
| Space issues | `SVV_TABLE_INFO`, run VACUUM |
| Connection issues | Security groups, VPC, Redshift port 5439 |

## DynamoDB Quick Reference `#exam-tip`

| Concept | Details |
|---------|---------|
| **Partition Key** | Must be unique, determines data distribution |
| **Sort Key** | Optional, enables range queries |
| **GSI** | Alternative primary key, can add anytime, separate RCU/WCU |
| **LSI** | Alternative sort key, must create at table creation, max 5 |
| **DAX** | In-memory cache, microsecond reads, solves hot key problem |
| **Streams** | Capture changes, 24h retention, trigger Lambda |
| **TTL** | Auto-delete expired items, reduce storage cost |
| **Max item size** | 400 KB |
| **IAM DB Auth** | Supported for RDS MySQL/PostgreSQL, NOT DynamoDB |

## Glue Quick Reference `#exam-tip`

| Concept | Details |
|---------|---------|
| **DPU** | 4 vCPUs + 16 GB memory per unit |
| **Job Bookmarks** | Track processed data, needs `job.commit()` |
| **DynamicFrames** | Handle semi-structured data, schema flexibility |
| **Crawlers** | Auto-discover schema, update Data Catalog |
| **Schema Registry** | Schema versioning for streaming (Kinesis/Kafka) |
| **Data Quality** | Validation rules integrated into ETL |
| **Glue for Ray** | Scale Python/AI workloads |
| **FindMatches** | ML-based deduplication |
| **Python Shell** | Small file processing with pandas |
| **DataBrew** | No-code visual data prep |
| **Catalog Policies** | Control metadata access (separate from S3 data access) |

## Common Exam Scenarios `#exam-tip`

| Scenario | Solution |
|----------|----------|
| Transfer RDS data to S3 | AWS DMS |
| Detect database report discrepancies | Glue DataBrew |
| Redshift queries slow, data skew | Redistribute data with KEY distribution |
| Lambda needs RDS access | Same VPC + security group rule |
| Process files in real-time | Apache Flink with sliding window |
| EMR accessing S3 in different region | Move to same region (avoid latency) |
| Athena queries slow, many partitions | Partition projection + Data Catalog indexes |
| Use Spark in Athena | Configure Athena workgroups for Spark |
| Transform JSON to Parquet on ingest | Kinesis Data Firehose |
| Many small files from Firehose | Scaling issue; large files = source lag |
| S3 to Redshift real-time | Redshift streaming ingestion from Kinesis |
| Combine INSERT/UPDATE in Redshift | MERGE statement |
| Remove duplicates from S3 | Glue FindMatches |
| Load S3 files to Redshift | Staging tables + single COPY per table |
| Query partial S3 object | S3 Select / Byte Range Fetch |
| Limit Athena scan costs | Workgroup query limits |
| Archive sensitive data with compliance | S3 Glacier Vault + Vault Lock |
| 300 GB in Glacier, query once per year | Restore to S3 Standard + S3 Select |
| Encrypt each S3 file with different key | SSE-C (Customer-provided keys) |
| SQS FIFO throughput limit | 3000 messages/second max |
| Job bookmarks not working | Missing `job.commit()` or max concurrent != 1 |
| Athena execution plan analysis | EXPLAIN ANALYZE |
| Monitor Redshift authentication | Audit logging for Redshift |
| EC2 data to Redshift real-time | Kinesis Data Firehose (not Data Streams) |
| SAM deploys more than Lambda | Also S3 buckets and other resources |
| Lambda cold start issues | Provisioned concurrency |
| S3 event to trigger Glue crawler | S3 notification -> Lambda -> start crawler |
| Crawler IAM requirements | AWSGlueServiceRole attached |
| DMS instance placement | Same AZ and VPC as target |
| QuickSight private data access | No VPC Connect support |
| Athena bucketing (CTAS) | High cardinality columns for even distribution |
| Parquet vs ORC | Parquet supports wider range of complex types |
| S3 consistency model | Strong consistency for GET, PUT, LIST |
| DMS empty tables | DMS doesn't migrate empty tables |

## Security Quick Reference `#important`

### Encryption Decision Matrix

| Service | At Rest | In Transit | Key Service |
|---------|---------|------------|-------------|
| **S3** | SSE-S3, SSE-KMS, SSE-C | HTTPS (TLS) | KMS |
| **Redshift** | KMS encryption | SSL connections | KMS |
| **DynamoDB** | KMS (default) | TLS | KMS |
| **RDS** | KMS encryption | SSL/TLS | KMS |
| **Kinesis** | KMS encryption | TLS | KMS |
| **Glue** | KMS for Data Catalog | VPC, TLS | KMS |
| **EMR** | LUKS, S3 SSE | TLS in transit | KMS |

### IAM Quick Reference

| Scenario | Solution |
|----------|----------|
| Cross-account S3 access | Resource-based policy or IAM role |
| Glue Data Catalog access | Resource policies on catalog |
| Fine-grained data lake access | Lake Formation + LF-Tags |
| Temporary credentials | STS AssumeRole |
| Service-to-service access | IAM service roles |
| Database authentication | IAM DB Auth (RDS MySQL/PostgreSQL) |

## Related Topics
- [Study Guide](./study-guide.md) - Exam strategy and 8-week plan
- [Template](./TEMPLATE.md) - Template for creating new notes
