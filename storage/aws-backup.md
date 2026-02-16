# AWS Backup

**Tags:** `#core` `#exam-tip`

Fully managed, centralized **backup service** for automating and governing backups across AWS services and accounts. Supports cross-region, cross-account backups for disaster recovery and compliance.

## Supported Services `#exam-tip`

| Category | Services |
|---|---|
| **Compute** | EC2, EBS |
| **Storage** | S3, EFS, Storage Gateway (Volume Gateway) |
| **Databases** | RDS (all engines), Aurora, DynamoDB, DocumentDB, Neptune |
| **File Systems** | FSx (Lustre & Windows File Server) |

## Key Features

- **Centralized management** — single place for all backup policies across services/accounts
- **Cross-Region backup** — replicate backups to another region for DR
- **Cross-Account backup** — backup to a different AWS account for isolation
- **Tag-based policies** — automatically backup resources by tag
- **PITR** (Point-In-Time Recovery) — restore to a specific timestamp (for supported services)
- **On-demand + scheduled backups** — flexible backup triggers

## Backup Plan Components

| Component | Options |
|---|---|
| **Frequency** | Every 12 hours, daily, weekly, monthly, cron expression |
| **Backup Window** | Specific time window for backups |
| **Cold Storage Transition** | Auto-move older backups to cold storage (days/weeks/months/years) |
| **Retention Period** | Days to years, or "always" |

## Backup Vaults & Vault Lock `#exam-tip`

- **Backup Vaults** — secure storage for backups with fine-grained access control
- **Vault Lock** — enforces **WORM** (Write Once Read Many) policy
  - **Even root user cannot delete** locked backups
  - Prevents modification of retention settings
  - Protects against accidental or malicious deletion
  - Critical for **compliance** (financial, healthcare, regulatory)

## Compliance & Disaster Recovery

- **Data residency** — specify regions for backup storage to meet regulations
- **Multi-account management** — centralized control via AWS Organizations
- **DR strategy** — cross-region + cross-account backups ensure availability during regional outage

## Exam Tips `#exam-tip`

- **AWS Backup = centralized backup management** — one service for all backup needs
- **Vault Lock = WORM** — even root cannot delete; key for compliance questions
- **Cross-Region + Cross-Account** = disaster recovery best practice
- **Tag-based policies** = automatic backup by resource tags
- **PITR** available for RDS, DynamoDB, and other supported services
- Know the **supported services list** — common exam question

## Gotchas `#gotcha`

- **Vault Lock is irreversible** once in compliance mode — cannot be removed
- Not all services support **PITR** — check per-service capabilities
- **Cold storage transition** is time-based, not access-based
- Cross-account backup requires **AWS Organizations** setup
- Backup plans apply to **tagged resources** — untagged resources may be missed
- **Retention periods** are enforced — cannot shorten after Vault Lock

## Related Topics

- [Amazon S3](./amazon-s3.md) — Object storage
- [Amazon RDS](../databases/amazon-rds.md) — Relational databases
- [Amazon DynamoDB](../databases/amazon-dynamodb.md) — NoSQL database
