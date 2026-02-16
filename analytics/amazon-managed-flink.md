# Amazon Managed Service for Apache Flink

**Tags:** `#core` `#exam-tip`

Fully managed **real-time stream processing** using Apache Flink. Formerly known as **Amazon Kinesis Data Analytics**. Supports stateful processing, windowing, and complex event processing with **Java, Scala, Python, or SQL**.

## Architecture `#core`

```mermaid
graph LR
    KDS[Kinesis Data Streams] --> Flink[Managed Flink]
    MSK[Amazon MSK] --> Flink
    Flink --> S3[Amazon S3]
    Flink --> DDB[DynamoDB]
    Flink --> KDF[Kinesis Firehose]
    Flink --> CW[CloudWatch]
```

## Key Capabilities

| Feature | Details |
|---------|---------|
| **Fully managed** | Auto-provisioning, scaling, fault tolerance |
| **Multi-AZ** | Resilient across availability zones |
| **Auto-scaling** | Adjusts compute dynamically with workload |
| **Checkpointing** | Automatic state snapshots for fault tolerance |
| **Languages** | Java, Scala, Python, SQL |
| **Sources** | Kinesis Data Streams, MSK, S3 |
| **Sinks** | S3, DynamoDB, Kinesis Firehose, CloudWatch |

## Windowing Operations `#exam-tip`

| Window Type | Description | Use Case |
|-------------|-------------|----------|
| **Tumbling** | Fixed, non-overlapping intervals | Count events per minute |
| **Sliding** | Overlapping intervals, continuous | Moving average over last hour |
| **Session** | Gap-based, activity-driven | User session analytics |

> **Tumbling** = each event in exactly one window; **Sliding** = events can be in multiple windows `#exam-tip`

## Key Features

### Stateful Stream Processing
- Maintains state across events (e.g., running counts, aggregations)
- State preserved through **checkpointing**
- Automatic recovery from failures using checkpoints

### Complex Event Processing (CEP)
- Detect patterns and correlations in real-time streams
- Fraud detection, anomaly detection, trend identification

### Continuous SQL Queries
- Run SQL on streaming data for real-time dashboards
- Time-series analytics without writing Java/Scala

## Use Cases

- **Real-time dashboards** — live metrics and KPIs
- **Anomaly/fraud detection** — pattern matching on streams
- **Predictive maintenance** — IoT data analysis
- **Time-series analytics** — financial, telecom, healthcare
- **ETL enrichment** — real-time data transformation before storage

## Exam Tips `#exam-tip`

- Formerly **Kinesis Data Analytics** — exam may use either name
- Use for **real-time stream processing** with complex logic (not just delivery)
- **Windowing** (tumbling vs sliding) is a common exam topic
- Supports **both** Kinesis Data Streams and MSK as sources
- **Checkpointing** enables fault-tolerant stateful processing
- Choose Flink over Lambda when you need **stateful processing** or **windowing**
- **SQL support** enables time-series analytics without code

## Gotchas `#gotcha`

- **Not the same as Firehose** — Flink is for processing, Firehose is for delivery
- Requires understanding of windowing concepts for exam
- More complex/expensive than Lambda for simple stream processing
- Name change (from Kinesis Data Analytics) may cause confusion on exam

## Related Topics
- [Amazon Kinesis Streams](./amazon-kinesis-streams.md) - Streaming data source
- [Amazon MSK](./amazon-msk.md) - Kafka streaming source
