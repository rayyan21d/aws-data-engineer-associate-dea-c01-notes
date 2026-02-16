# Amazon DynamoDB

**Tags:** `#core` `#exam-tip`

Fully managed, **serverless NoSQL** database providing **single-digit millisecond** latency at any scale. Supports **key-value** and **document** data models. Integrates with Lambda, S3, CloudWatch, IAM, and Auto Scaling.

## Key Features

- **Serverless** — no servers to manage
- **On-Demand** or **Provisioned** capacity modes
- **Global Tables** for multi-region, multi-active replication
- **DynamoDB Streams** for change data capture
- **DAX** (DynamoDB Accelerator) for microsecond reads
- **PartiQL** support (SQL-compatible queries)
- **TTL** for automatic item expiration

## Capacity Modes `#important`

| Mode | Best For | Pricing |
|------|----------|---------|
| **On-Demand** | Unpredictable / variable traffic | Pay per request |
| **Provisioned** | Predictable / steady traffic | Pay per RCU/WCU |

### Capacity Unit Calculations `#exam-tip`

| Unit | Capacity |
|------|----------|
| **1 RCU** | 1 strongly consistent read/sec (up to 4 KB) **OR** 2 eventually consistent reads/sec |
| **1 WCU** | 1 write/sec (up to 1 KB) |

**Example calculations:**
- 9 strongly consistent reads/sec × 4 KB = **9 RCUs**
- 16 eventually consistent reads/sec × 12 KB = 16 × (12/4) / 2 = **24 RCUs**
- 10 writes/sec × 2 KB = **20 WCUs**
- 6 writes/sec × 4.5 KB (rounds to 5 KB) = **30 WCUs**

## Primary Keys & Indexes

### Primary Key Types
- **Simple:** Partition key only
- **Composite:** Partition key + Sort key

### Secondary Indexes

| Feature | GSI (Global) | LSI (Local) |
|---------|-------------|-------------|
| **Partition key** | Different from base table | Same as base table |
| **Sort key** | Different from base table | Different from base table |
| **Created** | Anytime | **Table creation only** |
| **Capacity** | Independent RCU/WCU | Shares base table capacity |
| **Max per table** | 20 | 5 |

## Data Distribution & Hot Partitions `#gotcha`

- Data distributed by **partition key** across partitions
- **Hot partitions** occur when traffic concentrates on few partition keys
- Use **high-cardinality keys** to distribute load evenly
- Causes: poor key design → throttling → `ProvisionedThroughputExceededException`

## Auto Scaling

- Adjusts RCU/WCU based on utilization metrics
- **Not instant** — lag between demand spike and scale-up
- For **predictable spikes** (sales events): use **Application Auto Scaling with scheduled actions**

## DAX (DynamoDB Accelerator) `#important`

- **In-memory cache** — microsecond read latency
- **Item Cache:** caches by primary key (GetItem)
- **Query Cache:** caches Query/Scan result sets
- Cluster of nodes (primary + read replicas)
- Throttling in DAX → **add more nodes** or add retry logic

```mermaid
flowchart LR
    App[Application] --> DAX[DAX Cluster]
    DAX -->|cache miss| DDB[DynamoDB Table]
    DAX -->|cache hit| App
```

## Global Tables `#important`

- **Multi-region, multi-active** replication
- **Last-writer-wins** conflict resolution
- Monitor with CloudWatch: `ReplicationLatency` metric
- **TTL:** configure in one region, auto-replicates; TTL deletes don't consume source WCUs but **do** consume replicated WCUs
- Each global table has its own **DynamoDB Stream**
- Filter replicated writes in Lambda using custom Region attribute

## DynamoDB Streams

- **Ordered flow** of item-level changes (create, update, delete)
- Each record = single item modification with **sequence number**
- Records organized into **shards** (auto-managed)
- Records retained for **24 hours**
- Trigger **AWS Lambda** functions for real-time processing
- **Asynchronous** — no performance impact on table
- Separate **DynamoDB Streams endpoint** (not same as table endpoint)

## Read Consistency

| Type | Behavior | Cost |
|------|----------|------|
| **Strongly Consistent** | Reflects all prior writes | 1 RCU per 4 KB |
| **Eventually Consistent** | May not reflect recent writes | 0.5 RCU per 4 KB |

## Exam Tips `#exam-tip`

- **RCU/WCU calculations** appear frequently — know the formulas
- **On-Demand** for variable, **Provisioned** for predictable traffic
- **DAX** = microsecond reads (not ElastiCache — that's for RDS)
- **Global Tables** = multi-region active-active, last-writer-wins
- **Streams** = 24-hour retention, triggers Lambda, ordered per-item
- **GSI** = flexible, anytime; **LSI** = table creation only, shares capacity
- **Hot partitions** → use high-cardinality partition keys
- **Scheduled scaling** for predictable traffic spikes (not Auto Scaling alone)
- **PartiQL** provides SQL-like syntax for DynamoDB operations

## Gotchas `#gotcha`

- **LSI must be defined at table creation** — cannot add later
- Auto Scaling has **lag** — not suitable for sudden massive spikes
- DAX is for **DynamoDB only** (not a general-purpose cache)
- Streams records expire after **24 hours**
- Global Tables use **last-writer-wins** — no custom conflict resolution
- TTL deletes are free on source but **cost replicated WCUs** on global table targets
- Eventually consistent reads may return **stale data**

## Related Topics

- [Amazon S3](../storage/amazon-s3.md)
- [AWS Lambda](../compute/aws-lambda.md)
- [Amazon Kinesis Data Streams](../analytics/amazon-kinesis-streams.md)
