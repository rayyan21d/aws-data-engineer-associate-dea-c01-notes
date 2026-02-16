# Amazon SQS

**Tags:** `#core` `#exam-tip`

**Amazon Simple Queue Service (SQS)** — fully managed message queuing service for **decoupling** and scaling microservices, distributed systems, and serverless applications.

## Queue Types `#exam-tip`

| Feature | Standard Queue | FIFO Queue |
|---|---|---|
| **Throughput** | ~15,000 msg/sec (unlimited) | 300 msg/sec (3,000 with batching) |
| **Ordering** | Best-effort | **Strict (by Message Group ID)** |
| **Delivery** | **At-least-once** (may duplicate) | **Exactly-once** |
| **Message size** | 256 KB | 256 KB |
| **Naming** | Any name | Must end with **`.fifo`** suffix |
| **Deduplication** | No | 5-minute deduplication window |

> **Cannot convert** Standard → FIFO. Must create new FIFO queue.

## Message Lifecycle `#core`

```mermaid
graph LR
    Producer --> Queue[SQS Queue]
    Queue --> Consumer[Consumer polls]
    Consumer --> Process[Process message]
    Process --> Delete[Delete message]
    Process -.->|Failed| Visible[Message becomes visible again]
    Visible -.->|MaxReceiveCount exceeded| DLQ[Dead-Letter Queue]
```

## Key Configuration `#exam-tip`

| Setting | Default | Max | Notes |
|---|---|---|---|
| **Retention** | 4 days | **14 days** | How long messages stay |
| **Visibility timeout** | 30 sec | **12 hours** | Hidden after receive |
| **Delay queue** | 0 sec | **15 min** | Postpone delivery |
| **Message timer** | 0 sec | **15 min** | Per-message invisibility |
| **Long polling wait** | 0 sec | **20 sec** | `ReceiveMessageWaitTimeSeconds` |

## Polling Mechanisms `#exam-tip`

| Type | Behavior | Cost |
|---|---|---|
| **Short Polling** | Returns immediately (even if empty) | **Higher** (empty responses) |
| **Long Polling** | Waits up to 20 sec for messages | **Lower** (fewer API calls) |

> **Best practice**: Always use **long polling** to reduce costs.

## Dead-Letter Queues (DLQ) `#exam-tip`

- Messages failing processing → moved to DLQ after **MaxReceiveCount** exceeded
- Default MaxReceiveCount: **10**
- **Redrive policy**: Configured on source queue, specifies DLQ and threshold
- DLQ must be **same type** as source (Standard → Standard, FIFO → FIFO)
- Use for **debugging** failed messages

> DLQs do **NOT** postpone delivery — use delay queues for that.

## Security

| Feature | Details |
|---|---|
| **In-transit** | HTTPS endpoints |
| **At-rest** | **SSE with KMS** (encrypts body only, not metadata) |
| **Access control** | IAM policies + queue access policies |
| **VPC access** | **VPC endpoints** via AWS PrivateLink |

## Auto Scaling with SQS `#exam-tip`

- Use **backlog per instance** metric for target tracking:
  - `Backlog per instance = ApproximateNumberOfMessages / InService instances`
  - Set target = acceptable backlog per instance
- **NOT** `ApproximateNumberOfMessagesVisible` alone (doesn't scale proportionally)

## SQS vs Kinesis Data Streams `#exam-tip`

| Feature | SQS | Kinesis Data Streams |
|---|---|---|
| **Pattern** | Message queue (pull) | Real-time stream |
| **Ordering** | FIFO only | **Always ordered** (per shard) |
| **Delivery** | At-least-once / Exactly-once | Exactly-once (consumers) |
| **Retention** | 4 days (max 14) | 24 hours (max **365 days**) |
| **Message size** | 256 KB | **1 MB** |
| **Scaling** | Automatic | Manual shard management |
| **Replay** | No (consumed = deleted) | **Yes** (multiple consumers) |
| **DLQ** | **Yes** | No |
| **Latency** | <10 ms | Milliseconds |
| **Cost** | Per request | Per shard-hour |
| **Use case** | Decoupling, async processing | **Streaming**, real-time analytics |

## Best Practices `#important`

1. **Always delete messages** after processing — they persist until deleted
2. Use **long polling** to reduce costs
3. Separate queues for **different priorities**
4. Enable **SSE-KMS** for sensitive data
5. Use **DLQs** for handling failures

## Exam Tips `#exam-tip`

- **"Decouple"** or **"buffer"** → **SQS**
- **"Exactly-once processing"** → **SQS FIFO**
- **"Long polling"** → reduces cost (set `ReceiveMessageWaitTimeSeconds`)
- **"Message not deleted"** → will be reprocessed after visibility timeout
- **"Backlog per instance"** → correct metric for SQS-based auto scaling
- **SNS + SQS fan-out** → classic architecture pattern
- **FIFO queue name** must end with `.fifo`

## Gotchas `#gotcha`

- **Cannot convert** Standard queue to FIFO — must recreate
- SSE encrypts **message body only**, not metadata (ID, timestamps)
- FIFO throughput significantly lower (300 msg/s vs unlimited)
- **Messages persist** until explicitly deleted — design for idempotency
- DLQ cannot **postpone** delivery — use delay queues
- `ApproximateNumberOfMessagesVisible` alone is **wrong metric** for auto scaling

## Related Topics
- [Amazon SNS](./amazon-sns.md) - Pub/sub messaging
- [AWS Lambda](../compute/aws-lambda.md) - Serverless consumer
- [Amazon Kinesis Streams](../analytics/amazon-kinesis-streams.md) - Real-time streaming
