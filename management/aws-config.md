# AWS Config

**Tags:** `#core` `#exam-tip`

**AWS Config** records and evaluates AWS resource configurations over time. Answers: *"What did my resource look like at time X?"* and *"Is my resource compliant with policy Y?"*

## Core Concepts

- **Configuration Recorder** — captures resource configs and changes
- **Configuration Items** — point-in-time snapshot of a resource's configuration
- **Configuration History** — timeline of configuration items for a resource
- **Per-region service** — must enable in each region; supports **cross-region/account aggregation** `#exam-tip`

## Key Features

| Feature | Description |
|---------|-------------|
| **Resource History** | Track how resource configs change over time |
| **Compliance Evaluation** | Assess resources against rules |
| **Managed Rules** | 75+ pre-built rules (AWS-managed) |
| **Custom Rules** | Lambda-backed rules for custom logic |
| **Change Notifications** | SNS alerts on config changes |
| **Data Storage** | Config data → S3; query with **Athena** |
| **Aggregation** | Centralize across regions and accounts |

## Config Rules `#exam-tip`

### Evaluation Triggers
- **Configuration change** — evaluate when resource changes
- **Periodic** — evaluate on schedule (daily, hourly, etc.)

### Rule Types
| Type | Description | Example |
|------|-------------|---------|
| **AWS Managed** | Pre-built by AWS | `s3-bucket-versioning-enabled` |
| **Custom (Lambda)** | Your logic in Lambda | Check EC2 instance type = `t2.micro` |

### Remediations `#exam-tip`
- Automate fixes via **SSM Automation Documents** or **Lambda**
- Set **remediation retries** if first attempt fails
- **Config does NOT prevent actions** — it evaluates compliance after the fact `#gotcha`

## CloudWatch vs CloudTrail vs Config `#exam-tip`

| Aspect | **CloudWatch** | **CloudTrail** | **Config** |
|--------|---------------|----------------|------------|
| **Question** | "How is it performing?" | "Who did what?" | "What changed?" |
| **Focus** | Metrics, logs, alarms | API call logging | Resource configuration |
| **Default** | Always on | Always on | Must enable |
| **Retention** | Configurable (1d–10y) | 90d Console / 7y S3 | Up to 7 years |
| **Storage** | CloudWatch / S3 | S3 / CloudWatch Logs | S3 (query with Athena) |
| **Rules** | Alarms, metric filters | No rules (logging only) | Managed + custom rules |
| **Remediation** | Lambda, Auto Scaling | EventBridge triggers | SSM Automation, Lambda |
| **Use Case** | Performance monitoring | Security auditing | Compliance tracking |

### Scenario Example `#exam-tip`
> **"Can my EC2 security groups allow SSH on port 22?"**
> - **CloudWatch** — monitors performance of the instance
> - **CloudTrail** — logs who changed the security group rule
> - **Config** — evaluates whether the SG rule is compliant + tracks config history

## Pricing

- **$0.003** per configuration item recorded per region
- **$0.001** per config rule evaluation per region
- **No free tier** `#gotcha`

## Exam Tips `#exam-tip`

- Config = **"what changed and is it compliant?"**
- Config **does NOT prevent** non-compliant changes — it only evaluates `#gotcha`
- Use **Config + SSM Automation** for auto-remediation
- **Config Aggregator** for multi-account, multi-region visibility
- Store config data in S3 → query with **Athena** for historical analysis
- Know the **CloudWatch vs CloudTrail vs Config** comparison table

## Gotchas `#gotcha`

- Config does **not block** non-compliant actions (it's detective, not preventive)
- Must be explicitly enabled (not on by default, unlike CloudWatch/CloudTrail)
- No free tier — costs add up with many resources and rules
- Per-region: you must enable in **every region** you want to monitor

## Related Topics
- [Amazon CloudWatch](./amazon-cloudwatch.md) - Performance monitoring
- [AWS CloudTrail](./aws-cloudtrail.md) - API call auditing
