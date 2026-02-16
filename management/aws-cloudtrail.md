# AWS CloudTrail

**Tags:** `#core` `#exam-tip`

**AWS CloudTrail** enables governance, compliance, and auditing by logging **all API calls** and account activity across your AWS infrastructure. Tracks actions from Console, CLI, SDKs, and AWS services.

## Event Types `#exam-tip`

| Event Type | What It Tracks | Default? | Volume |
|-----------|----------------|----------|--------|
| **Management Events** | Resource operations (create/modify/delete) | **Yes** | Low-Medium |
| **Data Events** | Resource-level activity (S3 objects, Lambda invocations) | **No** | High |
| **Insights Events** | Unusual activity detection | **No** | Low |

### Management Events
- **Read Events** — list/describe operations (non-modifying)
- **Write Events** — create/delete/modify operations
- Examples: `IAM:AttachRolePolicy`, `EC2:CreateSubnet`, `CloudTrail:CreateTrail`

### Data Events `#exam-tip`
- **Not logged by default** due to high volume
- S3 object-level: `GetObject`, `PutObject`, `DeleteObject`
- Lambda function: `Invoke` API
- Must explicitly enable per resource type

## CloudTrail Insights `#exam-tip`

- Analyzes **write management events** to establish baseline of normal activity
- Detects anomalies: unusual IAM bursts, service limit hits, gaps in maintenance
- Generates **Insights Events** → S3 bucket + optional **EventBridge** event
- Use for **automated anomaly detection and remediation**

```mermaid
flowchart LR
    A[API Calls] --> B[CloudTrail]
    B --> C[Management Events]
    B --> D[Data Events]
    B --> E[Insights]
    C --> F[S3 Bucket]
    D --> F
    E --> F
    F --> G[Athena Queries]
    B --> H[CloudWatch Logs]
    H --> I[Metric Filters + Alarms]
    E --> J[EventBridge]
    J --> K[Automated Remediation]
```

## CloudTrail Lake

- **Managed data lake** for centralized CloudTrail event storage and analysis
- Logs retained up to **7 years** `#exam-tip`
- Data converted to **ORC format** for efficient querying
- **SQL-based query interface** — constrain by `eventTime` to control costs
- **Event Channels** — integrate with external services (Okta, LaunchDarkly, Clumio)

## Multi-Region & Organization Trails `#exam-tip`

- **Multi-region trail** — captures logs from **all AWS regions** → centralized S3 bucket
- **Organization trail** — applies to **all accounts** in AWS Organizations
- Best practice: enable both for comprehensive security monitoring

## Integration with Other Services

| Destination | Purpose |
|------------|---------|
| **Amazon S3** | Long-term log storage |
| **CloudWatch Logs** | Real-time monitoring, metric filters, alarms |
| **Athena** | SQL queries on CloudTrail logs in S3 |
| **EventBridge** | Automated responses to API events |

## Exam Tips `#exam-tip`

- CloudTrail = **"who did what, when"** (API auditing)
- **Management events** on by default; **data events** must be enabled
- **Insights** detects unusual **write** API patterns
- **CloudTrail Lake** = SQL queries on events, 7-year retention, ORC format
- **Organization trail** = all accounts in org logged centrally
- CloudTrail logs → S3 → **Athena** for ad-hoc investigation
- Logs delivered with ~15 min delay (not real-time)

## Gotchas `#gotcha`

- Data events (S3, Lambda) **not enabled by default** — common exam trap
- CloudTrail delivers logs with **~15 minute delay**, not real-time
- CloudTrail Lake costs based on data ingested and queries run
- Default event history in Console only retains **90 days** — need S3 for longer

## Related Topics
- [Amazon CloudWatch](./amazon-cloudwatch.md) - Monitoring, metric filters on CloudTrail logs
- [AWS Config](./aws-config.md) - Resource configuration compliance
- [Amazon S3](../storage/amazon-s3.md) - CloudTrail log storage
