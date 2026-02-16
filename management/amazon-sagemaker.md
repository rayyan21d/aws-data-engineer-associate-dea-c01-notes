# Amazon SageMaker

**Tags:** `#core` `#exam-tip`

**Amazon SageMaker** is a fully managed ML service to build, train, and deploy machine learning models at scale. Provides end-to-end ML workflow tools from data preparation to production inference.

## SageMaker Components `#exam-tip`

| Component | Purpose | Key Detail |
|-----------|---------|------------|
| **Studio** | ML IDE (web-based) | Collaborative environment, needs IAM execution role |
| **Data Wrangler** | Data preprocessing | Visual interface, import from S3/Redshift |
| **Canvas** | No-code ML | Build models without writing code |
| **Feature Store** | Feature management | Centralized, versioned, batch + real-time |
| **Experiments** | Experiment tracking | Compare model iterations |
| **Model Monitor** | Production monitoring | Detect data/concept drift |
| **Debugger** | Training debugging | Detect overfitting/underfitting |
| **Lineage Tracking** | Model governance | Full artifact dependency graph |

## SageMaker Canvas (No-Code ML) `#exam-tip`

| Model Type | Use Case | Example |
|-----------|----------|---------|
| **Regression** | Numeric prediction | House prices |
| **Binary Classification** | Two categories | Customer churn (yes/no) |
| **Multi-Class Classification** | Multiple categories | Loan status |
| **Time Series Forecasting** | Predict over time | Sales forecast |
| **Image Classification** | Label images | Product categorization |
| **Text Classification** | Classify text | Sentiment analysis |

## SageMaker Lineage Tracking `#exam-tip`

- Tracks **full ML artifact lineage**: datasets, algorithms, parameters, training jobs
- **Lineage Graph** — visual representation of dependencies
- Essential for **model governance**, **auditability**, **reproducibility**
- Captures every change and version in model development lifecycle

## SageMaker Feature Store `#exam-tip`

- **Centralized** feature repository for ML models
- Supports **batch** (training) and **real-time** (inference) features
- **Versioning** — track feature changes across model versions
- Ensures **feature consistency** between training and inference `#gotcha`
- Shared across teams and projects

## SageMaker Data Wrangler

- **Visual interface** for data import, cleaning, transformation
- Import from **S3, Redshift, Athena**, and other sources
- **300+ built-in transformations**
- Export processed data to S3, Feature Store, or SageMaker pipelines

## SageMaker Model Monitor

- Monitors deployed models for **data drift** and **concept drift**
- Detects degradation in model quality over time
- Alerts when model performance drops below threshold
- Supports **baseline constraints** for automated comparison

## SageMaker Studio

- **Web-based IDE** for entire ML workflow
- Integrates with Lambda, S3, Glue
- Requires **IAM execution role** for resource access `#exam-tip`
- Collaborative: share notebooks, experiments, models

## ML Workflow on AWS `#exam-tip`

```mermaid
flowchart LR
    A[Data Sources<br/>S3, Redshift, RDS] --> B[Data Wrangler<br/>Clean & Transform]
    B --> C[Feature Store<br/>Store Features]
    C --> D[Training<br/>Built-in/Custom Algos]
    D --> E[Experiments<br/>Track & Compare]
    E --> F[Deploy<br/>Endpoints]
    F --> G[Model Monitor<br/>Detect Drift]
    D --> H[Lineage Tracking<br/>Governance]
```

## Exam Tips `#exam-tip`

- **Canvas** = no-code ML (for non-technical users)
- **Data Wrangler** = visual data prep (like Glue DataBrew but for ML)
- **Feature Store** = centralized features for training + inference consistency
- **Lineage Tracking** = model governance and audit trail
- **Model Monitor** = detect drift in production models
- **Experiments** = compare multiple model versions (not lineage)
- **Debugger** = training issues (overfitting), not production monitoring
- SageMaker Studio requires **IAM execution role**

## Gotchas `#gotcha`

- **Lineage Tracking** ≠ **Experiments** — lineage is artifact dependencies; experiments is iteration comparison
- **Model Monitor** is for production only — not during training (use Debugger)
- **Feature Store** must be used for both training AND inference to avoid **training-serving skew**
- Canvas is **no-code** but limited compared to Studio for advanced use cases
- SageMaker is **not serverless** for training — you provision instances

## Related Topics
- [Amazon S3](../storage/amazon-s3.md) - ML data storage
- [AWS Glue](../analytics/aws-glue.md) - ETL and data preparation
- [Amazon Athena](../analytics/amazon-athena.md) - Query data for ML features
