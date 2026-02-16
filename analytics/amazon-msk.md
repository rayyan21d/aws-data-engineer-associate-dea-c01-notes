# Amazon MSK (Managed Streaming for Apache Kafka)

**Tags:** `#core` `#exam-tip`

Fully managed **Apache Kafka** service for building real-time streaming data pipelines. Uses EC2-hosted Kafka brokers with automated deployment, scaling, and patching. Full Kafka API compatibility — no code changes from open-source Kafka.

## Architecture `#core`

```mermaid
graph LR
    Producers[Producers<br/>Kafka APIs] --> Brokers[MSK Brokers<br/>Multi-AZ]
    Brokers --> Consumers[Consumers<br/>Kafka APIs]
    Brokers --> Connect[MSK Connect<br/>S3, OpenSearch, etc.]
```

- **Brokers** run on EC2 instances across multiple AZs
- **Topics** are divided into **partitions** (distributed across brokers)
- Data replicated across AZs for durability

## Key Features

| Feature | Details |
|---------|---------|
| **Fully managed** | Automated provisioning, patching, monitoring |
| **Multi-AZ replication** | High availability and durability |
| **Kafka API compatible** | Use existing Kafka tools and code |
| **Vertical + horizontal scaling** | No downtime during scaling |
| **Configurable message size** | Default 1 MB, adjustable for larger payloads |
| **MSK Connect** | Managed Kafka Connect for data integration |
| **MSK Serverless** | No cluster management, throughput-based pricing |

## MSK Connect

- Deploy **managed Kafka connectors** for data movement
- Built on Kafka Connect (v2.7.1)
- Key integrations:
  - **Amazon S3** — read/write data
  - **Amazon OpenSearch** — search indexing
  - **Debezium** — CDC (change data capture) from databases
- **Auto-scales** with workload
- **Pay-as-you-go** pricing

## MSK Serverless `#exam-tip`

- **No cluster management** — auto-provisions partitions and compute
- **Throughput-based pricing** — scales on demand
- Ideal for variable/unpredictable workloads
- Still uses Kafka APIs

## Security

### Encryption
| Type | Mechanism |
|------|-----------|
| **In-transit** | TLS (broker-to-broker, client-to-broker) |
| **At-rest** | AWS KMS (EBS volumes) |

### Access Control
| Method | Description |
|--------|-------------|
| **Kafka ACLs** | Topic-level read/write permissions |
| **mTLS** | Mutual TLS client authentication |
| **SASL/SCRAM** | Username/password authentication |
| **IAM Access Control** | AWS IAM policies for auth `#exam-tip` |

> Default: `allow.everyone.if.no.acl.found = true` — all access allowed without ACLs `#gotcha`

## Monitoring

| Level | Scope |
|-------|-------|
| **Basic** | Cluster-level health (CloudWatch) |
| **Enhanced** | Broker-level metrics |
| **Topic-level** | Per-topic data flow metrics |

### Logging Options
- **CloudWatch Logs** — centralized log analysis
- **Amazon S3** — long-term log storage
- **Kinesis Data Streams** — real-time log processing

### Prometheus Integration
- **JMX Exporter** — Java/Kafka metrics
- **Node Exporter** — CPU, disk, system metrics

## Kinesis Data Streams vs Amazon MSK `#exam-tip`

| Feature | Kinesis Data Streams | Amazon MSK |
|---------|---------------------|------------|
| **Protocol** | AWS proprietary | Open-source Apache Kafka |
| **Unit of scale** | Shards (1 MB/s in, 2 MB/s out) | Partitions (configurable) |
| **Message size** | 1 MB (fixed) | 1 MB default, **configurable** |
| **Data retention** | 24h–365 days | Configurable (unlimited with tiered storage) |
| **Scaling** | Shard splitting/merging or On-Demand | Broker/partition scaling |
| **Authentication** | IAM only | IAM, mTLS, SASL/SCRAM, ACLs |
| **Ecosystem** | AWS-native tools | Full Kafka ecosystem (Connect, Schema Registry) |
| **Serverless option** | On-Demand mode | MSK Serverless |
| **Best for** | AWS-native pipelines | Kafka migrations, open-source tooling |
| **Management** | Minimal (AWS managed) | More config (broker settings, partitions) |

### When to Choose Which `#exam-tip`

**Choose Kinesis Data Streams when:**
- Building AWS-native pipelines
- Want minimal operational overhead
- Need Enhanced Fan-Out for multiple consumers
- Using KPL/KCL libraries

**Choose Amazon MSK when:**
- Migrating existing Kafka workloads
- Need Kafka ecosystem tools (Connect, Schema Registry)
- Require larger message sizes
- Want open-source flexibility
- Need mTLS or SASL/SCRAM authentication

## Exam Tips `#exam-tip`

- MSK = **managed Kafka** — full API compatibility, no code changes
- **MSK Connect** = managed Kafka Connect for data pipelines (S3, OpenSearch, Debezium)
- **MSK Serverless** = no cluster management, auto-scaling
- **Kafka ACLs** provide topic-level access control
- MSK supports **mTLS, SASL/SCRAM, and IAM** — more auth options than Kinesis
- **Multi-AZ replication** is automatic
- Know the **KDS vs MSK comparison table** — very common exam topic

## Gotchas `#gotcha`

- Default ACL setting allows **everyone** access — must configure ACLs for security
- MSK requires more operational knowledge than Kinesis Data Streams
- **MSK Connect** connectors must be compatible with Kafka Connect v2.7.1
- Scaling MSK clusters is possible but **slower** than Kinesis On-Demand
- MSK is **not serverless by default** — must explicitly choose MSK Serverless

## Related Topics
- [Amazon Kinesis Streams](./amazon-kinesis-streams.md) - AWS-native streaming
- [Amazon Managed Flink](./amazon-managed-flink.md) - Stream processing
