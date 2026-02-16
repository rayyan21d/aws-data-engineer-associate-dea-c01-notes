# AWS Well-Architected Tool

**Tags:** `#core` `#exam-tip`

**AWS Well-Architected Tool** is a free service that evaluates your workloads against AWS's **Well-Architected Framework** — six pillars of best practices. Provides actionable recommendations and improvement plans.

## Six Pillars `#exam-tip`

| Pillar | Focus Area |
|--------|-----------|
| **Operational Excellence** | Automate operations, respond to events, learn from failures |
| **Security** | Protect data, systems, assets; least privilege |
| **Reliability** | Recover from failures, meet demand, mitigate disruptions |
| **Performance Efficiency** | Use resources efficiently, right-size |
| **Cost Optimization** | Eliminate waste, optimize spending |
| **Sustainability** | Minimize environmental impact |

## How It Works

1. **Select workload** in your AWS environment
2. **Answer questions** across the six pillars
3. **Review assessment** against best practices
4. **Receive report** with recommendations, videos, documentation
5. **Track progress** via interactive dashboard

## Key Outputs

| Output | Description |
|--------|-------------|
| **Improvement Plan** | Prioritized list of actions |
| **Dashboard** | Visual overview of strengths/weaknesses |
| **Reports** | Downloadable PDF with findings |
| **Milestones** | Snapshots to track progress over time |

## Best Practice Highlights `#exam-tip`

- **High-security data** → private VPC, no internet access, VPN/Direct Connect only
- **Least privilege** → minimal IAM permissions
- **Data encryption** → at rest + in transit
- **Multi-AZ** for reliability
- **Auto Scaling** for performance efficiency

## Well-Architected Tool vs Config `#exam-tip`

| Aspect | **Well-Architected Tool** | **AWS Config** |
|--------|--------------------------|----------------|
| **Focus** | Architectural best practices | Resource configuration compliance |
| **Method** | Questionnaire-based review | Automated rule evaluation |
| **Scope** | Holistic workload assessment | Individual resource configs |
| **Output** | Recommendations + reports | Compliance status + remediation |

## Exam Tips `#exam-tip`

- Well-Architected Tool = **architectural review** (not resource-level compliance)
- **Free** service — no cost to use
- Know the **six pillars** by name
- If question asks about **best practice review** or **architecture assessment** → Well-Architected Tool
- If question asks about **resource compliance** → AWS Config (not this tool)
- Supports **custom lenses** for industry-specific frameworks

## Gotchas `#gotcha`

- Does NOT auto-remediate — provides recommendations only
- Manual process (questionnaire) — not automated scanning like Config
- Assesses **architecture design**, not runtime resource configurations
- Different from **Trusted Advisor** (which gives automated account-level checks)

## Related Topics
- [AWS CloudFormation](./aws-cloudformation.md) - Implement IaC best practices
- [Amazon CloudWatch](./amazon-cloudwatch.md) - Operational excellence monitoring
