# AWS Data Exchange

**Tags:** `#core` `#exam-tip`

Managed marketplace for **finding, subscribing to, and using third-party data** in the AWS cloud. Simplifies acquisition of external datasets for analytics, ML, and business intelligence.

## Key Concepts `#core`

- **Data Products**: Datasets published by third-party **providers**
- **Subscribers**: AWS customers who subscribe to data products
- **Providers**: Organizations that publish datasets
- **Revisions**: Updated versions of datasets
- **Assets**: Individual files or API endpoints within a product

## How It Works

```mermaid
graph LR
    Provider[Data Provider] -->|Publishes| Exchange[AWS Data Exchange]
    Exchange -->|Subscribe| Subscriber[Your AWS Account]
    Subscriber --> S3[Amazon S3]
    Subscriber --> Redshift[Amazon Redshift]
    Subscriber --> SageMaker[Amazon SageMaker]
```

1. Browse and subscribe to datasets in the **AWS Data Exchange catalog**
2. Data delivered via **S3**, **API**, or **Amazon Redshift** queries
3. Integrate with analytics and ML workflows

## Data Delivery Methods `#exam-tip`

| Method | Description |
|---|---|
| **S3 Data Access** | Files delivered to your S3 bucket |
| **API** | Query data via REST APIs |
| **Amazon Redshift** | Query shared data directly in Redshift |
| **AWS Lake Formation** | Tagged data shared via Lake Formation |

## Key Features

- **Automatic updates**: Get new data revisions automatically
- **Subscription management**: Subscribe/unsubscribe via console or API
- **Access control**: Fine-grained IAM-based permissions
- **Billing**: Pay data providers through AWS Marketplace
- **Data categories**: Finance, healthcare, weather, geospatial, retail, etc.

## For Data Providers
- No infrastructure to manage for data distribution
- AWS handles delivery, entitlement, and billing
- Reach AWS customer base

## Exam Tips `#exam-tip`

- **"Third-party data"** or **"external datasets"** → **AWS Data Exchange**
- **"Subscribe to data"** → Data Exchange
- Integrates with S3, Redshift, Lake Formation, SageMaker
- **Not for transferring your own data** between services (use DataSync, DMS, etc.)
- Think of it as an **AWS marketplace specifically for data**

## Gotchas `#gotcha`

- **Not a data transfer service** — it's a data marketplace
- Not for migrating databases (use DMS)
- Not for SaaS-to-AWS integration (use AppFlow)
- Costs include **subscription fees** to data providers

## Related Topics
- [Amazon S3](../storage/amazon-s3.md) - Data delivery destination
- [Amazon Redshift](../databases/amazon-redshift.md) - Query shared data
