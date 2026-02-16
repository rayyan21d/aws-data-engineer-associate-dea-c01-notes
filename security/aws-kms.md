# AWS KMS

**Tags:** `#core` `#exam-tip`

**AWS Key Management Service (KMS)** is a fully managed service to create, manage, and control **cryptographic keys** for data encryption. It integrates with most AWS services and supports auditing via **CloudTrail**.

## Key Concepts

- **Envelope Encryption** — KMS encrypts a **data key**, which encrypts your data (KMS never exposes plaintext master keys)
- **Plaintext keys never leave KMS** — all crypto operations happen within the service
- Supports **encrypt, decrypt, re-encrypt, generate data keys** via API
- **Regional service** — keys exist in a specific Region `#gotcha`

## KMS Key Types `#exam-tip`

### Symmetric vs Asymmetric

| Feature | **Symmetric (AES-256)** | **Asymmetric (RSA/ECC)** |
|---------|------------------------|------------------------|
| **Keys** | Single key for encrypt + decrypt | Public + private key pair |
| **Access** | Key never leaves KMS | Public key is downloadable |
| **AWS Integration** | Used by **all** AWS service encryption | Limited service integration |
| **Use Case** | Default for most encryption | Cross-platform, digital signatures |

### Key Ownership Types

| Key Type | Managed By | Cost | Rotation | Cross-Account |
|----------|-----------|------|----------|--------------|
| **AWS-Owned** | AWS (e.g., SSE-S3) | **Free** | AWS-managed | No |
| **AWS-Managed** | AWS (e.g., `aws/rds`) | **Free** | Auto yearly | No |
| **Customer-Managed (CMK)** | You | $1/month + API calls | Configurable (auto or on-demand) | **Yes** |
| **Imported Keys** | You (bring your own) | $1/month + API calls | **Manual only** (via alias) | Yes |

> **Exam pattern**: If the question says "customer controls key rotation" or "cross-account encryption" → **Customer-Managed Key (CMK)**.

## KMS Key Policies

- **Required** for all KMS keys (unlike IAM policies, which are optional)
- Functions like S3 bucket policies but for keys

| Policy Type | Use Case |
|-------------|----------|
| **Default Key Policy** | Grants full access to account root user |
| **Custom Key Policy** | Granular control, cross-account access, specific admin/user separation |

> Without a key policy, **no one** can access the key — not even IAM policies can grant access.

## Cross-Account Encryption Workflow `#exam-tip`

1. Create snapshot encrypted with **Customer-Managed Key (CMK)**
2. Attach **key policy** allowing target account
3. Share snapshot with target account
4. Target account **copies** snapshot, re-encrypts with their own CMK
5. Create resource from the copied snapshot

## Encryption Patterns in AWS Services

| Service | Default Encryption | KMS Support |
|---------|-------------------|-------------|
| **S3** | SSE-S3 (AWS-owned) | SSE-KMS (AWS-managed or CMK) |
| **EBS** | None (opt-in) | KMS encryption at rest |
| **RDS** | None (opt-in) | KMS for storage + snapshots |
| **Redshift** | None (opt-in) | KMS or CloudHSM |
| **DynamoDB** | AWS-owned key | KMS CMK available |
| **CloudWatch Logs** | None | KMS encryption supported |

## Exam Tips `#exam-tip`

- **Symmetric keys** are used by ALL AWS service integrations — asymmetric is for external use
- **Customer-Managed Key** when you need: rotation control, cross-account, custom policies, or audit
- **Key policy is mandatory** — IAM alone cannot grant KMS access without a key policy
- **Cross-account snapshot sharing** requires CMK + key policy for target account
- **CloudTrail** logs every KMS API call — use for auditing key usage
- **SSE-KMS** on S3 adds an API call limit (5,500–30,000 requests/sec per Region)
- **Automatic rotation** = new key material yearly, old material kept for decryption
- **Re-encryption** (`ReEncrypt` API) changes encryption key without exposing plaintext

## Gotchas `#gotcha`

- KMS keys are **Regional** — you cannot use a key from one Region in another
- **AWS-Managed keys** cannot be used for cross-account access — need CMK
- Deleting a KMS key has a **7–30 day waiting period** (default 30 days, minimum 7)
- **S3 SSE-KMS** can hit API rate limits on high-throughput workloads — consider S3 bucket keys
- **Imported keys** do NOT support automatic rotation
- You **cannot export** a KMS key — ever

## Related Topics

- [AWS IAM](./aws-iam.md) — Access control for KMS keys
- [Amazon S3](../storage/amazon-s3.md) — Server-side encryption with KMS
- [AWS Secrets Manager](./aws-secrets-manager.md) — Secrets encrypted with KMS
