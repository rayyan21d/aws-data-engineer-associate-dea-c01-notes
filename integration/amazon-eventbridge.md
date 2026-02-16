# Amazon EventBridge

**Tags:** `#core` `#exam-tip`

**Serverless event bus** for building event-driven architectures. Routes events from AWS services, SaaS apps, and custom applications to targets using rules-based filtering.

## Event Sources `#core`

| Source Type | Details |
|---|---|
| **AWS Services** | 90+ native integrations (no config needed) |
| **SaaS Applications** | Zendesk, Stripe, Datadog, etc. — **unique to EventBridge** |
| **Custom Apps** | Publish events via AWS SDK |

## Event Routing

- Events are **JSON-based** with defined structure
- **Rules** filter events by attributes and route to targets
- Two rule types:
  - **Event Patterns**: React to specific events (e.g., EC2 state change)
  - **Scheduled Events**: Cron-like schedules (e.g., every hour)

### Targets `#exam-tip`
- **15+ AWS service targets**: Lambda, SQS, SNS, Kinesis Data Streams, Kinesis Data Firehose, Step Functions, CodePipeline, etc.
- A single rule can route to **multiple targets**

## Event Bus Types `#exam-tip`

| Bus Type | Purpose |
|---|---|
| **Default** | AWS service events (auto-created) |
| **Custom** | Your application events |
| **SaaS** | Third-party SaaS partner events |

### Cross-Account Event Routing `#important`
- Share event buses via **resource-based policies**
- Aggregate events from **multiple AWS accounts** into a central account
- Aggregate across **AWS Organization** for centralized monitoring

## Advanced Features

### Event Archive and Replay `#exam-tip`
- **Archive**: Store all or filtered events indefinitely or with retention period
- **Replay**: Reprocess archived events for debugging, testing, or reprocessing
- Key for **disaster recovery** and **troubleshooting**

### Schema Registry and Discovery
- **Auto-discover** event schemas on your bus
- **Schema Registry**: Store, version, and manage schemas
- **Code bindings**: Auto-generate code for your app to work with events

## Performance

| Metric | Value |
|---|---|
| **Latency** | ~0.5 seconds |
| **Throughput** | Default limits, adjustable via AWS support |

## Security
- **IAM policies** for publish/subscribe control
- **Resource-based policies** for cross-account access
- Events encrypted **in transit** (HTTPS)

## EventBridge vs SNS vs SQS `#exam-tip`

| Feature | EventBridge | SNS | SQS |
|---|---|---|---|
| **Pattern** | Event bus + rules | Pub/sub | Message queue |
| **SaaS integration** | **Yes (native)** | No | No |
| **Content filtering** | **Advanced (JSON)** | Attribute-based | No |
| **Schema discovery** | **Yes** | No | No |
| **Archive and replay** | **Yes** | No | DLQ only |
| **Targets** | 15+ services | Subscribers | Consumers |
| **Use case** | Event routing/orchestration | Fan-out notifications | Decoupling/buffering |

## Exam Tips `#exam-tip`

- **"Event-driven"** + **"SaaS integration"** means **EventBridge**
- **"Cron schedule"** or **"scheduled Lambda"** means EventBridge rules
- **"Aggregate events across accounts"** means EventBridge cross-account
- **"Replay events"** means EventBridge Archive and Replay
- **"Schema discovery"** means EventBridge Schema Registry
- EventBridge replaced **CloudWatch Events** (same underlying service)

## Gotchas `#gotcha`

- Not for **direct message queuing** — use SQS for that
- ~0.5s latency — not for sub-millisecond requirements
- Default throughput limits — request increase for high-volume
- **Cannot guarantee ordering** — use SQS FIFO for strict ordering

## Related Topics
- [AWS Lambda](../compute/aws-lambda.md) - Common event target
- [Amazon SQS](./amazon-sqs.md) - Message queuing
- [Amazon SNS](./amazon-sns.md) - Pub/sub messaging
- [AWS Step Functions](./aws-step-functions.md) - Workflow orchestration
