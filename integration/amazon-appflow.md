# Amazon AppFlow

**Tags:** `#core` `#exam-tip`

Fully managed integration service for **securely transferring data between SaaS applications and AWS services** without building custom API connectors. No-code/low-code — usable by admins and analysts.

## Key Concepts `#core`

- **Sources**: Salesforce, SAP, Zendesk, Slack, ServiceNow, and other SaaS apps
- **Destinations**: **Amazon S3**, **Amazon Redshift**, **Snowflake**, **Salesforce**
- **Bidirectional**: Can also write data back to SaaS destinations

## Flow Triggers `#exam-tip`

| Trigger Type | Description |
|---|---|
| **On Demand** | Manually triggered |
| **On Event** | Automatically runs when SaaS event occurs (e.g., new Salesforce record) |
| **On Schedule** | Recurring intervals (daily, weekly, etc.) |

## Data Transfer Features

### Incremental Transfers `#exam-tip`
- Only transfers records **added or changed** since last successful run
- Based on a **source timestamp field** (e.g., `CreatedDate`)
- Reduces data volume and cost

### Data Transformation
- **Filter** data based on criteria
- **Validate** data quality before transfer
- Built-in — no external ETL needed for simple transforms

## Security `#important`

| Feature | Details |
|---|---|
| **Encryption** | AWS managed keys or **customer-managed KMS keys** |
| **Transit** | Encrypted over public internet **or** privately via **AWS PrivateLink** |
| **KMS Integration** | AppFlow attaches resource policy to KMS key for access |

## When to Use AppFlow `#exam-tip`

| Scenario | Use AppFlow? |
|---|---|
| SaaS to S3/Redshift ingestion | **Yes** — primary use case |
| Salesforce data to data warehouse | **Yes** |
| Custom API integration | No — use Lambda or API Gateway |
| Real-time streaming | No — use Kinesis |
| Database-to-database migration | No — use DMS |

## Exam Tips `#exam-tip`

- **"SaaS to AWS"** in a question means **AppFlow**
- AppFlow supports **PrivateLink** for private data transfer (no internet)
- **Incremental transfers** reduce costs — exam may test this vs full load
- No custom code needed — differentiates from Lambda-based solutions
- Supports **Snowflake** as destination (not just AWS services)

## Gotchas `#gotcha`

- AppFlow is for **SaaS data integration**, NOT database migration (that is DMS)
- Not a real-time streaming service — use Kinesis for streaming
- Limited transformation capabilities — use **AWS Glue** for complex ETL
- Cannot connect to on-premises databases directly

## Related Topics
- [Amazon S3](../storage/amazon-s3.md) - Object storage destination
- [Amazon Redshift](../databases/amazon-redshift.md) - Data warehouse destination
- [Amazon EventBridge](./amazon-eventbridge.md) - Event-driven architecture
