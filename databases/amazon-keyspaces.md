# Amazon Keyspaces

**Tags:** `#core` `#exam-tip`

Fully managed, **serverless**, **Apache Cassandra-compatible** database. Run Cassandra workloads with existing code and tools. No server provisioning, patching, or maintenance.

## Key Features

- **Serverless** — auto-scales tables up/down based on traffic
- **Virtually unlimited** throughput and storage
- **Encrypted by default** (at rest and in transit)
- **Continuous backup** with PITR (up to 35 days)
- **Pay-per-use** pricing — no upfront costs
- Compatible with **CQL (Cassandra Query Language)**

## Architecture

| Feature | Details |
|---------|---------|
| **Type** | Wide-column NoSQL (Cassandra-compatible) |
| **Scaling** | Automatic, serverless |
| **Storage** | Virtually unlimited |
| **Throughput** | Thousands of requests/sec |
| **Encryption** | Default at rest + in transit |

## Capacity Modes

| Mode | Description |
|------|-------------|
| **On-Demand** | Pay per read/write, auto-scales, no capacity planning |
| **Provisioned** | Specify read/write throughput, predictable workloads |

## Integration with AWS Services

| Service | Integration |
|---------|-------------|
| **IAM** | Authentication and authorization |
| **CloudWatch** | Performance monitoring, alerts, custom metrics |
| **AWS Lambda** | Serverless event-driven processing on table events |
| **AWS DMS** | Migrate from self-managed Cassandra |

## Security

- **Encryption at rest:** AWS managed keys (default)
- **Encryption in transit:** TLS
- **Access control:** IAM roles and policies
- **VPC support:** VPC endpoints for private access

## Pricing

- **Pay-as-you-go** — based on capacity, throughput, and storage
- No upfront costs or long-term commitments
- Cost-efficient for **variable workloads**

## Exam Tips `#exam-tip`

- **Cassandra-compatible** = use when migrating Cassandra workloads to AWS
- **Serverless** = no capacity planning, auto-scales
- **Encrypted by default** — unlike some other services
- PITR backup up to **35 days**
- Use **existing CQL code** and Cassandra drivers
- Compare with **DynamoDB**: Keyspaces for Cassandra compatibility; DynamoDB for native AWS NoSQL

## Gotchas `#gotcha`

- **Not 100% Cassandra feature parity** — some CQL features may differ
- No self-managed cluster control (it's fully managed)
- Regional service — not multi-region by default
- Compare carefully with DynamoDB for new projects (DynamoDB has richer AWS integrations)

## Related Topics

- [Amazon DynamoDB](./amazon-dynamodb.md)
- [AWS DMS](../migration/aws-dms.md)
