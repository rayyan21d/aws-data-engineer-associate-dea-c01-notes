# AWS Batch

**Tags:** `#core` `#exam-tip`

Fully managed **batch computing** service. Run batch jobs as Docker containers on EC2/Spot instances at any scale. No cluster management — AWS handles provisioning, scaling, and scheduling.

## Core Concepts

- **Jobs** — unit of work submitted to Batch (runs as Docker container)
- **Job Definitions** — template specifying Docker image, vCPUs, memory, environment variables, IAM role
- **Job Queues** — jobs wait here until compute is available; priority-based
- **Compute Environments** — managed or unmanaged EC2/Spot/Fargate resources

## Key Features

- **Docker-based** — package jobs as Docker images with custom environments
- **Auto-provisioning** — dynamically provisions optimal EC2/Spot instance types and counts
- **Spot Instance support** — significant cost savings for fault-tolerant workloads
- **Fargate support** — serverless compute for Batch (no EC2 management)
- **Pay only for EC2/Spot instances** used during job execution
- **Array jobs** — run parallel copies of the same job (e.g., process 1000 files)
- **Job dependencies** — define execution order between jobs

## Integration Points `#exam-tip`

| Service | Integration |
|---|---|
| **AWS Step Functions** | Orchestrate complex multi-step workflows with Batch jobs |
| **CloudWatch Events / EventBridge** | Schedule batch jobs on cron/rate or event triggers |
| **Amazon S3** | Input/output data storage |
| **Amazon ECR** | Store Docker images for job definitions |
| **AWS Lambda** | Trigger Batch jobs from event-driven workflows |

## Compute Environments

| Type | Description |
|---|---|
| **Managed** | AWS provisions and scales EC2/Spot/Fargate automatically |
| **Unmanaged** | You manage your own EC2 instances; more control, more effort |

### Managed Compute Options

- **EC2 On-Demand** — reliable, predictable pricing
- **EC2 Spot** — up to 90% savings; can be interrupted
- **Fargate** — fully serverless; no instance management
- **Fargate Spot** — serverless + Spot pricing

## AWS Batch vs Glue `#exam-tip`

| Feature | **AWS Batch** | **AWS Glue** |
|---|---|---|
| **Purpose** | General batch computing | Data integration / ETL |
| **Compute** | EC2/Spot/Fargate (Docker) | Serverless Spark |
| **Languages** | Any (Docker container) | Python, Scala (Spark) |
| **Use Case** | HPC, rendering, simulation, data processing | ETL, data catalog, schema discovery |
| **Orchestration** | Step Functions, EventBridge | Glue Workflows, Step Functions |
| **Data Catalog** | None | Built-in Data Catalog |
| **Cost** | Per EC2/Spot/Fargate instance | Per DPU-hour |

### When to Choose `#exam-tip`

- **Batch** → any Docker workload, HPC, simulations, non-ETL data processing, custom runtimes
- **Glue** → ETL/ELT, Spark-based transforms, data catalog integration, schema management

## Exam Tips `#exam-tip`

- **Batch = Docker-based batch jobs** at any scale
- **No cluster management** — fully managed provisioning and scaling
- Choose **Batch over Lambda** when jobs exceed **15 minutes**
- Choose **Batch over Glue** when workload isn't ETL or needs custom Docker environments
- **Spot Instances** in Batch → massive cost savings for fault-tolerant jobs
- **Step Functions** orchestrate multi-step Batch workflows
- **Fargate compute** = no EC2 management for Batch jobs
- **Array jobs** for parallel processing of many independent items

## Gotchas `#gotcha`

- **Not serverless by default** — uses EC2/Spot (Fargate option is serverless)
- **Spot Instances can be interrupted** — ensure jobs are fault-tolerant or checkpointed
- **No built-in data catalog** — unlike Glue, no schema discovery
- **Job queue priority** matters — higher-priority queues are served first
- **Docker required** — jobs must be containerized
- **Compute environments** have instance type and vCPU limits

## Related Topics

- [AWS Lambda](./aws-lambda.md) — Serverless compute (short tasks)
- [AWS Glue](../analytics/aws-glue.md) — Serverless ETL
- [AWS Step Functions](../integration/aws-step-functions.md) — Workflow orchestration
