# Amazon ECS

**Tags:** `#core` `#exam-tip` `#important`

**Amazon Elastic Container Service (ECS)** is a fully managed container orchestration service for running Docker containers on **EC2** or serverlessly with **AWS Fargate**.

## Core Components

| Component | Description |
|---|---|
| **Cluster** | Logical grouping of EC2 instances or Fargate tasks |
| **Task Definition** | Blueprint: container image, CPU, memory, ports, env vars, volumes, logs |
| **Task** | Running instance of a task definition (one or more containers) |
| **Service** | Maintains desired count of tasks; integrates with load balancers |
| **ECS Agent** | Runs on EC2 instances; registers with ECS cluster |

## Launch Types `#exam-tip`

| Feature | **EC2 Launch Type** | **Fargate Launch Type** |
|---|---|---|
| **Infrastructure** | You provision & manage EC2 instances | AWS manages everything (serverless) |
| **ECS Agent** | Required on each EC2 instance | Not needed |
| **Scaling** | EC2 Auto Scaling Groups | Task-level scaling |
| **Pricing** | EC2 instance costs | Pay per vCPU + memory per task |
| **Control** | Full control over infrastructure | Less control, less overhead |
| **Use Case** | Custom requirements, GPU, cost optimization | Serverless, minimal ops |

## IAM Roles `#exam-tip`

| Role | Scope | Purpose |
|---|---|---|
| **EC2 Instance Profile** | EC2 Launch Type only | ECS Agent → pull ECR images, push CloudWatch logs, access Secrets Manager/SSM |
| **ECS Task Role** | Per task | Task → access S3, DynamoDB, other AWS services |

- Define **different task roles** per service for fine-grained access control `#exam-tip`

## Load Balancer Integration `#exam-tip`

| Load Balancer | Best For |
|---|---|
| **ALB** (Application) | Most ECS workloads; path/host routing, WebSocket support |
| **NLB** (Network) | High throughput, low latency; pairs with **PrivateLink** |
| **CLB** (Classic) | Legacy only; NOT recommended |

## Data Volumes - EFS Integration `#exam-tip`

- Mount **Amazon EFS** to ECS tasks for **persistent shared storage**
- Works with **both EC2 and Fargate** launch types
- **Fargate + EFS = serverless persistent storage** `#exam-tip`
- Multi-AZ shared storage for CMS, media processing, data pipelines
- **S3 cannot be mounted** as a file system on ECS tasks `#gotcha`

## Auto Scaling

- **Service Auto Scaling** - Adjust task count based on CPU/memory metrics
- **Cluster Auto Scaling** - Scale EC2 instances via Auto Scaling Groups
- Use **capacity providers** to link cluster and service scaling

## Monitoring - CloudWatch Container Insights `#exam-tip`

- Real-time monitoring for ECS tasks and clusters
- Auto-generated dashboards: CPU, memory, task status
- Integrated with **CloudWatch Logs** for centralized log management
- Custom alarms for memory exhaustion, task failures

## Troubleshooting

- **Task failures** - Check CloudWatch Logs + Metrics for resource exhaustion (CPU/memory)
- **ECS Agent logs** - Debug registration and scheduling issues
- **Node issues** - Review EC2 instance metrics; ensure proper sizing
- Check **security groups**, **IAM roles**, and **VPC configuration**

## Integration with Other Services

| Service | Integration Pattern |
|---|---|
| **Step Functions** | Orchestrate multi-step workflows with ECS tasks |
| **S3** | Read input / write output data |
| **RDS / DynamoDB** | Database access for stateful applications |
| **ECR** | Pull container images |
| **CloudWatch** | Logs, metrics, alarms, Container Insights |

## Exam Tips `#exam-tip`

- **Fargate** = serverless containers; no EC2 management
- **EC2 Launch Type** = full control, GPU support, custom AMIs
- **Task Role** = per-task IAM (least privilege); **Instance Profile** = ECS Agent permissions
- **ALB** = best for most ECS workloads (Layer 7 routing)
- **EFS + Fargate** = serverless persistent storage
- S3 is **NOT mountable** as filesystem on ECS; use EFS instead
- **Container Insights** = monitoring for containerized apps
- ECS Service maintains **desired task count** automatically

## Gotchas `#gotcha`

- **S3 cannot be mounted** as file system on ECS tasks
- EC2 Launch Type requires **ECS Agent** on every instance
- CLB does NOT support Fargate
- Task Definition changes require new **revision** (not in-place update)
- Fargate has less flexibility than EC2 (no GPU, no custom AMIs)
- ECS Agent must have **proper IAM permissions** to pull images from ECR

## Related Topics

- [Amazon ECR](./amazon-ecr.md)
- [Amazon EKS](./amazon-eks.md)
- [AWS Lambda](./aws-lambda.md)
- [Amazon EC2](./amazon-ec2.md)
