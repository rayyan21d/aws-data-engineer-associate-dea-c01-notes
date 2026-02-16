# Amazon Neptune

**Tags:** `#core` `#exam-tip`

Fully managed **graph database** optimized for storing and querying **billions of relationships** with **millisecond latency**. Supports **property graph** (Gremlin/openCypher) and **RDF** (SPARQL) models.

## Key Features

- **Purpose-built graph engine** — optimized for connected data
- Handles **billions of relationships** with sub-second queries
- **Multi-AZ** replication with automatic failover
- Up to **15 read replicas**
- Continuous backup to **S3** with PITR
- Supports **Gremlin**, **openCypher**, and **SPARQL** query languages

## Architecture

| Component | Details |
|-----------|---------|
| **Storage** | 6 copies across 3 AZs (Aurora-style) |
| **Read Replicas** | Up to 15, load-balanced reads |
| **Backup** | Continuous to S3, PITR supported |
| **Scaling** | Auto-scales storage, add replicas for read throughput |

## Query Languages

| Language | Graph Model | Use Case |
|----------|------------|----------|
| **Gremlin** | Property Graph | Traversal-based queries |
| **openCypher** | Property Graph | Declarative pattern matching |
| **SPARQL** | RDF (Resource Description Framework) | Semantic web, linked data |

## Use Cases `#important`

| Use Case | Why Neptune |
|----------|-----------|
| **Recommendation engines** | Analyze connected user/product data for personalized suggestions |
| **Fraud detection** | Uncover hidden relationships and anomalous patterns in real-time |
| **Knowledge graphs** | Model complex entity relationships for search and discovery |
| **Social networks** | Power social feeds, friend connections, interaction graphs |
| **Network security** | Map and analyze network topology and access patterns |
| **Drug discovery** | Model molecular interactions and biological pathways |

## Security

- **Encryption at rest:** AWS KMS
- **Encryption in transit:** HTTPS/TLS
- **Network isolation:** Amazon VPC
- **Access control:** IAM authentication
- **Fine-grained access:** IAM policies on Neptune resources

## High Availability

- **Multi-AZ** automatic replication
- **Automatic failover** to read replicas
- **Continuous backup** to S3
- **Point-in-time recovery** to any second within retention

## Exam Tips `#exam-tip`

- **Graph database** = when question mentions relationships, connections, patterns
- **Fraud detection, recommendations, social networks, knowledge graphs** → Neptune
- Supports **Gremlin + openCypher** (property graph) and **SPARQL** (RDF)
- **Aurora-style storage** — 6 copies, 3 AZs, continuous backup
- Up to **15 read replicas**
- **Not for general NoSQL** — use DynamoDB for key-value/document
- **Not for document storage** — use DocumentDB for MongoDB workloads

## Gotchas `#gotcha`

- **Not a general-purpose database** — specifically for graph workloads
- Choosing between Gremlin/openCypher and SPARQL depends on **data model** (property graph vs RDF)
- No serverless option for Neptune (unlike DynamoDB or Aurora Serverless)
- Regional service — no built-in global replication
- Don't confuse with **DocumentDB** (document DB) or **DynamoDB** (key-value)

## Related Topics

- [Amazon DynamoDB](./amazon-dynamodb.md)
- [Amazon DocumentDB](./amazon-documentdb.md)
