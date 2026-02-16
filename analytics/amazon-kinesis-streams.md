# Amazon Kinesis Data Streams

**Tags:** `#core` `#exam-tip`

Real-time streaming data service for capturing, processing, and analyzing **high-throughput data** (clickstreams, logs, IoT). Shard-based architecture with configurable capacity. Supports **millisecond latency** and data retention up to **365 days**.

## Architecture `#core`

```mermaid
graph LR
    Producers[Producers<br/>SDK / KPL / Agent] --> Shards[Kinesis Shards]
    Shards --> Consumers[Consumers<br/>KCL / Lambda / Flink]
    Shards --> EFO[Enhanced Fan-Out<br/>Dedicated throughput]
```

### Shards
- **1 shard** = 1 MB/s write + 2 MB/s read
- Data partitioned by **partition key** → same key → same shard
- Records ordered **within a shard** (not across shards)
- Max record size: **1 MB**

### Capacity Modes

| Mode | Best For | Scaling |
|------|----------|---------|
| **Provisioned** | Predictable workloads | Manual shard management |
| **On-Demand** | Unpredictable traffic | Auto-scales capacity `#exam-tip` |

## Producers

| Producer | Best For | Key Feature |
|----------|----------|-------------|
| **AWS SDK** | Custom apps | `PutRecord` / `PutRecords` (batch up to 500) |
| **KPL** | High-throughput Java apps | Auto-batching, buffering, retries |
| **Kinesis Agent** | Log file collection (Linux) | File monitoring, auto-rotation |

### KPL Details
- **RecordMaxBufferedTime** — controls buffer duration before send
  - Low value = lower latency
  - High value = higher throughput, fewer API calls
- Asynchronous by default
- Aggregates multiple records into single API call

## Consumers

### Standard Consumers
- **2 MB/s per shard shared** across all consumers
- `GetRecords` API: max 10 MB per call, **5 calls/sec/shard** limit
- Exceeding limit → `ProvisionedThroughputExceededException` → use **backoff strategy**

### Enhanced Fan-Out `#exam-tip`
- **Dedicated 2 MB/s per shard per consumer**
- Each registered consumer gets independent throughput
- Uses **SubscribeToShard** (push model, HTTP/2)
- Critical for **multiple consumers** on same stream

### Kinesis Client Library (KCL)
- Distributed processing across multiple workers
- **1 shard = 1 worker** (max)
- **Checkpointing** via DynamoDB — tracks processing progress
- Auto-rebalances on worker failure
- Frequent checkpointing → higher DynamoDB WCU costs `#gotcha`

### Lambda Integration
- Serverless consumer — auto-polls stream
- Scales with shard count
- **Parallelization Factor** — multiple concurrent invocations per shard
- **Event Source Mapping** — auto-trigger on new records
- **Dead-Letter Queue (DLQ)** — capture failed events

## Scaling

| Operation | Purpose |
|-----------|---------|
| **Shard Splitting** | Increase capacity (1 shard → 2) |
| **Shard Merging** | Reduce costs (2 shards → 1) |
| **Enhanced Fan-Out** | Dedicated throughput per consumer |
| **Resharding** | Add shards to handle `ProvisionedThroughputExceededException` |

- Scaling can take **hours** — plan proactively
- Process **parent shard data** before child shards to maintain ordering `#exam-tip`
- On-Demand mode handles scaling automatically

## Data Reliability

### Deduplication Strategies
- **Producer side**: Network retries can cause duplicate sends
  - Solution: **unique record IDs** + idempotent writes
- **Consumer side**: Retry after failure can reprocess records
  - Solution: **unique keys** in target data store

## Exam Tips `#exam-tip`

- **1 shard** = 1 MB/s in, 2 MB/s out (memorize this)
- **Enhanced Fan-Out** = dedicated throughput per consumer (use when multiple consumers)
- **On-Demand** = auto-scaling, no shard management
- **KCL** uses DynamoDB for checkpointing — watch for WCU throttling
- **Partition key design** is critical — poor keys = hot shards
- **Parallelization Factor** in Lambda increases concurrency per shard
- **ProvisionedThroughputExceededException** → resharding or backoff
- Data retention: default 24 hours, max **365 days**
- **IteratorAge** metric = how far behind consumers are

## Gotchas `#gotcha`

- Standard consumers **share** 2 MB/s per shard — use Enhanced Fan-Out for multiple consumers
- KCL: **1 worker per shard max** — more workers than shards = idle workers
- KCL checkpointing in DynamoDB can cause **WCU throttling** if too frequent
- Shard splitting/merging is **slow** (hours) and not automatic in Provisioned mode
- **Hot shards** from poor partition key design cause throttling
- Records are ordered **per shard only** — no global ordering
- Data replay possible within retention period, but no built-in deduplication

## Related Topics
- [Amazon Kinesis Firehose](./amazon-kinesis-firehose.md) - Streaming data delivery
- [Amazon MSK](./amazon-msk.md) - Managed Kafka alternative
- [AWS Lambda](../compute/aws-lambda.md) - Serverless compute
