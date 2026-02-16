# AWS IAM

**Tags:** `#core` `#exam-tip`

**AWS Identity and Access Management (IAM)** provides fine-grained access control to AWS services and resources. It defines who (authentication) can do what (authorization) on which resources.

## IAM Identities

| Identity | Description | Credentials |
|----------|------------|-------------|
| **Users** | Individual people or applications | Long-term (password, access keys) |
| **Groups** | Collection of users with shared policies | None (inherits from policies) |
| **Roles** | Temporary credentials for services/users | Short-term (STS tokens) |

### Roles — Key Use Cases `#exam-tip`

- **Service Roles** — Lambda accessing S3, Glue accessing data catalog
- **Cross-Account Roles** — secure interactions between AWS accounts
- **Instance Profiles** — attach role to EC2 (1 role per instance profile, limit cannot be increased)

## IAM Policy Structure (JSON) `#exam-tip`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-bucket",
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/Environment": "Production"
        }
      }
    }
  ]
}
```

| Field | Purpose | Example |
|-------|---------|---------|
| **Effect** | Allow or Deny | `"Allow"` |
| **Action** | API operations | `"s3:PutObject"`, `"*"` |
| **Resource** | Target ARN | `"arn:aws:s3:::bucket/*"` |
| **Condition** | Optional restrictions | IP range, tags, MFA, time |

### S3 Bucket Access — Cross-Account Example

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::123456789012:role/DataEngineer" },
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::data-lake-bucket",
        "arn:aws:s3:::data-lake-bucket/*"
      ]
    }
  ]
}
```

## Policy Types `#exam-tip`

| Policy Type | Attached To | Key Feature |
|-------------|------------|-------------|
| **Identity-Based** | Users, groups, roles | Most common; grant permissions |
| **Resource-Based** | Resources (S3, KMS, SQS) | Enable **cross-account access** |
| **Permissions Boundary** | Users and roles (NOT groups) | Sets **maximum** permissions |
| **SCP (Service Control Policy)** | Organization / OU | **Overrides** even root user in member accounts |
| **ACL** | S3, VPC | Network/resource-layer permissions |
| **Session Policy** | STS sessions | Temporary scope reduction |

> **Permission evaluation**: Explicit **Deny** always wins → then SCPs → then permissions boundaries → then identity + resource policies.

## IAM Database Authentication `#exam-tip`

- Works with **MySQL** and **PostgreSQL** on RDS
- Uses **IAM tokens** (valid 15 minutes) instead of passwords
- Generated via **AWS Signature Version 4**
- No credentials stored in database — managed externally
- Traffic encrypted with **SSL**

## IAM Tools

| Tool | Purpose |
|------|---------|
| **Credential Report** | Account-level list of all users + credential status (password, keys, MFA) |
| **Access Analyzer** | Identifies unintended external access to resources; scans policies |
| **Access Advisor** | Shows last-accessed service permissions per user/role |

## Root User-Only Tasks `#gotcha`

- Change account name, email, root password
- Change AWS **support plan**
- Enable **MFA Delete** on S3
- Create **CloudFront key pairs**
- Register for **AWS GovCloud**
- Close AWS account

## Best Practices

- **Least privilege** — grant only what's needed
- **Enable MFA** — especially for root and privileged users
- **Rotate access keys** regularly
- **Use roles** instead of long-term access keys
- **Use SCPs** for organization-wide guardrails
- **Audit** with Credential Reports + Access Analyzer

## Exam Tips `#exam-tip`

- **Explicit Deny always wins** — even if another policy allows
- **SCPs** restrict what member accounts can do — override root user in member accounts, but don't affect service-linked roles
- **Permissions Boundary** = maximum allowed permissions (intersection with identity policy)
- **Resource-based policies** enable cross-account access without assuming a role
- **IAM DB Auth** for RDS MySQL/PostgreSQL — tokens expire in 15 minutes
- **Instance profile** = how you attach a role to EC2 (1 role per profile)
- **STS AssumeRole** for cross-account access and temporary credentials
- For **"no internet exposure"** data access between accounts → Resource-based policy or PrivateLink

## Gotchas `#gotcha`

- **Groups cannot be nested** — a group cannot contain other groups
- **Permissions boundaries** do NOT apply to groups, only users and roles
- **SCPs don't grant permissions** — they only restrict; you still need identity policies
- **Root user bypasses SCPs** in the **management account** only
- Instance profiles can hold **only 1 role** — limit cannot be increased
- IAM is **global** — not Region-specific

## Related Topics

- [AWS KMS](./aws-kms.md) — Key management and encryption
- [AWS Secrets Manager](./aws-secrets-manager.md) — Secret storage and rotation
- [VPC](../networking/vpc.md) — Network security with security groups
- [Amazon S3](../storage/amazon-s3.md) — Bucket policies and access control
