# Amazon Managed Grafana

**Tags:** `#core` `#exam-tip`

**Amazon Managed Grafana** is a fully managed service for visualizing and analyzing metrics/logs from AWS and external data sources. Based on open-source **Grafana** with automatic scaling, security, and AWS integration.

## Key Features

| Feature | Details |
|---------|---------|
| **Managed Service** | Fully managed, auto-scaling, patched by AWS |
| **Authentication** | **IAM Identity Center** (SSO) or **SAML** |
| **Encryption** | In transit + at rest; optional **KMS** for keys |
| **Dashboards** | Customizable, interactive, sharable |
| **Alerts** | Custom query-based alerts → SNS, email, etc. |
| **Pricing** | Based on active users + data ingested + dashboards |

## AWS Data Sources `#exam-tip`

| Data Source | Use Case |
|------------|----------|
| **CloudWatch** | AWS resource metrics and logs |
| **OpenSearch** | Log analytics and search |
| **Timestream** | IoT and operational time-series data |
| **Athena** | SQL queries on S3 data |
| **Redshift** | Data warehouse analytics |
| **X-Ray** | Distributed application tracing |
| **Prometheus (AMP)** | Container/Kubernetes metrics |

## External Integrations

- **Cloud**: GitHub, Google Cloud, Azure Monitor
- **Databases**: MySQL, PostgreSQL, Redis
- **Observability**: OpenTelemetry, JSON, Prometheus
- Supports **50+ data source plugins**

## Use Cases

- **Infrastructure Monitoring** — AWS resource health and performance dashboards
- **Security Monitoring** — combine CloudTrail, GuardDuty, Config data
- **Application Monitoring** — X-Ray traces + CloudWatch metrics
- **Log Analysis** — OpenSearch + CloudWatch Logs visualization

## Grafana vs CloudWatch Dashboards `#exam-tip`

| Aspect | **Managed Grafana** | **CloudWatch Dashboards** |
|--------|-------------------|-------------------------|
| **Data Sources** | 50+ (AWS + external) | CloudWatch only |
| **Best For** | Multi-source unified view | AWS-native monitoring |
| **Authentication** | IAM Identity Center / SAML | IAM |
| **Cost** | Per active user | Per dashboard per month |

## Exam Tips `#exam-tip`

- Grafana = **multi-source visualization** (not just AWS)
- Choose Grafana when question mentions **multiple data sources** or **open-source dashboards**
- Integrates with **Amazon Managed Service for Prometheus (AMP)** for container monitoring
- Uses **IAM Identity Center** (SSO) for user management — not IAM users directly
- If question is AWS-only metrics → CloudWatch Dashboards may suffice

## Gotchas `#gotcha`

- Not a monitoring tool itself — it **visualizes** data from other sources
- Pricing per **active user**, not per resource — can be costly for large teams
- Requires IAM Identity Center or SAML — cannot use basic IAM user/password

## Related Topics
- [Amazon CloudWatch](./amazon-cloudwatch.md) - Primary AWS monitoring + data source
- [Amazon OpenSearch](../analytics/amazon-opensearch.md) - Log analytics data source
