# Amazon S3

**Tags:** `#core` `#exam-tip` `#important`

Fully managed **object storage** with 11 9s durability, unlimited scalability, and deep integration across AWS analytics, compute, and ML services. Central to almost every data engineering pipeline.

## Object Structure

- **Key** — object name (full path including prefix)
- **Value** — content (up to **5 TB** per object)
- **Version ID** — unique per version when versioning enabled
- **Metadata** — name-value pairs (not encrypted at rest)
- **Subresources** — ACLs, storage class info

## Storage Classes `#exam-tip`

| Class | Access Pattern | Min Duration | Retrieval | AZ | Notes |
|---|---|---|---|---|---|
| **S3 Standard** | Frequent | None | Instant | ≥3 | Default, highest cost |
| **S3 Intelligent-Tiering** | Unpredictable | 30 days | Instant | ≥3 | Auto-moves between tiers; monitoring fee |
| **S3 Standard-IA** | Infrequent | 30 days | Instant + retrieval fee | ≥3 | Lower storage cost |
| **S3 One Zone-IA** | Infrequent, re-creatable | 30 days | Instant + retrieval fee | 1 | 20% cheaper than Standard-IA |
| **Glacier Instant Retrieval** | Quarterly access | 90 days | Milliseconds | ≥3 | Archive with instant access |
| **Glacier Flexible Retrieval** | Rare | 90 days | 1-5 min / 3-5 hr / 5-12 hr | ≥3 | Expedited / Standard / Bulk |
| **Glacier Deep Archive** | Very rare (1-2x/year) | 180 days | 12 hr / 48 hr | ≥3 | Lowest cost |

```mermaid
flowchart LR
    A[S3 Standard] -->|30 days| B[Standard-IA]
    A -->|30 days| C[One Zone-IA]
    A -->|30 days| D[Intelligent-Tiering]
    B -->|90 days| E[Glacier Flexible]
    C -->|90 days| E
    E -->|180 days| F[Glacier Deep Archive]
    A -->|90 days| G[Glacier Instant]
    style F fill:#1a5276,color:#fff
```

### S3 Analytics

- Analyzes access patterns → recommends **Standard → Standard-IA** transitions
- **Does NOT** work for One Zone-IA or Glacier

## Lifecycle Management `#exam-tip`

- **Transition rules** — move objects to cheaper classes after N days
- **Expiration rules** — auto-delete objects after N days
- Can be configured per **prefix** or **tag**
- Single bucket can hold objects in **multiple storage classes**

## Encryption `#core`

| Type | Key Management | Notes |
|---|---|---|
| **SSE-S3** | S3-managed (AES-256) | Default; simplest |
| **SSE-KMS** | AWS KMS-managed | Audit trail, key rotation, fine-grained control |
| **SSE-C** | Customer-provided | Key must accompany every request; S3 doesn't store key |
| **Client-Side** | Client manages | S3 receives pre-encrypted data |

> **Enforce encryption:** Add bucket policy denying PUT without `x-amz-server-side-encryption` header.

## Security & Access Control

- **Bucket Policies** — JSON resource-based policies (most flexible)
- **ACLs** — legacy, simpler; prefer bucket policies or IAM
- **S3 Access Points** — named network endpoints with unique policies; simplifies shared dataset access
- **S3 Object Lock** — WORM model; compliance & governance modes `#exam-tip`
- **CloudTrail** — log all S3 API calls for auditing
- **AWS Glue + SSE-KMS** — configure Glue service role with KMS permissions for secure ETL

## Transfer & Performance Optimization

| Feature | Use Case |
|---|---|
| **S3 Transfer Acceleration (S3TA)** | Long-distance uploads via CloudFront edge locations; pay only for accelerated transfers |
| **Multipart Upload** | Large files (>100 MB recommended); parallel parts with MD5 checksum per part |
| **Range HTTP Header** | Fetch specific byte ranges; parallel partial downloads; faster retries |
| **S3 Select** | Push-down filtering (SQL) on CSV/JSON/Parquet; reduces data scanned; use `ScanRange` for parallel scans |

## S3 Object Lambda `#exam-tip`

- Attach Lambda to S3 GET requests to **transform data on-the-fly**
- Use cases: **PII redaction**, image resizing, format conversion
- No derivative copies needed

## Notifications

- Destinations: **SNS**, **SQS (Standard only, not FIFO)**, **Lambda**
- Trigger on object create/delete/restore events
- Can auto-trigger **Glue DataBrew** jobs on new uploads

## Data Replication `#exam-tip`

| Type | Scope | Notes |
|---|---|---|
| **CRR (Cross-Region)** | Across regions | Only new objects by default; existing objects need **Batch Replication** or AWS Support |
| **SRR (Same-Region)** | Within region | Log aggregation, live replication between accounts |
| **Batch Replication** | Existing objects | Bulk replicate pre-existing or failed objects |
| **Live Replication** | Real-time | Contact AWS Support for existing objects |

> **Versioning must be enabled** on both source and destination for replication.

## Versioning & Delete Markers

- **Bucket-level** setting; once enabled, cannot be disabled (only suspended)
- Delete creates a **delete marker** (soft delete); object can be restored
- Each version has a **unique Version ID**

## CORS

- Required when web app on one domain accesses S3 on another domain
- Configure on the **S3 bucket** receiving the cross-origin requests

## Best Practices for Data Engineering `#exam-tip`

- **Staging area** in S3 → preprocess with Glue before downstream loading
- **Partition by** date/source/region → faster Athena queries, lower cost
- **Columnar formats** (Parquet, ORC) → efficient querying
- **Apache Iceberg / Delta Lake** → transactional CDC updates without full rewrites
- **Separate sensitive data** into its own bucket for governance

## S3 vs EBS vs EFS Comparison `#exam-tip`

| Feature | **S3** | **EBS** | **EFS** |
|---|---|---|---|
| **Type** | Object storage | Block storage | File storage (NFS) |
| **Access** | API (HTTP) | Single EC2 (or Multi-Attach io2) | Multiple EC2 instances |
| **Max Size** | Unlimited | 16 TiB/volume | Petabytes (auto-scales) |
| **Durability** | 11 9s across ≥3 AZs | Replicated within 1 AZ | Multi-AZ replication |
| **Use Case** | Data lakes, backups, static hosting | Databases, boot volumes, single-instance apps | Shared storage, CMS, big data |
| **Pricing** | Per GB + requests | Per GB + IOPS | Per GB (+ throughput mode) |
| **OS Support** | Any (API) | Linux & Windows | Linux only |
| **Performance** | High throughput via parallelism | Up to 256K IOPS (io2) | Bursting / Provisioned / Elastic |
| **Encryption** | SSE-S3, SSE-KMS, SSE-C, client-side | KMS (at rest & in transit) | At rest & in transit |

## `aws s3 sync`

- Copies **only changed/new objects** between buckets (uses `CopyObject` API)
- Copies current version only (not previous versions)
- Idempotent — safe to re-run on failure

## Exam Tips `#exam-tip`

- **S3 is the default data lake storage** — know when to choose S3 vs Redshift vs DynamoDB
- **S3 Transfer Acceleration** → long-distance uploads only; uses CloudFront edges
- **S3 Select** → filter at source to reduce data transferred (not Byte Range Fetch)
- **Object Lock** → WORM compliance; two modes: Governance (override with permission) & Compliance (no override)
- **SSE-KMS** → use when audit trail and key rotation are required
- **Intelligent-Tiering** → best for unpredictable access; no retrieval fees
- **Glacier Deep Archive** = cheapest; 12-48 hr retrieval; 180-day minimum
- **Lifecycle rules** can chain: Standard → IA → Glacier → Deep Archive
- **Replication requires versioning**; CRR only replicates new objects by default
- **S3 Object Lambda** → transform GET responses (PII redaction) without copies

## Gotchas `#gotcha`

- S3 **notifications** support SQS **Standard** only, **NOT FIFO**
- **Metadata is NOT encrypted** at rest
- CRR **does NOT replicate existing objects** — use Batch Replication
- SSE-C keys are **never stored** by AWS — lose the key, lose the data
- **One Zone-IA** stores in single AZ — data lost if AZ fails
- S3 Analytics **doesn't recommend** Glacier or One Zone-IA transitions
- **Cannot configure CRR for existing objects** via console — need AWS Support
- `aws s3 sync` copies **only current version**, not previous versions

## Related Topics

- [AWS Glue](../analytics/aws-glue.md) — Serverless ETL
- [Amazon Athena](../analytics/amazon-athena.md) — Query S3 with SQL
- [Amazon Redshift](../databases/amazon-redshift.md) — Data warehouse
- [AWS KMS](../security/aws-kms.md) — Encryption key management
