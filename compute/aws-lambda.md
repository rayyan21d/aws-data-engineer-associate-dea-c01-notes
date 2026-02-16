# AWS Lambda

**Tags:** `#core` `#exam-tip` `#important`

**Serverless compute** service that runs code in response to events without provisioning servers. Auto-scales, pay-per-use (per invocation + duration). Central to event-driven data engineering pipelines.

## Core Concepts

- **Event-driven** — triggered by S3, DynamoDB, Kinesis, SQS, SNS, API Gateway, EventBridge
- **Max execution:** **15 minutes** per invocation
- **Memory:** 128 MB – 10,240 MB (CPU scales proportionally)
- **Deployment package:** up to **250 MB** unzipped (including layers)
- **Supported languages:** Python, Node.js, Java, Go, Ruby, C#, custom runtimes

```mermaid
flowchart LR
    S3[S3 Event] --> L[Lambda Function]
    DDB[DynamoDB Stream] --> L
    KIN[Kinesis Stream] --> L
    SQS[SQS Queue] --> L
    API[API Gateway] --> L
    L --> T1[Transform & Load]
    L --> T2[Trigger Step Functions]
    L --> T3[Write to DynamoDB/S3]
```

## VPC Integration `#exam-tip`

- Default: runs in **AWS-owned VPC** (access to public services: S3, DynamoDB)
- **VPC-enabled:** required for private resources (RDS, ElastiCache, Redshift)
  - Needs **ENI** in your VPC → requires sufficient **IP addresses**
  - Internet access from VPC → requires **NAT Gateway** in public subnet
  - Use subnets in **multiple AZs** for fault tolerance
- **Dedicated tenancy VPC** → cannot connect directly; peer with default tenancy VPC

## Concurrency & Scaling `#exam-tip`

| Feature | Detail |
|---|---|
| **Default concurrency** | 1,000 per account per region |
| **Reserved concurrency** | Guarantees capacity for a function; limits max concurrency |
| **Provisioned concurrency** | Pre-warms instances → **eliminates cold starts** |
| **SnapStart** | Improves cold starts for infrequently invoked Java functions |
| **Throttling** | Returns `429 TooManyRequestsException` when limit reached |
| **EC2ThrottledException** | Insufficient ENI/IP addresses in VPC |

> **Provisioned Concurrency vs SnapStart:** Provisioned = always warm, consistent latency. SnapStart = snapshot-based, good for infrequent invocations but **less consistent** than provisioned.

## Lambda Layers `#exam-tip`

- ZIP archives with shared libraries/dependencies/custom runtimes
- Up to **5 layers** per function
- Installed in `/opt` in order specified (later layers can overwrite earlier)
- Each version is **immutable**; functions using deleted layer versions keep working
- Resource-based policies for sharing across accounts
- **Total unzipped size** (function + layers) must be **< 250 MB**

## Error Handling & Retries

- **Asynchronous invocation** (S3, SNS): 2 automatic retries
- **Stream-based** (Kinesis, DynamoDB): retries until data expires from stream
- **SQS:** message returns to queue after visibility timeout
- **Dead Letter Queue (DLQ):** route failed events to SQS/SNS
- **Destinations:** route success/failure to SQS, SNS, Lambda, or EventBridge
- Functions should be **idempotent** to handle retries safely

## Lambda + EFS `#exam-tip`

- Mount **Amazon EFS** for persistent shared storage across invocations
- Lambda must be in a **VPC** to access EFS
- Use case: ML model files, shared data processing
- **Increases cold start latency**

## S3 Object Lambda

- Attach Lambda to S3 GET requests → **transform data on-the-fly**
- Use case: PII redaction, dynamic image resize, format conversion

## Cost Management

- **Billed per:** invocation count + duration (GB-seconds)
- **Timeout:** 1 sec – 15 min (avoid over-provisioning)
- Set **CloudWatch Alarms** on `ConcurrentExecutions` and `Invocations`
- Use **AWS Budgets** for daily cost monitoring
- Schedule with **rate expressions** or **cron expressions** (min: every 1 minute)

## Security

- **Execution role** (IAM role) — permissions for AWS service access
- **Resource-based policy** — controls who/what can invoke the function
- **Least privilege** — grant only required permissions
- **VPC + private subnets** for private resource access

## Lambda vs Batch vs Glue Comparison `#exam-tip`

| Feature | **Lambda** | **AWS Batch** | **AWS Glue** |
|---|---|---|---|
| **Type** | Serverless function | Managed batch computing | Serverless ETL |
| **Max Duration** | 15 minutes | No limit | No limit |
| **Compute** | Managed (memory-based) | EC2/Spot (Docker containers) | Managed Spark/Python |
| **Scaling** | Auto (per invocation) | Auto (job queue) | Auto (DPUs) |
| **Use Case** | Short event-driven tasks | Long-running batch processing | ETL/data integration |
| **Orchestration** | Event triggers, Step Functions | Step Functions, CloudWatch | Glue Workflows, Step Functions |
| **Languages** | Python, Node.js, Java, etc. | Any (Docker) | Python, Scala (Spark) |
| **Data Volume** | Small-medium | Large | Large |
| **Cost Model** | Per invocation + duration | Per EC2/Spot instance | Per DPU-hour |

### When to Choose `#exam-tip`

- **Lambda** → short tasks (<15 min), event-driven, real-time processing
- **Batch** → long-running, compute-heavy, Docker-based batch jobs
- **Glue** → ETL/ELT, data catalog integration, Spark-based transforms

## Exam Tips `#exam-tip`

- **15-minute max** execution — anything longer → use Batch, Glue, or ECS/Fargate
- **Provisioned concurrency** eliminates cold starts (use for latency-sensitive)
- **VPC-enabled Lambda** needs NAT Gateway for internet access
- **Layers** share code across functions (max 5, total < 250 MB unzipped)
- **DLQ/Destinations** for handling failed async invocations
- **Idempotent functions** — critical for stream-based retries (Kinesis, DynamoDB)
- **EC2ThrottledException** = not enough ENIs/IPs in VPC
- Lambda can mount **EFS** but needs VPC config and adds cold start latency
- **S3 Object Lambda** = transform S3 GET responses without storing copies

## Gotchas `#gotcha`

- **15-minute hard limit** — cannot be extended
- **Cold starts** — VPC-enabled and EFS-mounted functions are slower
- **250 MB deployment limit** (unzipped, including layers)
- **Default 1,000 concurrent executions** per account/region — shared across ALL functions
- **Reserved concurrency** limits the function but also **reserves** capacity (reduces pool for others)
- Stream-based retries can cause **infinite retry loops** if function always fails
- Lambda in **dedicated tenancy VPC** doesn't work — must peer with default tenancy
- **SnapStart is Java-only** and less reliable than provisioned concurrency

## Related Topics

- [Amazon API Gateway](../integration/amazon-api-gateway.md) — API management
- [Amazon SQS](../integration/amazon-sqs.md) — Message queues
- [Amazon Kinesis](../analytics/amazon-kinesis-streams.md) — Real-time streaming
- [Amazon DynamoDB](../databases/amazon-dynamodb.md) — NoSQL database
