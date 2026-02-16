# Amazon Kinesis Data Firehose

**Tags:** `#core` `#exam-tip`

Fully managed service for **loading streaming data** into data stores. **Near real-time** delivery (60s–15 min latency). Auto-scales, no shard management. Simplest way to get streaming data into S3, Redshift, OpenSearch, or HTTP endpoints.

## Architecture `#core`

```mermaid
graph LR
    Sources[Sources<br/>SDK / KDS / MSK] --> Firehose[Kinesis Firehose]
    Firehose --> Transform[Lambda Transform<br/>Optional]
    Transform --> Buffer[Buffer<br/>Size + Time]
    Buffer --> Dest[Destinations<br/>S3 / Redshift / OpenSearch / HTTP]
    Buffer --> Backup[S3 Backup<br/>Original data]
```

## Key Features

| Feature | Details |
|---------|---------|
| **Fully managed** | No infrastructure, auto-scales with data volume |
| **Buffering** | Configure by **size (MB)** and **interval (seconds)** |
| **Transformation** | Lambda functions for in-flight data transformation |
| **Compression** | GZIP, Snappy, Zip — reduces storage cost |
| **Encryption** | SSE for data at rest |
| **Format conversion** | JSON → Parquet/ORC (using Glue Data Catalog schema) `#exam-tip` |
| **Backup** | Store original (pre-transform) data in S3 |

## Destinations

| Destination | Notes |
|-------------|-------|
| **Amazon S3** | Most common; supports format conversion |
| **Amazon Redshift** | Via S3 intermediate (COPY command) |
| **Amazon OpenSearch** | Near real-time search/analytics |
| **HTTP Endpoints** | Custom APIs, Datadog, Splunk, etc. |
| **3rd-party partners** | MongoDB, Dynatrace, etc. |

> **Lambda is NOT a destination** — it's used for transformation only `#exam-tip`

## Buffering Configuration `#exam-tip`

- **Buffer size**: 1–128 MB (S3), varies by destination
- **Buffer interval**: 60–900 seconds
- Whichever threshold is reached first triggers delivery
- **Larger buffers** = fewer, larger files → better for Spark processing
- **Smaller buffers** = lower latency delivery

## Streams vs Firehose Comparison `#exam-tip`

| Feature | Kinesis Data Streams | Kinesis Data Firehose |
|---------|---------------------|----------------------|
| **Latency** | Milliseconds (real-time) | 60s–15 min (near real-time) |
| **Management** | Shard-based, manual scaling | Fully managed, auto-scales |
| **Consumers** | Multiple (KCL, Lambda, Flink) | **Single destination** |
| **Data retention** | 24h–365 days | No retention (buffer only) |
| **Data replay** | Yes (within retention) | No |
| **Processing** | Custom code, Lambda, Flink | Lambda transform only |
| **Scaling** | Manual (Provisioned) or auto (On-Demand) | Always automatic |
| **Cost model** | Per shard-hour + data | Per GB ingested |
| **Best for** | Real-time analytics, multiple consumers | ETL to storage, log delivery |

## Use Cases

- **Log delivery** to S3/OpenSearch for analysis
- **Streaming ETL** — transform + convert format + deliver to S3
- **Data warehousing** — continuous load to Redshift
- **Clickstream** delivery to analytics platforms
- **IoT data** collection and storage

## Exam Tips `#exam-tip`

- Firehose = **simplest** way to load streaming data into S3/Redshift/OpenSearch
- **Near real-time** (min 60s latency) — NOT real-time like Kinesis Data Streams
- **Single destination** per delivery stream (vs multiple consumers in KDS)
- **Lambda for transformation** — NOT a destination
- **Format conversion** (JSON → Parquet/ORC) is a key differentiator
- Can receive from **Kinesis Data Streams** as source (KDS → Firehose → S3)
- **No data replay** — data is delivered and not retained
- **Auto-scales** — no capacity planning needed

## Gotchas `#gotcha`

- **Not real-time** — minimum 60 seconds latency (buffer interval)
- **Lambda is NOT a destination** — only used for in-flight transformation
- **Single destination** per delivery stream — need multiple destinations? Use KDS
- **No data retention/replay** — once delivered, it's gone from Firehose
- Buffer settings directly affect file size in S3 — too small = many small files problem
- Redshift delivery goes through **S3 first** (COPY command), not direct

## Related Topics
- [Amazon Kinesis Streams](./amazon-kinesis-streams.md) - Real-time streaming
- [Amazon S3](../storage/amazon-s3.md) - Object storage
- [Amazon Redshift](../databases/amazon-redshift.md) - Data warehouse
