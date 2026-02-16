# Amazon MWAA

**Tags:** `#core` `#exam-tip` `#important`

**Amazon Managed Workflows for Apache Airflow (MWAA)** — fully managed orchestration service for running **Apache Airflow** in the cloud. Automates complex data pipelines using Python-based **DAGs** (Directed Acyclic Graphs).

## Core Concepts `#core`

- **Apache Airflow**: Open-source platform for authoring, scheduling, and monitoring **batch-oriented** workflows
- **DAG**: Workflow defined in **Python code** — tasks as nodes, edges as dependencies
- **Operators**: Pre-built tasks (e.g., S3, Glue, EMR, Lambda operators)
- **Hooks**: Connectors to external systems
- **Executors**: Define how tasks run (MWAA uses Celery executor)

```mermaid
graph LR
    S3[S3 Bucket DAGs + Plugins] --> MWAA[MWAA Environment Scheduler + Workers]
    MWAA --> WebUI[Airflow Web UI]
    MWAA --> Glue[AWS Glue Jobs]
    MWAA --> EMR[EMR Clusters]
    MWAA --> Lambda[Lambda Functions]
    MWAA --> Redshift[Redshift Queries]
    MWAA --> Batch[AWS Batch Jobs]
```

## Architecture `#important`

| Component | Details |
|---|---|
| **DAG Storage** | Python scripts stored in **Amazon S3** |
| **Execution** | Runs within a **VPC** (private or public endpoints) |
| **Web UI** | Airflow Web UI for monitoring, triggering, pausing tasks |
| **Auto-scaling** | Workers scale based on queue depth and task runtime |
| **Dependencies** | Managed via `requirements.txt` in S3 |

## Key Features

### Auto-Scaling Workers `#exam-tip`
- Scales **Airflow workers** automatically based on:
  - Number of tasks in queue
  - Average task run time
- No manual intervention required

### SSH Integration
- **SSHOperator** connects to remote EC2 instances
- Upload `.pem` key to DAGs directory in S3
- Install `apache-airflow-providers-ssh` via `requirements.txt`

## AWS Service Integrations `#core`

| Category | Services |
|---|---|
| **Storage** | S3, Redshift, DynamoDB, Athena |
| **ETL** | AWS Glue, EMR |
| **Compute** | Lambda, AWS Batch, Fargate, EKS |
| **ML** | SageMaker |
| **Streaming** | Kinesis |
| **Messaging** | SQS, SNS |

## Security

- **IAM roles** for workflow access control
- **AWS Secrets Manager** for credentials/API keys
- **Encryption** in transit and at rest
- Runs in **VPC** for network isolation

## MWAA vs Step Functions `#exam-tip`

| Feature | MWAA (Airflow) | Step Functions |
|---|---|---|
| **Language** | **Python DAGs** | **JSON/YAML (ASL)** |
| **Best for** | Complex ETL, batch pipelines | Serverless microservice orchestration |
| **Scheduling** | **Built-in scheduler** (cron) | Needs EventBridge for scheduling |
| **Open source** | **Yes (Apache Airflow)** | No (AWS proprietary) |
| **UI** | **Rich Airflow Web UI** | Visual workflow designer |
| **Scaling** | Auto-scales workers | Automatic |
| **Max duration** | No practical limit | 1 year (Standard) / 5 min (Express) |
| **Pricing** | Environment + workers | Per state transition |
| **External systems** | **Extensive** (SSH, APIs, DBs) | AWS SDK integrations |
| **Use case** | **Data engineering pipelines** | Serverless orchestration |

## Exam Tips `#exam-tip`

- **"Apache Airflow"** or **"DAG"** means **MWAA**
- **"Complex ETL orchestration"** with multiple services means MWAA
- **"Python-based workflows"** means MWAA (Step Functions uses JSON ASL)
- **"Managed Airflow"** — AWS handles infra, you write DAGs
- DAGs stored in **S3**, not locally
- MWAA runs in a **VPC** — important for networking questions
- **Open source** advantage — no vendor lock-in, portable to self-managed Airflow

## Gotchas `#gotcha`

- **Not serverless** — runs on managed infrastructure (more expensive than Step Functions for simple workflows)
- DAGs must be in **S3** — cannot upload through UI
- **VPC required** — adds networking complexity
- Not ideal for **simple, linear workflows** — use Step Functions instead
- Cold start time when scaling workers

## Related Topics
- [AWS Step Functions](./aws-step-functions.md) - Alternative orchestration
- [AWS Glue](../analytics/aws-glue.md) - Serverless ETL
- [Amazon EMR](../analytics/amazon-emr.md) - Big data processing
- [AWS Lambda](../compute/aws-lambda.md) - Serverless compute
