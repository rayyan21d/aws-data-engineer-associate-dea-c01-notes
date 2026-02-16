# AWS Application Migration Service (MGN)

**Tags:** `#core` `#exam-tip`

Automated **lift-and-shift (rehost)** migration service for moving physical, virtual, or cloud servers to AWS with **minimal downtime** and no code changes.

## How It Works `#core`

```mermaid
graph LR
    Source[Source Servers<br/>Physical / Virtual / Cloud] -->|Continuous Replication| MGN[AWS MGN<br/>Replication Agent]
    MGN -->|Auto-convert & launch| AWS[AWS EC2 Instances]
    AWS --> Modernize[Post-Migration<br/>Replatform / Refactor]
```

1. Install **replication agent** on source servers
2. **Continuous block-level replication** to AWS
3. **Automatic conversion** to run natively on AWS
4. **Launch** test or cutover instances
5. Post-migration: **replatform** or **refactor** using AWS services

## Key Features

| Feature | Details |
|---|---|
| **Migration type** | **Lift-and-shift** (rehost) |
| **Source support** | Physical, virtual (VMware, Hyper-V), cloud servers |
| **OS support** | Windows, Linux |
| **Replication** | Continuous block-level replication |
| **Conversion** | Automatic server conversion for AWS |
| **Downtime** | **Minimal** cutover window |
| **Scale** | Large-scale (hundreds/thousands of servers) |

## Discovery vs Migration `#exam-tip`

| Aspect | Application Discovery Service | Application Migration Service (MGN) |
|---|---|---|
| **Phase** | **Planning** | **Execution** |
| **Purpose** | Discover & collect on-premises data | Migrate servers to AWS |
| **Output** | Server inventory, dependencies, metrics | AWS-hosted running servers |
| **Action** | Collects information | **Moves workloads** |
| **Integration** | Migration Hub | Migration Hub |

## Migration Strategies (6 Rs) `#exam-tip`

| Strategy | Description | Tool |
|---|---|---|
| **Rehost** (lift-and-shift) | Move as-is to AWS | **MGN** |
| **Replatform** | Minor optimizations | MGN + AWS services |
| **Refactor** | Re-architect for cloud | Manual / modernization tools |
| **Repurchase** | Switch to SaaS | N/A |
| **Retire** | Decommission | N/A |
| **Retain** | Keep on-premises | N/A |

## Exam Tips `#exam-tip`

- **"Lift-and-shift"** or **"rehost"** → **AWS Application Migration Service (MGN)**
- **"Migrate servers to AWS"** with minimal changes → MGN
- **"Minimal downtime"** server migration → MGN (continuous replication)
- **Discovery** (planning) vs **Migration** (execution) — know the difference
- MGN → **rehost first**, then modernize (replatform/refactor)
- Supports **physical, virtual, and cloud** servers

## Gotchas `#gotcha`

- MGN is for **server/application migration**, NOT database migration (use DMS)
- **Not for data transfer** — use DataSync or Snow Family for file/data
- Requires **replication agent** installed on source servers
- **Lift-and-shift only** — does not refactor code automatically
- Post-migration modernization is **separate effort**
- Replaces the older **AWS Server Migration Service (SMS)** — SMS is deprecated

## Related Topics
- [AWS Application Discovery](./aws-application-discovery.md) - Migration planning
- [AWS DMS](./aws-dms.md) - Database migration
- [Amazon EC2](../compute/amazon-ec2.md) - Target compute instances
