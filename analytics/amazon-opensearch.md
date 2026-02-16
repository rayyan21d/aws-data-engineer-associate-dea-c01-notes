# Amazon OpenSearch Service

**Tags:** `#core` `#exam-tip`

Fully managed **search, analytics, and visualization** service (formerly Amazon Elasticsearch Service). Real-time log analytics, full-text search, application monitoring, and security analytics. Includes **OpenSearch Dashboards** for visualization.

## Components `#core`

| Component | Description |
|-----------|-------------|
| **Domain** | Managed OpenSearch cluster |
| **Documents** | JSON objects — basic unit of data |
| **Indices** | Logical collection of related documents |
| **Shards** | Index partitions distributed across nodes |
| **Replicas** | Copies of shards for redundancy |
| **Nodes** | Instances in cluster (typically 3 master nodes) |

> **Tip:** Memory issues? Reduce shards by **deleting old indices** `#exam-tip`

## Storage Tiers `#exam-tip`

| Tier | Storage | Cost | Use Case |
|------|---------|------|----------|
| **Hot** | EBS (data nodes) | Highest | Active queries, high-throughput |
| **UltraWarm** | S3-backed | Medium | Infrequent reads, few writes |
| **Cold** | S3-backed | Lowest | Rare access, forensic analysis |

- Move data through tiers with **Index State Management** policies
- **UltraWarm + Cold** significantly reduce costs for log retention

## Use Cases

- **Full-text search** — application search, autocomplete
- **Log analytics** — aggregate, monitor, troubleshoot
- **Application monitoring** — performance metrics, real-time health
- **Security analytics** — threat detection, SIEM integration
- **Clickstream analytics** — user behavior analysis

## Common Data Pipeline

```mermaid
graph LR
    Logs[Application Logs] --> KDS[Kinesis Data Streams]
    KDS --> Firehose[Kinesis Firehose]
    Firehose --> OS[OpenSearch]
    OS --> Dashboards[OpenSearch Dashboards]
    Lambda[Lambda] --> OS
```

## Security

| Feature | Description |
|---------|-------------|
| **Resource-based policies** | Attached directly to OpenSearch domain |
| **Identity-based policies** | IAM users/roles permissions |
| **IP-based policies** | Restrict by IP address/CIDR |
| **VPC deployment** | Network isolation with security groups |
| **Request signing** | AWS Signature V4 authentication |
| **Amazon Cognito** | User auth for **OpenSearch Dashboards** `#exam-tip` |

> **Cognito** is the go-to for managing user access to OpenSearch Dashboards `#exam-tip`

## Exam Tips `#exam-tip`

- OpenSearch = **search + analytics + visualization** (not just search)
- **3 storage tiers**: Hot → UltraWarm → Cold (know cost optimization)
- **Cognito** integration for Dashboards authentication
- Common pattern: **Kinesis Firehose → OpenSearch** for log analytics
- **Lambda → OpenSearch** for event-driven indexing
- Formerly Elasticsearch — exam may reference either name
- **Shards** = how data is distributed; reduce for memory issues
- Use **VPC deployment** for network isolation

## Gotchas `#gotcha`

- **Not a data warehouse** — use Redshift for structured analytics
- Too many shards = memory pressure; too few = hot spots
- **UltraWarm/Cold** have limited write capabilities (mostly read)
- Cognito is for Dashboards access, not API access (use IAM/SigV4 for API)
- Index management is manual unless you configure lifecycle policies
- OpenSearch ≠ OpenSearch Serverless (different service)

## Related Topics
- [Amazon Kinesis Firehose](./amazon-kinesis-firehose.md) - Streaming data delivery
- [AWS Lambda](../compute/aws-lambda.md) - Serverless compute
