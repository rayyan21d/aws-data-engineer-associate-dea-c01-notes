# AWS DataSync

**Tags:** `#core` `#exam-tip`

Fully managed **online data transfer** service for copying large datasets to and from AWS storage. Up to **10x faster** than command-line tools using purpose-built network protocol.

## Transfer Scenarios `#exam-tip`

| Scenario | Agent Required? | Details |
|---|---|---|
| **On-premises → AWS** | **Yes** (deploy agent) | NFS, SMB, HDFS, self-managed object storage |
| **Other cloud → AWS** | **Yes** (deploy agent) | Same protocols as on-prem |
| **AWS → AWS** | **No** | Between AWS storage services |

## Supported Storage `#core`

| Source/Target | Protocol/Service |
|---|---|
| **Amazon S3** | All storage classes (including **Glacier** and **Glacier Deep Archive**) |
| **Amazon EFS** | Elastic File System |
| **Amazon FSx** | Windows File Server, Lustre, OpenZFS, NetApp ONTAP |
| **On-premises** | NFS, SMB, HDFS, self-managed object storage |

## Key Features

| Feature | Details |
|---|---|
| **Speed** | Single agent saturates **10 Gbps** network link |
| **Bandwidth control** | Limit bandwidth to manage network utilization |
| **Data integrity** | Automatic verification during and after transfer |
| **Metadata preservation** | Retains NFS POSIX and SMB file permissions |
| **Retry/resiliency** | Built-in handling for transient network issues |
| **Scheduling** | Hourly, daily, or weekly automated tasks |
| **Monitoring** | CloudWatch metrics, events, and logs |

## DataSync + Storage Gateway Pattern `#exam-tip`

```mermaid
graph LR
    OnPrem[On-Premises<br/>NFS/SMB] -->|Initial Migration| DataSync[AWS DataSync]
    DataSync --> S3[Amazon S3]
    OnPrem -->|Ongoing Access| SGW[Storage Gateway<br/>File Gateway]
    SGW --> S3
```

**AWS recommended**: Use DataSync for **initial migration**, then **Storage Gateway File Gateway** for ongoing on-premises access to migrated data.

## Security
- **Encrypted transfers** (in transit and at rest)
- Integrates with **CloudWatch** and **CloudTrail** for auditing

## DataSync vs Other Transfer Services `#exam-tip`

| Feature | DataSync | Snow Family | DMS | Transfer Family |
|---|---|---|---|---|
| **Purpose** | File/object transfer | **Offline** bulk transfer | **Database** migration | **SFTP/FTPS/FTP** to S3/EFS |
| **Network** | Online | Ship device | Online | Online |
| **Speed** | Up to 10 Gbps | Ship physical device | DB-dependent | Protocol-dependent |
| **Agent** | On-prem only | No | Replication instance | No |
| **Scheduling** | **Yes** (built-in) | No | Continuous CDC | No |
| **Metadata** | **Preserves** permissions | No | Schema + data | No |
| **Best for** | Large file migrations | >1 week transfers | DB-to-DB | Legacy SFTP workflows |

## Exam Tips `#exam-tip`

- **"Migrate files to S3/EFS"** → **DataSync**
- **"NFS or SMB to AWS"** → DataSync (with agent)
- **"10x faster"** than CLI tools → DataSync
- **"Preserve file permissions"** → DataSync (retains POSIX/SMB metadata)
- **"AWS to AWS transfer"** (e.g., S3 → EFS) → DataSync (no agent needed)
- **"Initial migration then ongoing access"** → DataSync + Storage Gateway
- **"Transfer to Glacier"** → DataSync supports all S3 storage classes
- DataSync for **file-based** transfers; DMS for **database** migrations

## Gotchas `#gotcha`

- **Not for databases** — no schema handling, no CDC, no JDBC/ODBC (use DMS)
- **Agent required** for on-premises/other cloud transfers
- **Not for offline** transfers — use Snow Family for limited/no connectivity
- **File-based only** — doesn't handle structured database data
- Single agent handles 10 Gbps — but needs network bandwidth available
- **Not a replacement** for Storage Gateway (DataSync = migration, Gateway = ongoing hybrid access)

## Related Topics
- [Amazon S3](../storage/amazon-s3.md) - Primary destination
- [Amazon EFS](../storage/amazon-efs.md) - File storage destination
- [AWS Snow Family](./aws-snow-family.md) - Offline alternative
