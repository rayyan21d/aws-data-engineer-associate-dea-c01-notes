# Amazon Macie

**Tags:** `#core` `#exam-tip`

**Amazon Macie** is a fully managed data security service that uses **machine learning** and **pattern matching** to discover, classify, and protect **sensitive data** in **Amazon S3**.

## Key Features

- **Automatic PII detection** — names, addresses, credit card numbers, SSNs, etc.
- **Continuous S3 monitoring** — evaluates bucket policies, encryption, and access
- **Custom data identifiers** — define regex patterns for organization-specific data types
- **Data discovery jobs** — targeted scans of specific S3 buckets
- **Integration with AWS Security Hub** — centralized findings management
- **EventBridge integration** — automate remediation workflows

## How It Works

```mermaid
graph LR
    S3["S3 Buckets"] --> Macie["Amazon Macie"]
    Macie -->|Findings| SH["Security Hub"]
    Macie -->|Events| EB["EventBridge"]
    EB --> Lambda["Lambda<br/>(auto-remediate)"]
    EB --> SNS["SNS<br/>(notifications)"]
```

1. Macie **inventories** all S3 buckets in the account
2. Evaluates **security posture** (encryption, public access, sharing)
3. Runs **data discovery jobs** to scan objects for sensitive data
4. Generates **findings** classified by severity

## Sensitive Data Types Detected

| Category | Examples |
|----------|---------|
| **PII** | Names, addresses, phone numbers, passport numbers |
| **Financial** | Credit card numbers, bank account numbers |
| **Credentials** | AWS secret keys, private keys, tokens |
| **Health** | Medical record numbers (HIPAA-related) |
| **Custom** | Organization-specific patterns via regex |

## Finding Types

| Finding | Description |
|---------|------------|
| **Policy findings** | Bucket-level issues (public access, no encryption, shared externally) |
| **Sensitive data findings** | Specific sensitive data types found in S3 objects |

## Use Cases

- **Regulatory compliance** — GDPR, HIPAA, PCI DSS data discovery
- **Risk mitigation** — detect misconfigured S3 buckets (public, unencrypted)
- **Audit and reporting** — detailed findings for compliance audits
- **Data governance** — understand where sensitive data lives in your data lake
- **Automated remediation** — EventBridge → Lambda to fix issues automatically

## Multi-Account Support

- **Delegated administrator** in AWS Organizations
- Centrally manage Macie across all member accounts
- Aggregate findings in a single account

## Exam Tips `#exam-tip`

- **"Discover sensitive data in S3"** or **"detect PII"** → Amazon Macie
- **S3 only** — Macie works exclusively with Amazon S3
- **Machine learning + pattern matching** — two detection methods
- **Integrates with Security Hub** for centralized findings
- **EventBridge** for automated response to findings
- Use **custom data identifiers** for organization-specific sensitive data
- **Multi-account** via AWS Organizations delegated admin
- Macie is part of **Domain 4: Data Security and Governance** (18% of exam)

## Gotchas `#gotcha`

- Macie **only works with S3** — cannot scan EBS, RDS, DynamoDB, etc.
- **Cost based on** number of S3 buckets evaluated + volume of data scanned
- **Not real-time** — discovery jobs run on schedule, not on every object upload
- Custom data identifiers use **regex** — need to define your own patterns
- Must be **enabled per Region** — not automatically global

## Related Topics

- [Amazon S3](../storage/amazon-s3.md) — Primary data source for Macie
- [AWS IAM](./aws-iam.md) — Access control for Macie
- [AWS Lake Formation](../analytics/aws-lake-formation.md) — Data lake governance
