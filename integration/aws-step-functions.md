# AWS Step Functions

**Tags:** `#core` `#exam-tip` `#important`

Fully managed **serverless workflow orchestration** service. Coordinates microservices and distributed systems using visual **state machines** defined in **Amazon States Language (ASL)** — JSON/YAML-based.

## Core Concepts `#core`

- **State Machine**: The workflow definition
- **State**: Each step in the workflow
- **Execution**: A running instance of a state machine
- **ASL (Amazon States Language)**: JSON/YAML declarative language for defining workflows

```mermaid
graph TD
    Start([Start]) --> Task1[Task: Extract Data]
    Task1 --> Choice{Choice: Data Valid?}
    Choice -->|Yes| Transform[Task: Transform]
    Choice -->|No| Fail([Fail])
    Transform --> Parallel[Parallel: Load to Multiple Targets]
    Parallel --> S3[Task: Load to S3]
    Parallel --> Redshift[Task: Load to Redshift]
    S3 --> Success([Succeed])
    Redshift --> Success
```

## State Types `#exam-tip`

| State | Purpose | Key Detail |
|---|---|---|
| **Task** | Execute work (Lambda, SDK, API) | No branching logic |
| **Choice** | Conditional branching | Evaluates Choice Rules on input |
| **Wait** | Delay execution | Fixed time or timestamp |
| **Parallel** | Concurrent branches | Aggregates all results |
| **Map** | Iterate over collection | Batch/parallel processing of items |
| **Pass** | Pass-through (no-op) | For testing/placeholders |
| **Succeed** | Mark workflow success | Terminal state |
| **Fail** | Mark workflow failure | Terminal state with error message |

### Key State Details `#exam-tip`
- **Choice**: Only state that provides **conditional logic** (if/else)
- **Map**: Process S3 objects, CSV rows, JSON arrays — **key for data engineering**
- **Parallel**: Run independent tasks simultaneously — **no conditional logic**
- **Task**: Integrates with **200+ AWS services** via SDK

## Workflow Types `#exam-tip`

| Feature | Standard | Express |
|---|---|---|
| **Max duration** | **1 year** | **5 minutes** |
| **Execution model** | Exactly-once | At-least-once (async) / At-most-once (sync) |
| **Pricing** | Per state transition | Per execution + duration + memory |
| **History** | Full audit trail | CloudWatch Logs |
| **Use case** | Long-running, auditable | High-volume, short-duration |

## Error Handling `#important`

- **Retry**: Automatic retries with configurable intervals, backoff, max attempts
- **Catch**: Redirect to alternate states on specific errors
- Built-in error types: `States.ALL`, `States.Timeout`, `States.TaskFailed`

## Service Integrations `#core`

- **AWS Lambda**: Serverless compute
- **AWS Glue**: ETL jobs
- **Amazon ECS/Fargate**: Container tasks
- **AWS Batch**: Batch computing
- **Amazon DynamoDB**: Read/write operations
- **Amazon SQS/SNS**: Messaging
- **Amazon S3**: Object operations
- **Amazon SageMaker**: ML training/inference
- 200+ services via **AWS SDK Integration**

## Step Functions vs MWAA `#exam-tip`

| Feature | Step Functions | MWAA (Airflow) |
|---|---|---|
| **Language** | JSON/YAML (ASL) | **Python DAGs** |
| **Paradigm** | Serverless | Managed infrastructure |
| **Scheduling** | Needs EventBridge | **Built-in cron scheduler** |
| **Best for** | Serverless orchestration | **Complex ETL pipelines** |
| **Max duration** | 1 year / 5 min | No practical limit |
| **Open source** | No | **Yes (Apache Airflow)** |
| **External systems** | AWS SDK integrations | **SSH, APIs, extensive plugins** |
| **Visual designer** | **Yes** | Airflow UI (monitoring) |
| **Pricing** | Per state transition | Environment + workers |

## Exam Tips `#exam-tip`

- **"Orchestrate"** + **"serverless"** → **Step Functions**
- **"State machine"** or **"workflow visualization"** → Step Functions
- **Choice state** = conditional logic (if/else branching)
- **Map state** = iterate over items (batch processing)
- **Max execution: 1 year** (Standard) — suitable for long-running processes
- **"Visual workflow"** → Step Functions (not MWAA)
- Error handling: **Retry + Catch** (exam loves this)
- Integrates with **200+ AWS services**

## Gotchas `#gotcha`

- **Express workflows**: max **5 minutes** — don't confuse with Standard (1 year)
- Express = **at-least-once** delivery — not exactly-once
- **No built-in scheduler** — must pair with EventBridge for cron
- **Parallel state ≠ Choice state** — Parallel runs all branches, Choice picks one
- Map state ≠ Parallel — Map iterates over **collection items**, Parallel runs **fixed branches**
- **ASL is JSON/YAML**, not Python — MWAA uses Python

## Related Topics
- [AWS Lambda](../compute/aws-lambda.md) - Common task target
- [Amazon MWAA](./amazon-mwaa.md) - Alternative orchestration (Airflow)
- [AWS Glue](../analytics/aws-glue.md) - ETL integration
- [AWS Batch](../compute/aws-batch.md) - Batch computing
