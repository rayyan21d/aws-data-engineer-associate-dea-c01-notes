# AWS Lake Formation

**Tags:** `#core` `#exam-tip`

Managed service to **build, secure, and manage data lakes** on Amazon S3. Provides **centralized governance** with fine-grained access control (column, row, cell-level) on top of the **AWS Glue Data Catalog**.

## Architecture `#core`

```mermaid
graph TD
    LF[Lake Formation] --> GlueCatalog[Glue Data Catalog<br/>Metadata]
    LF --> S3[Amazon S3<br/>Data Storage]
    LF --> Permissions[Fine-Grained Permissions<br/>Column / Row / Cell]
    Athena[Athena] --> LF
    Redshift[Redshift Spectrum] --> LF
    EMR[EMR] --> LF
    Glue[Glue ETL] --> LF
```

- Built **on top of** Glue Data Catalog
- Centralizes permissions across Athena, Redshift Spectrum, EMR, Glue
- Replaces complex S3 bucket policies + IAM policies with **unified model**

## Fine-Grained Access Control `#exam-tip`

| Level | Description | Example |
|-------|-------------|---------|
| **Column-level** | Restrict access to specific columns | Hide PII columns from analysts |
| **Row-level** | Filter rows via data filters | Regional data access by team |
| **Cell-level** | Combine column + row restrictions | Most granular — specific cell values |

- Defined in Lake Formation (not IAM or S3 policies)
- Applied consistently across **all integrated services**
- Uses **data filters** for row/cell restrictions

## Data Lake Administrator Role

- **Registers S3 locations** as data lake storage
- **Manages Data Catalog** — databases, tables
- **Grants/revokes permissions** for users and roles
- **Runs workflows** for ingestion and transformation
- **Views CloudTrail logs** for audit compliance

## Data Sharing `#exam-tip`

- Share datasets across **AWS accounts** and **AWS Organizations**
- Support for **external federated identities**
- Controlled via **IAM principals** + **data filters**
- Restrict shared data at column/row level
- Enables secure cross-account analytics

## Integration with Glue Data Catalog

- Lake Formation **extends** Glue Data Catalog with security policies
- Permissions on **catalog objects**: tables, columns, partitions
- **Metadata governance** aligns with access control policies
- Lake Formation permissions + traditional IAM = **hybrid access model**

## Data Import Blueprints

- Pre-built templates to import from databases:
  - **MySQL, PostgreSQL, SQL Server, MariaDB, Oracle**
  - Sources: Amazon RDS, EC2, on-premises
- Simplifies initial data lake population

## Governed Tables (Deprecated Jan 2025)

- Enforced **ACID transactions** on S3 data
- **Deprecated** — migrate to alternative solutions (e.g., Apache Iceberg via Athena)
- Lake Formation continues to provide column/row/cell security `#gotcha`

## Security & Compliance

- **Encryption at rest and in transit**
- **IAM integration** for identity management
- **CloudTrail** for audit logging
- Compliance: **GDPR, HIPAA, SOC 2**
- Hybrid access: Lake Formation permissions + IAM policies

## Exam Tips `#exam-tip`

- **Fine-grained access** (column/row/cell) is the #1 Lake Formation feature on the exam
- Lake Formation **centralizes** permissions — replaces managing S3 + IAM + Glue policies separately
- **Cross-account sharing** uses Lake Formation (not S3 bucket policies)
- Lake Formation sits **on top of** Glue Data Catalog — not a replacement
- **Data filters** enable row-level and cell-level security
- **Blueprints** simplify importing from relational databases into S3
- Know the **Data Lake Administrator** role responsibilities

## Gotchas `#gotcha`

- Lake Formation permissions **don't replace** S3 bucket policies for direct S3 access
- **Governed Tables deprecated** (Jan 2025) — don't select this in exam answers
- Must **register S3 locations** before Lake Formation can manage them
- Hybrid access model can be confusing — Lake Formation + IAM policies both apply
- Lake Formation ≠ Glue Data Catalog (Lake Formation adds governance layer on top)

## Related Topics
- [AWS Glue](./aws-glue.md) - ETL and Data Catalog
- [Amazon S3](../storage/amazon-s3.md) - Data lake storage
- [AWS IAM](../security/aws-iam.md) - Identity and access management
