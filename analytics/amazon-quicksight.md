# Amazon QuickSight

**Tags:** `#core` `#exam-tip`

Fully managed, serverless **business intelligence (BI)** service. Create interactive dashboards, perform ad-hoc analysis, and embed analytics in applications. Powered by the **SPICE** in-memory engine for fast visualizations.

## Architecture `#core`

```mermaid
graph LR
    Sources[Data Sources<br/>Athena, Redshift, S3, RDS] --> SPICE[SPICE Engine<br/>In-Memory Cache]
    SPICE --> Dashboards[Interactive Dashboards]
    Sources --> DirectQuery[Direct Query Mode]
    DirectQuery --> Dashboards
```

## Data Sources

| Source Type | Examples |
|-------------|---------|
| **AWS services** | Athena, Redshift, RDS, S3, Aurora |
| **Databases** | PostgreSQL, MySQL, SQL Server, Snowflake |
| **Files** | CSV, Excel, TSV |
| **SaaS** | Salesforce, Jira, etc. |

> **Not supported:** Amazon Kinesis Data Streams — QuickSight cannot read from KDS directly `#gotcha`

## SPICE Engine `#exam-tip`

- **S**uper-fast, **P**arallel, **I**n-memory **C**alculation **E**ngine
- Caches data in optimized in-memory format
- Fast queries without hitting source database
- **Scheduled refreshes** (hourly) for near real-time data
- **Direct Query** mode available for true real-time (with performance trade-off)

| Mode | Latency | Cost | Best For |
|------|---------|------|----------|
| **SPICE** | Fastest | SPICE capacity fee | Dashboards, reports |
| **Direct Query** | Depends on source | Source query costs | Real-time needs |

## Key Features

### ML-Powered Insights
- **Auto-Narratives** — NLG-generated text summaries of visualizations
- **Anomaly Detection** — ML-powered unusual pattern identification
- **Forecasting** — predictive trends from historical data

### Row-Level Security (RLS) `#exam-tip`
- Restrict data visibility at **row level** per user/group
- Users only see data they're authorized to view
- Configured via dataset rules (user/group → filter conditions)

### Dashboards & Sharing
- **Interactive dashboards** — filters, drill-downs, parameters
- **Embedding** — embed in apps, portals, websites
- **Mobile support** — access on any device
- **Ad-hoc analysis** — free-form data exploration
- Visualizations: bar, line, pie, heatmap, geospatial, pivot tables

## Security & Access

| Feature | Details |
|---------|---------|
| **IAM integration** | User/role-based access control |
| **Active Directory** | Enterprise Edition federation |
| **Row-Level Security** | Data filtering per user/group |
| **Encryption** | At rest and in transit |
| **VPC connectivity** | Private data source access |

## Use Cases

- **Sales & marketing analytics** — campaign performance, customer insights
- **Operational dashboards** — real-time operational metrics
- **Financial reporting** — budgets, revenue, expense tracking
- **Embedded analytics** — BI inside customer-facing applications
- **Executive dashboards** — KPIs and high-level metrics

## Exam Tips `#exam-tip`

- **SPICE** = in-memory cache engine (know the acronym)
- SPICE **scheduled refreshes** = near real-time (hourly), not true real-time
- **Direct Query** = real-time but slower than SPICE
- **Row-Level Security (RLS)** = restrict data by user/group
- QuickSight **cannot** read from Kinesis Data Streams
- **ML insights** (anomaly detection, forecasting, auto-narratives) are built-in
- **Embedding** dashboards in apps is a key feature
- QuickSight is **serverless** — no infrastructure to manage

## Gotchas `#gotcha`

- **No Kinesis Data Streams** as data source — use Athena on S3 or Redshift instead
- SPICE has **capacity limits** — must purchase SPICE capacity
- SPICE refresh is **not real-time** — hourly schedule at best
- Direct Query performance depends on **source database** performance
- RLS configured per **dataset**, not per dashboard
- Enterprise Edition required for Active Directory integration

## Related Topics
- [Amazon Athena](./amazon-athena.md) - Query S3 data with SQL
- [Amazon Redshift](../databases/amazon-redshift.md) - Data warehouse
- [Amazon S3](../storage/amazon-s3.md) - Object storage
