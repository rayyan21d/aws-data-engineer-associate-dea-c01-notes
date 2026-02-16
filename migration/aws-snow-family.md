# AWS Snow Family

**Tags:** `#core` `#exam-tip`

Physical devices for **offline data transfer** and **edge computing** when internet transfer is too slow, costly, or impractical. Rule of thumb: **if migration takes >1 week online, consider Snow devices**.

## Device Comparison `#exam-tip`

| Feature | Snowcone | Snowball Edge Storage Optimized | Snowball Edge Compute Optimized | Snowmobile |
|---|---|---|---|---|
| **Storage** | 8-14 TB SSD | **80 TB** HDD | Block + S3-compatible | **100 PB** |
| **Compute** | Limited | 40 vCPUs, 1 TB SSD | **52 vCPUs**, optional GPU | N/A |
| **Transfer method** | Ship device or **DataSync** | Ship device | Ship device | **45-foot shipping container** |
| **Clustering** | No | **Yes** (rack-mount) | **Yes** | No |
| **Edge computing** | Basic | Yes | **Advanced** (ML, video) | No |
| **Best for** | Small remote transfers | **Large-scale** data migration | Edge compute + data | **Exabyte-scale** (>10 PB single location) |

## Snowcone
- **Smallest** device: 8 TB or 14 TB SSD
- **Offline**: Ship device to AWS
- **Online**: Use **AWS DataSync** agent on device
- Best for: Remote/disconnected locations, small-scale transfers

## Snowball Edge `#core`

### Storage Optimized
- **80 TB** usable HDD + 1 TB SSD
- 40 vCPUs, up to 40 Gb network
- Large-scale data migration, local storage

### Compute Optimized
- 52 vCPUs, optional **GPU** (ML, video analysis)
- Block and S3-compatible object storage
- Advanced edge computing in disconnected environments

### Key Details `#exam-tip`
- Devices can be **rack-mounted and clustered**
- Data migrated up to **10 PB** across distributed locations
- **Cannot transfer directly to S3 Glacier** — must land in S3, then use lifecycle policies
- Can run **EC2 instances** and **Lambda functions** at the edge

## Snowmobile
- **100 PB** per container — **exabyte-scale** transfer
- **45-foot ruggedized shipping container** pulled by semi-trailer
- Use for **10 PB or more** in a single location
- Smaller/distributed datasets (<10 PB) → use **Snowball** instead

## Recommended Strategy `#exam-tip`

```mermaid
graph LR
    Historical[Historical Data] -->|Snowball/Snowmobile| S3[Amazon S3]
    S3 -->|Lifecycle Policy| Glacier[S3 Glacier]
    RealTime[Real-Time Data] -->|After migration| Kinesis[Amazon Kinesis<br/>Data Streams]
```

1. Use **Snowball** for bulk historical data → S3
2. Use **Kinesis** for real-time data ingestion after migration
3. Apply **S3 lifecycle policies** for archival to Glacier

## Snow Family Selection Guide `#exam-tip`

| Data Size | Location | Connectivity | Recommendation |
|---|---|---|---|
| < 14 TB | Remote | Limited/None | **Snowcone** |
| 14 TB - 10 PB | Distributed | Limited | **Snowball Edge** |
| > 10 PB | Single location | Any | **Snowmobile** |
| Any size | Any | Good (>1 Gbps) | **DataSync** (online) |

## Security `#important`
- **End-to-end encryption** (256-bit)
- **Tamper-resistant** enclosures
- **AWS KMS** managed encryption keys
- **Chain of custody** tracking via E Ink shipping label

## Exam Tips `#exam-tip`

- **"Offline transfer"** or **"limited connectivity"** → **Snow Family**
- **"More than 1 week to transfer"** → Snow device
- **"Exabyte scale"** → **Snowmobile**
- **"Edge computing"** with GPU → **Snowball Edge Compute Optimized**
- **Cannot directly transfer to Glacier** — S3 first, then lifecycle
- Snowcone supports **DataSync** for online transfer option
- **10 PB threshold**: Below = Snowball, Above = Snowmobile
- Historical data via Snowball + real-time via Kinesis = **common pattern**

## Gotchas `#gotcha`

- **No direct S3 Glacier transfer** — must go S3 → lifecycle → Glacier
- Snowcone does **not** support clustering
- Snowmobile only for **single location** with 10+ PB
- **Not for ongoing replication** — one-time or periodic transfers
- Lead time for ordering and shipping devices
- Snowball Edge Storage Optimized ≠ Compute Optimized — different specs

## Related Topics
- [Amazon S3](../storage/amazon-s3.md) - Primary landing zone
- [AWS DataSync](./aws-datasync.md) - Online alternative
- [AWS DMS](./aws-dms.md) - Database migration
