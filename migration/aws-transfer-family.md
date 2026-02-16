# AWS Transfer Family

**Tags:** `#core` `#exam-tip`

Fully managed service for secure **file transfers** into/out of **Amazon S3** and **Amazon EFS** using standard file transfer protocols. Replaces self-managed SFTP/FTP servers.

## Supported Protocols `#exam-tip`

| Protocol | Security | Use Case |
|---|---|---|
| **SFTP** | SSH encryption | **Most common** — secure file transfer |
| **FTPS** | SSL/TLS encryption | Legacy systems with SSL |
| **FTP** | **Unencrypted** | Internal/legacy only (not recommended) |
| **AS2** | EDI over HTTP/S | B2B data exchange |

## Architecture

```mermaid
graph LR
    Users[External Users<br/>SFTP/FTPS/FTP] --> TF[AWS Transfer Family<br/>Managed Endpoint]
    TF --> S3[Amazon S3]
    TF --> EFS[Amazon EFS]
    TF --> CW[CloudWatch<br/>Monitoring]
    TF --> CT[CloudTrail<br/>Auditing]
```

## Key Features

| Feature | Details |
|---|---|
| **Managed infrastructure** | No servers to manage — fully managed by AWS |
| **High availability** | **Multi-AZ** deployment |
| **Storage integration** | Amazon S3 and Amazon EFS |
| **Scaling** | Automatic — handles large user/transfer volumes |
| **Pricing** | Per endpoint-hour + data transferred (GB) |

## Authentication Options `#exam-tip`

| Method | Details |
|---|---|
| **Service-managed** | Store credentials in Transfer Family |
| **Microsoft AD** | Active Directory integration |
| **LDAP** | Lightweight Directory Access Protocol |
| **Amazon Cognito** | Managed user pools |
| **Okta** | SSO provider integration |
| **Custom IdP** | Lambda-backed custom identity provider |

## Monitoring
- **CloudWatch**: Metrics and alarms
- **CloudTrail**: Audit transfer activities

## When to Use Transfer Family `#exam-tip`

| Scenario | Use Transfer Family? |
|---|---|
| Replace self-managed SFTP server | **Yes** |
| Partners upload files via SFTP to S3 | **Yes** |
| Legacy FTP integration with AWS | **Yes** |
| B2B EDI file exchange | **Yes** (AS2) |
| Large-scale file migration | No — use **DataSync** |
| Database migration | No — use **DMS** |
| Real-time streaming | No — use **Kinesis** |

## Exam Tips `#exam-tip`

- **"SFTP"** or **"FTP to S3"** → **AWS Transfer Family**
- **"Replace FTP server"** → Transfer Family
- **"File transfer protocols"** → Transfer Family (SFTP, FTPS, FTP, AS2)
- Supports **existing authentication** systems (AD, LDAP, Cognito, Okta)
- Multi-AZ for **high availability**
- Pay per **endpoint-hour** and data transferred

## Gotchas `#gotcha`

- **Not for bulk migration** — use DataSync for large-scale file transfers
- **FTP is unencrypted** — use SFTP or FTPS for security
- Costs accrue per **endpoint-hour** even when idle
- **Not for database transfers** — use DMS
- Only targets **S3 and EFS** (not Redshift, DynamoDB, etc.)

## Related Topics
- [Amazon S3](../storage/amazon-s3.md) - File storage destination
- [Amazon EFS](../storage/amazon-efs.md) - File system destination
