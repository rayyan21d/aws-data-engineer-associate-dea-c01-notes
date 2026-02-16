# AWS Cost Management

**Tags:** `#core` `#exam-tip`

AWS provides two primary cost management tools: **AWS Budgets** for setting spending thresholds and alerts, and **AWS Cost Explorer** for analyzing and forecasting costs. Together they give full visibility and control over AWS spending.

## AWS Budgets

### Overview
Set custom budgets and receive **alerts when thresholds are exceeded**. Supports tracking usage, costs, reservations, and savings plans.

### Budget Types `#exam-tip`

| Budget Type | Tracks | Example |
|------------|--------|---------|
| **Cost Budget** | Dollar spending | Alert at $1,000/month |
| **Usage Budget** | Resource consumption | Alert at 1,000 EC2 hours |
| **Reservation Budget** | RI utilization/coverage | Alert if RI utilization < 80% |
| **Savings Plans Budget** | Savings plan usage | Track commitment coverage |

### Key Features
- **Filters** — by service, account, tag, region, instance type, AZ, purchase option
- **Notifications** — up to **5 SNS topics per budget** `#exam-tip`
- **Budget Actions** — automate responses (e.g., apply IAM policy to restrict launches)
- **Forecasted alerts** — alert based on projected spend, not just actual

### Pricing
- **2 free budgets** per account
- Additional budgets: **$0.02/day** each (~$0.62/month)

## AWS Cost Explorer

### Overview
Visualize, analyze, and **forecast** AWS costs and usage with custom reports.

### Key Features `#exam-tip`

| Feature | Details |
|---------|---------|
| **Custom Reports** | Filter by service, account, region, resource, tag |
| **Granularity** | Monthly, daily, or hourly |
| **Forecasting** | Predict costs up to **12 months** ahead |
| **Resource-Level** | Drill down to individual resource costs |
| **Savings Plans Recommendations** | Identify optimal commitment plans |
| **RI Recommendations** | Right-size reserved instances |
| **Historical Data** | Up to **12 months** of past data |

### Common Use Cases
- Spot **underutilized resources** (idle EC2, oversized instances)
- Identify **cost trends** and seasonal patterns
- Evaluate **Savings Plans** vs on-demand costs
- **Forecast** next quarter's budget needs

## Budgets vs Cost Explorer `#exam-tip`

| Feature | **AWS Budgets** | **Cost Explorer** |
|---------|----------------|------------------|
| **Primary Purpose** | Set thresholds + alerts | Analyze + visualize costs |
| **Alerting** | Yes (SNS, email) | No (reporting only) |
| **Forecasting** | Yes (budget vs forecast) | Yes (up to 12 months) |
| **Actions** | Yes (automate responses) | No |
| **Granularity** | Monthly | Monthly, daily, hourly |
| **Free Tier** | 2 free budgets | Free to use |
| **Best For** | Proactive cost control | Reactive cost analysis |

> **Exam rule**: "Alert when costs exceed X" → **Budgets**. "Analyze where money is going" → **Cost Explorer** `#exam-tip`

## Cost Optimization Strategies `#exam-tip`

```
Cost Question → Use This Tool
─────────────────────────────────────
"Am I overspending?"        → Budgets (set threshold)
"Where is money going?"     → Cost Explorer (analyze)
"What will I spend next?"   → Cost Explorer (forecast)
"Am I using my RIs?"        → Both (Budgets for alerts, CE for analysis)
"How to reduce spend?"      → Cost Explorer (Savings Plan recommendations)
```

## Exam Tips `#exam-tip`

- **Budgets** = proactive (alerts BEFORE overspend)
- **Cost Explorer** = reactive (analyze AFTER spending)
- Cost Explorer can forecast **12 months** ahead
- Budgets support **automated actions** (apply IAM deny policy, stop instances)
- Cost Explorer is **free**; Budgets give **2 free** then $0.02/day
- **Resource-level** data available in Cost Explorer for granular analysis
- Use **cost allocation tags** with both tools for department/project tracking

## Gotchas `#gotcha`

- Budgets **do not stop spending** automatically unless you configure Budget Actions
- Cost Explorer data has **~24 hour delay** (not real-time)
- Budgets alerts are based on **estimated charges**, may lag actual usage
- Cost Explorer hourly granularity only available for **last 14 days**
- **Savings Plans** recommendations require sufficient historical data

## Related Topics
- [Amazon CloudWatch](./amazon-cloudwatch.md) - Billing alarms (alternative to Budgets)
- [AWS Lambda](../compute/aws-lambda.md) - Automate cost responses
