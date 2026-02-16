# Amazon SNS

**Tags:** `#core` `#exam-tip`

**Amazon Simple Notification Service (SNS)** — fully managed **publish/subscribe (pub/sub)** messaging service for fan-out notifications to multiple subscribers simultaneously.

## Core Concepts `#core`

- **Topic**: Central channel for publishing messages
- **Publisher**: Sends messages to a topic
- **Subscriber**: Receives messages from a topic
- **Fan-Out**: Single message → multiple subscribers simultaneously

## Subscriber Types `#exam-tip`

| Subscriber | Use Case |
|---|---|
| **Amazon SQS** | Queue messages for async processing |
| **AWS Lambda** | Trigger serverless processing |
| **HTTP/HTTPS** | Webhook to web servers |
| **Email/Email-JSON** | Email notifications |
| **SMS** | Text message alerts |
| **Kinesis Data Firehose** | Stream to S3, Redshift, etc. |
| **Mobile Push** | GCM, APNS, ADM |

## SNS + SQS Fan-Out Pattern `#exam-tip`

```mermaid
graph LR
    App[Application] --> SNS[SNS Topic]
    SNS --> SQS1[SQS Queue 1<br/>Order Processing]
    SNS --> SQS2[SQS Queue 2<br/>Analytics]
    SNS --> SQS3[SQS Queue 3<br/>Notifications]
    SNS --> Lambda[Lambda Function]
```

- Publish once → deliver to **multiple SQS queues**
- Each queue processes independently (data persistence, retries, delayed processing)
- SQS queue **access policy** must allow SNS to send messages
- Subscribers can be added/removed dynamically

## Message Filtering `#exam-tip`

- **Attribute-based filtering** on subscription level
- Subscribers receive **only relevant messages**
- Reduces unnecessary processing and network traffic

## FIFO Topics `#exam-tip`

| Feature | Standard | FIFO |
|---|---|---|
| **Ordering** | Best effort | **Strict (by Message Group ID)** |
| **Deduplication** | No | **Yes (Deduplication ID or content-based)** |
| **Throughput** | High (millions/sec) | **300 msg/s** (3,000 with batching) |
| **Subscribers** | All types | **SQS FIFO queues only** |

## Limits & Scalability

| Metric | Value |
|---|---|
| **Subscriptions per topic** | 12,500,000 |
| **Topics per account** | 100,000 |
| **Message size** | 256 KB |

## S3 Event Notifications `#exam-tip`
- S3 can send event notifications to SNS topics (e.g., object created)
- S3 does **not** write data to SNS — only event metadata
- Common pattern: S3 → SNS → multiple SQS queues (fan-out)

## Security

| Feature | Details |
|---|---|
| **In-transit** | HTTPS encryption |
| **At-rest** | AWS KMS encryption |
| **Access control** | IAM policies + topic access policies |
| **Cross-account** | Supported via IAM policies |

## SNS vs SQS `#exam-tip`

| Feature | SNS | SQS |
|---|---|---|
| **Pattern** | **Pub/sub** (push) | **Queue** (pull) |
| **Delivery** | Push to subscribers | Consumer polls queue |
| **Persistence** | No (fire & forget) | **Yes** (retention up to 14 days) |
| **Consumers** | Multiple subscribers | Typically one consumer group |
| **Use case** | **Fan-out**, notifications | **Decoupling**, buffering |
| **Ordering** | FIFO available | FIFO available |

## Exam Tips `#exam-tip`

- **"Fan-out"** or **"multiple subscribers"** → **SNS**
- **"SNS + SQS"** = classic decoupling pattern (very common on exam)
- **S3 event notifications** can go to SNS, SQS, or Lambda
- **FIFO SNS** can only fan out to **FIFO SQS** queues
- SNS does **not persist** messages — combine with SQS for durability
- **Message filtering** reduces downstream processing

## Gotchas `#gotcha`

- SNS does **NOT** persist messages — if subscriber is down, message is lost (use SQS for persistence)
- **FIFO topics** only support **SQS FIFO** as subscribers
- FIFO throughput much lower than Standard (300 vs millions/sec)
- S3 sends **event notifications** to SNS, not actual data
- Message size limit: **256 KB** (use S3 for large payloads)

## Related Topics
- [Amazon SQS](./amazon-sqs.md) - Message queuing
- [AWS Lambda](../compute/aws-lambda.md) - Serverless compute target
- [Amazon EventBridge](./amazon-eventbridge.md) - Event-driven architecture
