# Amazon EMR

**Tags:** `#core` `#exam-tip`

Fully managed big data platform for running **Apache Spark, Hadoop, Hive, HBase, Presto** on EC2 clusters. Ideal for large-scale data processing, ETL, and ML training. Supports **transient** and **long-running** cluster modes.

## Cluster Architecture `#core`

```mermaid
graph TD
    Master[Master Node<br/>Coordinates tasks] --> Core[Core Nodes<br/>Store data + compute]
    Master --> Task[Task Nodes<br/>Compute only]
    Core --> HDFS[HDFS / EMRFS]
    Task --> |No storage| Compute[Extra compute capacity]
```

| Node Type | Role | Stores Data? | Spot Instances? |
|-----------|------|:------------:|:---------------:|
| **Master** | Coordinates cluster, assigns tasks | No | Not recommended |
| **Core** | Runs tasks + stores HDFS data | Yes | Risky (data loss) |
| **Task** | Extra compute capacity only | No | **Ideal for Spot** `#exam-tip` |

## Storage Options

| Storage | Persistence | Best For |
|---------|:-----------:|---------|
| **HDFS** | Ephemeral (lost on termination) | Temporary/intermediate data |
| **EMRFS (S3)** | Persistent | Primary data storage `#exam-tip` |
| **Local FS** | Ephemeral | Caching, temp files |

> **Key:** Use **EMRFS (S3)** for persistent storage — data survives cluster termination `#exam-tip`

## Cluster Types

| Type | Use Case | Cost Model |
|------|----------|------------|
| **Transient** | Batch ETL, periodic jobs | Pay only during execution `#exam-tip` |
| **Long-Running** | Interactive analysis, notebooks, always-on | Continuous cost |

## External Metastores `#exam-tip`

Default Hive metastore lives on master node — **lost on termination**. Use external metastore:

| Option | Benefit |
|--------|---------|
| **AWS Glue Data Catalog** | Shared with Athena, Redshift Spectrum; fully managed `#exam-tip` |
| **Amazon RDS / Aurora** | Traditional MySQL-compatible metastore |

- **MSCK REPAIR TABLE** — syncs Hive metadata when partitions added directly to S3/HDFS

## Key Features

### EMR Serverless
- Run **Spark and Hive** without managing clusters
- AWS handles provisioning, scaling, and optimization
- Pay per job — no idle cluster costs

### Graviton Instances
- ARM-based processors: **up to 40% better price-performance** vs x86
- Ideal for cost-sensitive big data workloads

### Delta Lake on EMR
- **ACID transactions** on S3 data
- Time travel (bi-temporal queries)
- Scalable metadata handling

### Spark Memory Overhead
- Spark adds **~10% overhead** to requested memory for drivers/executors
- Account for this to avoid OOM errors `#gotcha`

## Troubleshooting

- **Spark UI** — view job execution, task metrics, memory usage, executor performance
- **CloudWatch metrics** — monitor cluster health
- **Step logs** — debug failed steps in S3

## Best Practices

- **EMRFS + S3** for persistent storage (decouple storage from compute)
- **Spot instances for task nodes** — significant cost savings
- **Transient clusters** for batch workloads — terminate after job completes
- **Glue Data Catalog** as external metastore — shared across services
- **Graviton instances** for price-performance optimization

## Exam Tips `#exam-tip`

- **Task nodes** = best candidate for Spot Instances (no data loss risk)
- **EMRFS (S3)** = persistent storage; HDFS = ephemeral
- **Transient clusters** = cost-efficient for batch ETL
- **Glue Data Catalog** as external Hive metastore = shared with Athena
- **EMR Serverless** = no cluster management, pay-per-job
- **Spark UI** = primary troubleshooting tool
- **MSCK REPAIR TABLE** = sync partitions added outside Hive
- **Graviton** = 40% better price-performance

## Gotchas `#gotcha`

- Default Hive metastore is **lost** when cluster terminates — always use external metastore
- HDFS data is **ephemeral** — not suitable for persistent storage
- Spot instance interruptions on **core nodes** can cause data loss
- Spark **10% memory overhead** can cause OOM if not accounted for
- Cluster scaling can be slow — plan capacity proactively

## Related Topics
- [AWS Glue](./aws-glue.md) - Serverless ETL
- [Amazon S3](../storage/amazon-s3.md) - Object storage
- [Amazon Athena](./amazon-athena.md) - Serverless query
