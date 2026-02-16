# AWS Secrets Manager

**Tags:** `#core` `#exam-tip`

**AWS Secrets Manager** securely stores, manages, and **automatically rotates** secrets like database credentials, API keys, and tokens. Secrets are encrypted with **AWS KMS** and accessed via API/SDK.

## Key Features

- **Automatic rotation** via **AWS Lambda** at configurable intervals
- **Native RDS integration** — MySQL, PostgreSQL, Aurora credential management
- **KMS encryption** — all secrets encrypted at rest by default
- **Multi-Region replication** — read replicas synced across Regions
- **Versioning** — track secret versions (AWSCURRENT, AWSPREVIOUS)
- **Fine-grained IAM** access control + **CloudTrail** auditing

## Automatic Rotation `#exam-tip`

```mermaid
graph LR
    SM["Secrets Manager"] -->|Triggers| Lambda["Lambda Function"]
    Lambda -->|Updates| RDS["RDS Database"]
    Lambda -->|Stores new secret| SM
    App["Application"] -->|GetSecretValue| SM
```

- Lambda function handles: **create → set → test → finish** rotation steps
- Rotation schedules: every N days (e.g., every 30 days)
- **No application downtime** — uses versioning during rotation

## Multi-Region Support

- **Read replicas** kept in sync with primary secret
- On failure: promote replica to **standalone secret**
- Use cases: multi-Region apps, disaster recovery

## Secrets Manager vs Parameter Store `#exam-tip`

| Feature | **Secrets Manager** | **Systems Manager Parameter Store** |
|---------|-------------------|-----------------------------------|
| **Primary Use** | Secrets (passwords, API keys, credentials) | Config data + some secrets |
| **Auto Rotation** | **Yes** (Lambda-based) | **No** (manual only) |
| **Encryption** | **Always** encrypted (KMS) | Optional (plaintext or KMS) |
| **RDS Integration** | **Native** | None |
| **Multi-Region** | **Yes** (read replicas) | **No** (regional only) |
| **Cost** | $0.40/secret/month + API calls | **Free tier** (standard); $0.05/advanced |
| **Max Size** | 64 KB | 4 KB (standard) / 8 KB (advanced) |
| **Versioning** | Built-in | Built-in (labels) |
| **Use When** | Need rotation, RDS creds, cross-Region | Config data, non-sensitive values, cost-sensitive |

> **Exam pattern**: "Automatic rotation of database credentials" → **Secrets Manager**. "Store application config values" → **Parameter Store**.

## Common Access Pattern

```python
import boto3

client = boto3.client('secretsmanager')
response = client.get_secret_value(SecretId='prod/database/credentials')
secret = json.loads(response['SecretString'])
# Use secret['username'], secret['password']
```

## Exam Tips `#exam-tip`

- **"Automatic rotation"** of any secret → Secrets Manager (not Parameter Store)
- **"RDS credentials management"** → Secrets Manager has native integration
- **Secrets Manager + Lambda** = automatic rotation pattern
- **Multi-Region secrets** for disaster recovery and global apps
- **Cost**: $0.40/secret/month — Parameter Store free tier is cheaper for non-sensitive config
- **Cross-account access** via resource-based policies
- **CloudFormation dynamic references** can pull secrets at deploy time

## Gotchas `#gotcha`

- **Cost adds up** — $0.40/secret/month vs Parameter Store free tier
- Rotation Lambda needs **network access** to the database (VPC configuration)
- **Cannot rotate** secrets for services without Lambda integration out of the box
- Deleting a secret has a **7–30 day recovery window** (default 30 days)
- **Parameter Store** can also encrypt with KMS — but has NO auto-rotation
- Multi-Region replication is **eventually consistent**

## Related Topics

- [AWS KMS](./aws-kms.md) — Encryption of secrets
- [AWS IAM](./aws-iam.md) — Access control for secrets
- [AWS Systems Manager](../management/aws-systems-manager.md) — Parameter Store alternative
