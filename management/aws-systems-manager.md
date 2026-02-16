# AWS Systems Manager

**Tags:** `#core` `#exam-tip`

**AWS Systems Manager (SSM)** is a suite of tools for managing AWS resources and applications. Key exam focus: **Parameter Store** for secure configuration/secrets management, and **Patch Manager** for automated patching.

## Parameter Store `#exam-tip`

Secure, hierarchical storage for configuration data and secrets.

### Key Features

| Feature | Details |
|---------|---------|
| **Storage** | Strings, string lists, secure strings |
| **Encryption** | Optional KMS encryption for **SecureString** type |
| **Versioning** | Track parameter changes over time |
| **Hierarchy** | Organize with paths: `/app/prod/db-password` |
| **IAM Access Control** | Fine-grained permissions per parameter |
| **EventBridge** | Notifications on parameter changes |
| **CloudFormation** | Use parameters as stack inputs |
| **Free Tier** | Standard parameters free; Advanced $0.05/param/month |

### Parameter Types
| Type | Description | Encrypted? |
|------|-------------|-----------|
| **String** | Plain text value | No |
| **StringList** | Comma-separated values | No |
| **SecureString** | Encrypted with KMS | **Yes** |

### Parameter Policies (Advanced) `#exam-tip`
- **TTL (Expiration)** — auto-expire parameters (force rotation)
- **Notification** — alert before expiration via EventBridge
- **Multiple policies** per parameter
- **Advanced tier only** — Standard tier doesn't support policies

### Parameter Store vs Secrets Manager `#exam-tip`

| Feature | **Parameter Store** | **Secrets Manager** |
|---------|-------------------|-------------------|
| **Cost** | Free (Standard) / $0.05 (Advanced) | **$0.40/secret/month** |
| **Auto Rotation** | No built-in rotation | **Yes** (Lambda-based) |
| **Cross-Account** | No native sharing | Yes |
| **KMS Encryption** | Optional (SecureString) | Always encrypted |
| **Max Size** | 4KB (Std) / 8KB (Adv) | 64KB |
| **CloudFormation** | Yes | Yes |
| **Best For** | Config data + basic secrets | DB credentials with rotation |

> **Exam rule of thumb**: Need **auto-rotation**? → Secrets Manager. Otherwise → Parameter Store (free) `#exam-tip`

## Patch Manager

- Automates OS and application patching for EC2 instances
- Define **patch baselines** — which patches to approve/reject
- Schedule via **maintenance windows**
- Compliance reporting for audit

## Other SSM Capabilities

| Tool | Purpose |
|------|---------|
| **Session Manager** | Secure shell access to EC2 without SSH keys or bastion hosts |
| **Run Command** | Execute scripts/commands across fleet of instances |
| **State Manager** | Define and maintain desired state configuration |
| **Automation** | Runbooks for common operational tasks |
| **Inventory** | Collect metadata about instances and installed software |
| **OpsCenter** | Centralized operational issue tracking |

## Exam Tips `#exam-tip`

- **Parameter Store** = free secure config storage (exam favorite)
- Need **auto-rotation** → **Secrets Manager**; need **free** → **Parameter Store**
- **SecureString** uses KMS encryption — requires KMS permissions
- **Hierarchy paths** enable organized access: `/prod/db/password`
- **SSM Agent** must be installed on EC2 for all SSM features
- **Session Manager** = no SSH/bastion needed (more secure)
- **Patch Manager + Maintenance Windows** for automated compliance

## Gotchas `#gotcha`

- Parameter Store **does not auto-rotate** secrets — manual or custom Lambda needed
- **SSM Agent** required on EC2 instances — not installed by default on all AMIs
- Standard tier = 4KB max size; need larger → Advanced tier
- Advanced parameters cost money ($0.05/param/month)
- Parameter policies (TTL) only available in **Advanced tier**

## Related Topics
- [AWS Secrets Manager](../security/aws-secrets-manager.md) - Auto-rotating secrets
- [Amazon CloudWatch](./amazon-cloudwatch.md) - Monitoring SSM operations
- [AWS CloudFormation](./aws-cloudformation.md) - Parameter Store as stack inputs
