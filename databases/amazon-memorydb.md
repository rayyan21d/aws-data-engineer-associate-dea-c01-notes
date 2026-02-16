# Amazon MemoryDB

**Tags:** `#core` `#exam-tip`

Fully managed, **Redis-compatible**, **in-memory database** with **durability**. Delivers **sub-millisecond reads** and **single-digit millisecond writes**. Unlike ElastiCache, MemoryDB provides **data persistence** as a primary database.

## Key Features

- **Redis-compatible** — use existing Redis code, clients, commands
- **Sub-millisecond** read latency, single-digit ms writes
- **Durable** — 6-way replication across 3 AZs + continuous backup to S3
- **Primary database** (not just a cache) — persistent storage
- **Fully managed** — automatic scaling, patching, backups

## MemoryDB vs ElastiCache `#exam-tip`

| Feature | MemoryDB | ElastiCache Redis |
|---------|----------|-------------------|
| **Primary use** | Durable in-memory **database** | **Cache** layer in front of DB |
| **Durability** | Yes — 6-way replication + S3 backup | Limited — data loss on restart |
| **Data persistence** | Yes — primary database | No — ephemeral cache |
| **Latency** | Sub-ms reads, single-digit ms writes | Sub-ms reads and writes |
| **Multi-AZ** | Yes (3 AZs) | Yes |

## Architecture

- **Cluster** of nodes: 1 primary + read replicas per shard
- **6-way replication** across 3 AZs for fault tolerance
- **Continuous backup** to S3 for durability
- Data survives **node failures, restarts, and full cluster loss**

## Use Cases

| Use Case | Why MemoryDB |
|----------|-------------|
| **Session stores** | Fast access + durability for user sessions |
| **Gaming leaderboards** | Real-time score updates, sub-ms reads |
| **Geospatial services** | Efficient geospatial data storage/retrieval |
| **Real-time analytics** | Near-instant access to streaming data |
| **Caching with durability** | Cache that survives restarts |

## Security

- **Encryption at rest:** AWS KMS
- **Encryption in transit:** TLS
- **Network isolation:** Amazon VPC
- **Access control:** IAM, Redis ACLs

## Pricing

- **Pay for what you use** — based on node type, number of nodes, data stored
- No upfront commitment
- Reduced operational overhead (fully managed)

## Exam Tips `#exam-tip`

- **MemoryDB = durable in-memory database** (primary DB, not just cache)
- **ElastiCache = ephemeral cache** in front of another DB (RDS, DynamoDB)
- Choose MemoryDB when you need **Redis + durability + primary database**
- Choose ElastiCache when you need a **read cache** to reduce DB load
- **6-way replication** across 3 AZs for fault tolerance
- **Redis-compatible** — no code changes for Redis migration
- Sub-millisecond latency for read-heavy real-time applications

## Gotchas `#gotcha`

- **Not a cache replacement** — it's a full database (more expensive than ElastiCache)
- Don't confuse with **ElastiCache** — different use cases
- Redis compatibility is not 100% — some commands may differ
- Not serverless — you choose **node types and count**

## Related Topics

- [Amazon DynamoDB](./amazon-dynamodb.md)
- [Amazon RDS](./amazon-rds.md)
