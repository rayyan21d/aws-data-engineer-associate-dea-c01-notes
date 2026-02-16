# Amazon CloudWatch

**Tags:** `#core` `#exam-tip`

**Amazon CloudWatch** is AWS's monitoring and observability service. Collects metrics, logs, and events across AWS services for real-time performance monitoring, alerting, and automated actions.

```mermaid
flowchart TB
    subgraph Sources
        EC2[EC2 Instances]
        Lambda[Lambda Functions]
        ECS[ECS Containers]
        VPC[VPC Flow Logs]
        CT[CloudTrail]
        R53[Route 53]
        Custom[Custom Metrics]
    end
    subgraph CloudWatch
        Metrics[CW Metrics]
        Logs[CW Logs]
        Alarms[CW Alarms]
        Dash[Dashboards]
        Insights[Logs Insights]
    end
    subgraph Actions
        SNS[Amazon SNS]
        ASG[Auto Scaling]
        EC2Act[EC2 Actions]
        LambdaAct[Lambda Triggers]
    end
    Sources --> Metrics
    Sources --> Logs
    Metrics --> Alarms
    Metrics --> Dash
    Logs --> Insights
    Logs --> Dash
    Alarms --> SNS
    Alarms --> ASG
    Alarms --> EC2Act
    Alarms --> LambdaAct
```

## CloudWatch Metrics

### Standard EC2 Metrics (built-in)
- **CPU Utilization**, **Network In/Out**, **Disk Read/Write**
- Collected at **5-minute** intervals (basic) or **1-minute** (detailed monitoring)

### Custom Metrics `#exam-tip`
- **Memory utilization** and **disk space** are **NOT** default metrics — require **CloudWatch Agent** `#gotcha`
- **High-resolution**: down to **10-second** intervals (or multiples of 60s)
- Push via `PutMetricData` API

### CloudWatch Agent `#exam-tip`
| Agent Type | Metrics | Logs |
|-----------|---------|------|
| **Logs Agent** (old) | No | Yes |
| **Unified Agent** | Yes (CPU, memory, disk, swap) | Yes |

> **Always choose Unified Agent** on the exam — it does both metrics AND logs

## CloudWatch Alarms

### Alarm States
| State | Meaning |
|-------|---------|
| **OK** | Metric within threshold |
| **ALARM** | Metric breached threshold |
| **INSUFFICIENT_DATA** | Not enough data to evaluate |

### Alarm Actions `#exam-tip`
- **Stop/Terminate** EC2 — save costs on unused instances
- **Reboot** EC2 — for instance health check failures
- **Recover** EC2 — for system health check failures (moves to new hardware)
- **Auto Scaling** — scale in/out based on metrics
- **SNS Notification** — alert teams

### Composite Alarms `#exam-tip`
- Combine multiple alarms with **AND/OR** conditions
- Reduces **alarm noise** — only trigger when multiple conditions met
- Example: trigger only if CPU high AND memory high simultaneously

### Configuration
- **Period** — evaluation window in seconds
- **Evaluation Periods** — number of periods to breach before alarm
- **Datapoints to Alarm** — M out of N periods required

## CloudWatch Logs

### Log Hierarchy
- **Log Groups** — logical grouping (per application/service)
- **Log Streams** — individual log sources within a group

### Log Sources
- EC2 instances, Lambda, ECS, Elastic Beanstalk
- VPC Flow Logs, CloudTrail, Route 53 DNS queries

### Retention & Encryption
- Retention: **1 day to 10 years** (or never expire)
- Encrypted by default; optional **KMS encryption**

### Subscription Filters `#exam-tip`
- Stream logs in **real-time** to:
  - **Kinesis Data Streams** / **Kinesis Data Firehose**
  - **AWS Lambda**
  - **OpenSearch Service**
- Use for cross-account log aggregation

## CloudWatch Logs Insights `#exam-tip`

- **SQL-like query language** for analyzing log data
- Query across **multiple log groups** and **multiple accounts**
- Save queries; add results to **Dashboards**
- Designed for **historical analysis**, NOT real-time `#gotcha`
- For real-time → use **Kinesis** or **Lambda**

## Metric Filters `#exam-tip`

- Extract metrics from log data using filter patterns
- Example: count `ERROR` occurrences in logs → create alarm
- CloudTrail logs → metric filter → alarm on specific API calls

## Exam Tips `#exam-tip`

- CloudWatch = **performance monitoring** (metrics, logs, alarms)
- **Memory/disk** metrics require **CloudWatch Unified Agent**
- **Composite Alarms** = reduce noise with AND/OR logic
- **Logs Insights** = historical log analysis (not real-time)
- **Subscription Filters** = real-time log streaming to Kinesis/Lambda/OpenSearch
- **Metric Filters** = extract custom metrics from log patterns
- **Reboot action** for instance health check; **Recover** for system health check
- High-resolution custom metrics = **10-second** minimum

## Gotchas `#gotcha`

- EC2 **memory and disk space** are NOT default metrics — most common exam trap
- Logs Insights is for **historical** queries, not real-time processing
- CloudWatch Logs Agent (old) does **not** collect metrics — use Unified Agent
- Default EC2 monitoring is 5-min intervals; enable **detailed monitoring** for 1-min
- Cross-account log aggregation requires subscription filters + destination setup

## Related Topics
- [AWS CloudTrail](./aws-cloudtrail.md) - API auditing (feeds into CloudWatch)
- [Amazon SNS](../integration/amazon-sns.md) - Alarm notifications
- [AWS Lambda](../compute/aws-lambda.md) - Automated responses to alarms
