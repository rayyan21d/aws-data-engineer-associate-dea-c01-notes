# AWS DEA-C01 Exam Study Guide

**Tags:** `#exam-tip` `#important`

## Exam Overview

**AWS Certified Data Engineer - Associate (DEA-C01)**
- **Duration:** 130 minutes
- **Format:** 65 questions (50 scored, 15 unscored) - multiple choice and multiple response
- **Passing Score:** 720/1000
- **Cost:** $150 USD
- **Validity:** 3 years
- **Delivery:** Pearson VUE testing centers or online proctored

## Exam Domains

| Domain | % of Exam | Weight |
|--------|-----------|--------|
| **Domain 1:** Data Ingestion and Transformation | 34% | Highest |
| **Domain 2:** Data Store Management | 26% | High |
| **Domain 3:** Data Operations and Support | 22% | Medium |
| **Domain 4:** Data Security and Governance | 18% | Medium |

## Domain 1: Data Ingestion and Transformation (34%)

### Key Topics
- Data ingestion from batch and streaming sources
- Data transformation and ETL/ELT pipelines
- Orchestration of data pipelines
- Programming concepts for data manipulation

### Critical Services
- **AWS Glue** - Serverless ETL, Data Catalog, crawlers, job bookmarks, DynamicFrames
- **Amazon Kinesis Data Streams** - Real-time streaming ingestion
- **Amazon Kinesis Data Firehose** - Near real-time delivery to S3/Redshift/OpenSearch
- **Amazon Managed Service for Apache Flink** - Real-time stream processing with SQL/Java
- **Amazon MSK** - Managed Apache Kafka
- **Amazon EMR** - Large-scale Spark/Hadoop/Hive processing
- **AWS Step Functions** - Serverless workflow orchestration
- **Amazon MWAA** - Managed Apache Airflow
- **AWS Lambda** - Event-driven serverless compute
- **AWS Batch** - Batch processing at scale

### Must-Know Concepts
- Glue job bookmarks for incremental loads
- Glue DynamicFrames vs Spark DataFrames
- Kinesis Data Streams shard management and scaling
- Kinesis Data Firehose buffering and delivery
- Glue Schema Registry for schema evolution
- Parquet/ORC vs CSV/JSON format selection
- Partitioning strategies for S3 data
- MERGE operations in Redshift
- Glue crawlers and Data Catalog resource policies
- Step Functions vs MWAA vs Glue Workflows for orchestration

### Common Questions `#exam-tip`
- "Transform JSON to Parquet during ingestion?" -> **Kinesis Data Firehose**
- "Process streaming data in real-time with SQL?" -> **Managed Apache Flink**
- "Serverless ETL with automatic scaling?" -> **AWS Glue**
- "Large-scale Spark processing with custom config?" -> **Amazon EMR**
- "Orchestrate complex multi-step data pipeline?" -> **Step Functions or MWAA**
- "Only process new/changed data in ETL jobs?" -> **Glue job bookmarks + job.commit()**

## Domain 2: Data Store Management (26%)

### Key Topics
- Data store selection and design
- Data modeling and schema design
- Data lifecycle management
- Query optimization

### Critical Services
- **Amazon S3** - Object storage, data lake foundation
- **Amazon Redshift** - Data warehouse, columnar storage
- **Amazon DynamoDB** - NoSQL key-value/document database
- **Amazon RDS/Aurora** - Managed relational databases
- **AWS Lake Formation** - Data lake governance and access control
- **Amazon Athena** - Serverless SQL queries on S3
- **Amazon OpenSearch** - Search and log analytics
- **Amazon Redshift Spectrum** - Query S3 data from Redshift

### Must-Know Concepts
- S3 storage classes and lifecycle policies
- S3 versioning, replication (CRR/SRR), encryption
- Redshift distribution styles (KEY, EVEN, ALL, AUTO)
- Redshift sort keys and compression encodings
- Redshift streaming ingestion from Kinesis
- DynamoDB partition keys, sort keys, GSI, LSI
- DynamoDB capacity modes (provisioned vs on-demand)
- Athena partitioning, bucketing, and workgroups
- Lake Formation column/row/cell-level security
- Data formats: Parquet (wide adoption), ORC (Hive), Avro (schema evolution)

### Common Questions `#exam-tip`
- "Query S3 data without loading it?" -> **Amazon Athena**
- "Data warehouse with complex joins?" -> **Amazon Redshift**
- "Key-value with single-digit ms latency?" -> **DynamoDB**
- "Full-text search and log analytics?" -> **OpenSearch**
- "Manage data lake permissions by column?" -> **Lake Formation**
- "Move objects between S3 storage classes?" -> **S3 Lifecycle Policies**
- "Queries slow due to data skew in Redshift?" -> **Change distribution key**

## Domain 3: Data Operations and Support (22%)

### Key Topics
- Pipeline monitoring and alerting
- Data quality validation
- Troubleshooting data pipelines
- Performance optimization

### Critical Services
- **Amazon CloudWatch** - Metrics, logs, alarms, dashboards
- **AWS CloudTrail** - API call auditing
- **AWS CloudFormation** - Infrastructure as Code
- **AWS Config** - Resource compliance monitoring
- **Amazon Managed Grafana** - Operational dashboards
- **CodePipeline/CodeBuild/CodeDeploy** - CI/CD pipelines

### Must-Know Concepts
- CloudWatch metrics for Glue, Kinesis, Redshift, EMR
- Glue Data Quality for validation rules
- Redshift system tables: STL_ALERT_EVENT_LOG, STL_QUERY, SVV_TABLE_INFO
- EMR cluster monitoring and auto-scaling
- Athena workgroup query limits and cost control
- CloudFormation for repeatable infrastructure
- EXPLAIN ANALYZE in Athena for query optimization

### Common Questions `#exam-tip`
- "Monitor Glue job progress?" -> **CloudWatch Logs + Glue console metrics**
- "Why is Redshift query failing?" -> **STL_ALERT_EVENT_LOG**
- "Track all API calls for auditing?" -> **CloudTrail**
- "Set alerts when pipeline fails?" -> **CloudWatch Alarms + SNS**
- "Ensure resources meet compliance?" -> **AWS Config rules**

## Domain 4: Data Security and Governance (18%)

### Key Topics
- Authentication and authorization
- Data encryption (at rest and in transit)
- Data privacy and governance
- Network security

### Critical Services
- **AWS IAM** - Identity and access management
- **AWS KMS** - Encryption key management
- **AWS Secrets Manager** - Credential management
- **Amazon Macie** - PII/sensitive data detection in S3
- **AWS Lake Formation** - Data lake governance
- **AWS WAF** - Web application firewall

### Must-Know Concepts
- IAM policies: identity-based vs resource-based
- S3 encryption: SSE-S3, SSE-KMS, SSE-C, client-side
- KMS key types: AWS managed vs customer managed
- Lake Formation LF-Tags for tag-based access control
- VPC endpoints for private connectivity
- Secrets Manager for database credentials (auto-rotation)
- Macie for scanning S3 for PII
- CloudTrail for audit logging

### Common Questions `#exam-tip`
- "Encrypt each S3 file with different key?" -> **SSE-C (client-provided keys)**
- "Store and rotate database passwords?" -> **Secrets Manager**
- "Find PII in S3 buckets?" -> **Amazon Macie**
- "Fine-grained access to data lake columns?" -> **Lake Formation**
- "Force HTTPS for S3 access?" -> **Bucket policy with `aws:SecureTransport`**
- "Lambda needs RDS access?" -> **Same VPC + security group rule**

## High-Frequency Exam Topics `#important`

### Top 20 Must-Know Topics
1. **AWS Glue** - ETL, Data Catalog, crawlers, bookmarks, DynamicFrames, Schema Registry
2. **Amazon S3** - Storage classes, lifecycle, encryption, versioning, replication
3. **Amazon Kinesis** - Data Streams vs Firehose vs Flink (when to use each)
4. **Amazon Redshift** - Distribution styles, sort keys, COPY, UNLOAD, Spectrum, streaming ingestion
5. **Amazon Athena** - Partitioning, bucketing, workgroups, CTAS, Spark integration
6. **AWS Lake Formation** - Column/row security, LF-Tags, cross-account sharing
7. **Amazon DynamoDB** - Partition keys, GSI/LSI, Streams, DAX, capacity modes
8. **AWS DMS** - Migration, CDC, source/target endpoints
9. **Amazon EMR** - Spark, Hive, cluster modes, EMRFS, auto-scaling
10. **AWS Step Functions** - Workflow orchestration patterns
11. **Amazon MSK** - Kafka topics, partitions, consumer groups
12. **S3 Encryption** - SSE-S3 vs SSE-KMS vs SSE-C vs client-side
13. **IAM** - Policies, roles, cross-account access
14. **CloudWatch** - Metrics, logs, alarms for pipeline monitoring
15. **Data Formats** - Parquet vs ORC vs Avro vs JSON
16. **Partitioning** - S3 partitioning, Athena partition projection, Hive-style
17. **Amazon MWAA** - Airflow DAGs, operators, sensors
18. **AWS DataSync** - File/object transfer (vs DMS for databases)
19. **Snow Family** - Offline data transfer (Snowcone, Snowball, Snowmobile)
20. **KMS** - Encryption at rest, key management

### Common Traps `#gotcha`
- **DMS doesn't migrate empty tables** - Only tables with data
- **Glue job bookmarks need job.commit()** - Without it, bookmarks won't update
- **Kinesis Data Firehose doesn't support real-time** - Near real-time (60s min buffer)
- **S3 replication only applies to new objects** - Existing objects not replicated
- **Athena slow = too many small files or too many partitions** - Use partition projection
- **Redshift event notifications are for cluster events** - Not data change events
- **DMS instance must be in same VPC/AZ as target** - Network placement matters
- **QuickSight has no VPC Connect integration** - Direct connection limitations
- **KCL uses DynamoDB for checkpointing** - One table per KCL application
- **Glue for Ray** - Specifically for Python/AI workloads at scale
- **S3 Batch Operations** - For large-scale operations on existing objects
- **CodeDeploy doesn't work with EMR** - Use EMR-specific deployment

## Study Strategy

### Week 1-2: Data Ingestion (Domain 1 Focus)
- AWS Glue deep dive (ETL, Data Catalog, crawlers, DynamicFrames)
- Kinesis ecosystem (Data Streams, Firehose, Flink)
- Amazon MSK and streaming patterns
- Lambda and event-driven architectures

### Week 3-4: Data Storage (Domain 2 Focus)
- Amazon S3 (storage classes, encryption, lifecycle, performance)
- Amazon Redshift (architecture, tuning, Spectrum)
- DynamoDB (data modeling, indexes, Streams)
- Athena (SQL on S3, optimization)
- Lake Formation (governance)

### Week 5-6: Operations & Security (Domains 3-4)
- CloudWatch monitoring for all services
- CloudTrail auditing
- IAM policies and roles
- KMS encryption patterns
- VPC and network security
- CI/CD with CodePipeline

### Week 7: Migration & Integration
- DMS (database migration, CDC)
- DataSync, Snow Family, Transfer Family
- EMR cluster management
- Step Functions and MWAA orchestration

### Week 8: Practice & Review
- Practice exams (aim for 85%+)
- Review cheat sheet
- Review flagged/weak topics
- Do hands-on labs for unclear concepts
- Focus on service selection questions

## Hands-On Labs (Critical!) `#hands-on`

### Must-Do Labs
1. **AWS Glue** - Create crawler, run ETL job, use Data Catalog
2. **Amazon Athena** - Create tables, query partitioned S3 data, CTAS
3. **Amazon Redshift** - COPY data, create tables, run queries, check STL tables
4. **Kinesis Data Streams** - Create stream, produce/consume records
5. **Kinesis Data Firehose** - Deliver data to S3 with transformation
6. **Amazon S3** - Lifecycle policies, versioning, encryption, replication
7. **AWS Lake Formation** - Set up data lake, configure column-level permissions
8. **DynamoDB** - Create tables, GSI/LSI, enable Streams
9. **AWS DMS** - Migrate database with CDC
10. **Step Functions** - Build state machine for data pipeline

### AWS Free Tier Services
- S3 (5GB storage for 12 months)
- DynamoDB (25GB storage, 25 WCU/RCU always free)
- Lambda (1M requests/month always free)
- Glue (1M objects in Data Catalog for 12 months)
- Athena (first 1TB scanned per month on some accounts)
- CloudWatch (10 custom metrics, 10 alarms)

## Exam Day Tips

### Time Management
- 130 minutes / 65 questions = 2 minutes per question
- Flag difficult questions, return later
- Don't spend >3 minutes on any question

### Question Strategies
- Eliminate obviously wrong answers first
- Look for keywords: "cost-effective" -> S3 lifecycle, Spot instances
- "Real-time" -> Kinesis Data Streams, Flink (NOT Firehose)
- "Near real-time" -> Kinesis Data Firehose
- "Serverless ETL" -> Glue
- "Large-scale Spark" -> EMR
- "Data lake governance" -> Lake Formation
- Read carefully: "NOT" and "EXCEPT" questions

### Common Question Patterns
- "Which service should you use for...?" -> Service selection
- "How to optimize cost for...?" -> Storage classes, Spot, serverless
- "Data pipeline is slow because...?" -> Partitioning, format, data skew
- "How to secure data...?" -> Encryption, IAM, Lake Formation, VPC
- "How to migrate...?" -> DMS, DataSync, Snow Family
- "Real-time vs batch...?" -> Kinesis vs Glue/EMR

## Final Checklist

One week before exam:
- [ ] Review all notes in each domain folder
- [ ] Review cheat sheet thoroughly
- [ ] Retake practice exams (aim for 85%+)
- [ ] Review flagged/weak topics
- [ ] Do hands-on labs for unclear concepts
- [ ] Read through common exam scenarios
- [ ] Get good sleep the night before!

## Additional Resources

### Official AWS
- [DEA-C01 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/examguides/data-engineer-associate-01.html)
- [AWS Skill Builder - Official Practice Questions](https://explore.skillbuilder.aws/learn/course/external/view/elearning/16985/)
- [AWS Data Engineer Certification Page](https://aws.amazon.com/certification/certified-data-engineer-associate/)

### Courses
- [Stephane Maarek & Frank Kane - AWS Data Engineer Associate (Udemy)](https://www.udemy.com/course/aws-data-engineer/)

### Practice Exams
- [Tutorials Dojo - DEA-C01 Practice Exams](https://tutorialsdojo.com/courses/aws-certified-data-engineer-associate-dea-c01-practice-exams/)
- [Tutorials Dojo - Study Guide eBook (300+ pages)](https://portal.tutorialsdojo.com/product/study-guide-ebook-aws-certified-data-engineer-associate-dea-c01/)

### Cheat Sheets
- [MyDataEngineering.com - DEA Cheat Sheet](https://mydataengineering.com/posts/AWSDataEngineerCert/)

Good luck with your AWS DEA certification!
