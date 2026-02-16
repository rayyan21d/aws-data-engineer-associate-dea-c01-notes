# AWS Data Engineer Associate (DEA-C01) Certification Notes

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Certification](https://img.shields.io/badge/AWS-DEA--C01-orange.svg)](https://aws.amazon.com/certification/certified-data-engineer-associate/)

> Comprehensive, exam-focused study notes for the **AWS Certified Data Engineer - Associate (DEA-C01)** certification exam.

## Overview

This repository contains concise, exam-focused study notes for the AWS Data Engineer Associate certification. All content is optimized for efficient studying with:
- **Brief, scannable notes** - No lengthy explanations
- **Exam-focused content** - Prioritizes exam-relevant information
- **Visual organization** - Tables, comparisons, mermaid diagrams, and quick references
- **Comprehensive coverage** - All 4 exam domains covered
- **381 exam tips** - Tagged and searchable throughout

## Quick Start

**New to this repository?** Start here:
1. Read the [Study Guide](./guides/study-guide.md) for exam overview and study plan
2. Bookmark the [Cheat Sheet](./guides/cheat-sheet.md) for quick reference tables
3. Review [Exam Quick Facts](./guides/extras.md) before exam day
4. Work through topics in the [Structure](#structure) section below
5. Track your progress using the [Study Progress](#study-progress) checklist

## Structure

### Analytics (Domain 1: Data Ingestion & Transformation)
- [Amazon Athena](./analytics/amazon-athena.md) - Serverless SQL queries on S3
- [Amazon EMR](./analytics/amazon-emr.md) - Managed Spark/Hadoop clusters
- [AWS Glue](./analytics/aws-glue.md) - Serverless ETL, Data Catalog, Crawlers
- [AWS Lake Formation](./analytics/aws-lake-formation.md) - Data lake governance & security
- [Amazon Kinesis Data Streams](./analytics/amazon-kinesis-streams.md) - Real-time data streaming
- [Amazon Kinesis Data Firehose](./analytics/amazon-kinesis-firehose.md) - Near real-time delivery to destinations
- [Amazon Managed Apache Flink](./analytics/amazon-managed-flink.md) - Real-time stream processing
- [Amazon MSK](./analytics/amazon-msk.md) - Managed Apache Kafka
- [Amazon OpenSearch](./analytics/amazon-opensearch.md) - Search & log analytics
- [Amazon QuickSight](./analytics/amazon-quicksight.md) - BI dashboards & visualization

### Databases (Domain 2: Data Store Management)
- [Amazon RDS](./databases/amazon-rds.md) - Managed relational databases
- [Amazon Aurora](./databases/amazon-aurora.md) - High-performance MySQL/PostgreSQL
- [Amazon DynamoDB](./databases/amazon-dynamodb.md) - Managed NoSQL key-value store
- [Amazon Redshift](./databases/amazon-redshift.md) - Petabyte-scale data warehouse
- [Amazon DocumentDB](./databases/amazon-documentdb.md) - MongoDB-compatible document DB
- [Amazon Keyspaces](./databases/amazon-keyspaces.md) - Managed Apache Cassandra
- [Amazon MemoryDB](./databases/amazon-memorydb.md) - Redis-compatible in-memory DB
- [Amazon Neptune](./databases/amazon-neptune.md) - Managed graph database

### Storage
- [Amazon S3](./storage/amazon-s3.md) - Object storage (data lake foundation)
- [Amazon EBS](./storage/amazon-ebs.md) - Block storage for EC2
- [Amazon EFS](./storage/amazon-efs.md) - Managed file system (NFS)
- [AWS Backup](./storage/aws-backup.md) - Centralized backup management

### Compute
- [Amazon EC2](./compute/amazon-ec2.md) - Virtual servers
- [AWS Lambda](./compute/aws-lambda.md) - Serverless compute
- [AWS Batch](./compute/aws-batch.md) - Managed batch processing
- [AWS SAM](./compute/aws-sam.md) - Serverless Application Model
- [Amazon ECR](./compute/amazon-ecr.md) - Container image registry
- [Amazon ECS](./compute/amazon-ecs.md) - Container orchestration
- [Amazon EKS](./compute/amazon-eks.md) - Managed Kubernetes

### Integration & Orchestration
- [Amazon AppFlow](./integration/amazon-appflow.md) - SaaS data integration
- [Amazon EventBridge](./integration/amazon-eventbridge.md) - Serverless event bus
- [Amazon MWAA](./integration/amazon-mwaa.md) - Managed Apache Airflow
- [Amazon SNS](./integration/amazon-sns.md) - Pub/sub messaging
- [Amazon SQS](./integration/amazon-sqs.md) - Message queuing
- [AWS Step Functions](./integration/aws-step-functions.md) - Workflow orchestration
- [AWS Data Exchange](./integration/aws-data-exchange.md) - Third-party data marketplace
- [Amazon API Gateway](./integration/amazon-api-gateway.md) - Managed API service

### Migration & Transfer
- [AWS DMS](./migration/aws-dms.md) - Database Migration Service
- [AWS DataSync](./migration/aws-datasync.md) - Data transfer service
- [AWS Snow Family](./migration/aws-snow-family.md) - Physical data transfer devices
- [AWS Transfer Family](./migration/aws-transfer-family.md) - Managed SFTP/FTPS
- [AWS Application Discovery](./migration/aws-application-discovery.md) - Migration planning
- [AWS Application Migration](./migration/aws-application-migration.md) - Lift-and-shift migration

### Networking
- [VPC](./networking/vpc.md) - Virtual Private Cloud
- [AWS Direct Connect](./networking/aws-direct-connect.md) - Dedicated network connection
- [AWS PrivateLink](./networking/aws-privatelink.md) - Private service connectivity
- [Amazon Route 53](./networking/amazon-route53.md) - Managed DNS

### Security (Domain 4: Data Security & Governance)
- [AWS IAM](./security/aws-iam.md) - Identity & Access Management
- [AWS KMS](./security/aws-kms.md) - Key Management Service
- [AWS Secrets Manager](./security/aws-secrets-manager.md) - Secrets management
- [AWS WAF & Shield](./security/aws-waf-shield.md) - Web application firewall & DDoS protection
- [Amazon Macie](./security/amazon-macie.md) - PII discovery in S3

### Management & Monitoring (Domain 3: Data Operations)
- [Amazon CloudWatch](./management/amazon-cloudwatch.md) - Monitoring & observability
- [AWS CloudTrail](./management/aws-cloudtrail.md) - API call auditing
- [AWS Config](./management/aws-config.md) - Resource configuration tracking
- [AWS CloudFormation](./management/aws-cloudformation.md) - Infrastructure as Code
- [Amazon Grafana](./management/amazon-grafana.md) - Managed Grafana dashboards
- [AWS Systems Manager](./management/aws-systems-manager.md) - Parameter Store & management
- [AWS Well-Architected](./management/aws-well-architected.md) - Architecture review
- [AWS Cost Management](./management/aws-cost-management.md) - Budgets & Cost Explorer
- [Amazon SageMaker](./management/amazon-sagemaker.md) - Machine learning service

### Developer Tools
- [AWS Developer Tools](./developer-tools/aws-developer-tools.md) - CLI, Cloud9, CDK
- [AWS Code Services](./developer-tools/aws-code-services.md) - CodePipeline, CodeBuild, CodeDeploy, CodeCommit

### Quick References
- [Study Guide](./guides/study-guide.md) - **START HERE!** Exam strategy & study plan
- [Cheat Sheet](./guides/cheat-sheet.md) - Quick reference tables for all services
- [Exam Quick Facts](./guides/extras.md) - Last-minute review facts & mnemonics
- [Template](./guides/TEMPLATE.md) - Template for creating new notes

## Study Progress

### Domain 1: Data Ingestion & Transformation (34%)
- [ ] AWS Glue (ETL, Data Catalog, Crawlers, Bookmarks)
- [ ] Amazon Kinesis Data Streams (Real-time streaming)
- [ ] Amazon Kinesis Data Firehose (Near real-time delivery)
- [ ] Amazon Managed Apache Flink (Stream processing)
- [ ] Amazon MSK (Managed Kafka)
- [ ] Amazon EMR (Spark/Hadoop)
- [ ] AWS Step Functions (Workflow orchestration)
- [ ] Amazon MWAA (Managed Airflow)
- [ ] AWS Lambda (Serverless compute)
- [ ] AWS Batch (Batch processing)
- [ ] Amazon AppFlow (SaaS integration)

### Domain 2: Data Store Management (26%)
- [ ] Amazon S3 (Object storage, data lake)
- [ ] Amazon Redshift (Data warehouse)
- [ ] Amazon DynamoDB (NoSQL)
- [ ] Amazon RDS / Aurora (Relational)
- [ ] Amazon Athena (Serverless SQL)
- [ ] AWS Lake Formation (Data lake governance)
- [ ] Amazon OpenSearch (Search & analytics)
- [ ] Amazon QuickSight (BI dashboards)
- [ ] Other databases (DocumentDB, Neptune, Keyspaces, MemoryDB)

### Domain 3: Data Operations & Support (22%)
- [ ] Amazon CloudWatch (Monitoring)
- [ ] AWS CloudTrail (Auditing)
- [ ] AWS Config (Resource compliance)
- [ ] Amazon EventBridge (Event-driven)
- [ ] AWS DMS (Database migration)
- [ ] AWS DataSync / Snow Family (Data transfer)
- [ ] CI/CD (CodePipeline, CodeBuild, CodeDeploy)
- [ ] Infrastructure as Code (CloudFormation, CDK, SAM)

### Domain 4: Data Security & Governance (18%)
- [ ] AWS IAM (Access management)
- [ ] AWS KMS (Encryption)
- [ ] VPC (Network security)
- [ ] AWS Lake Formation (Fine-grained access control)
- [ ] Amazon Macie (PII detection)
- [ ] AWS Secrets Manager (Secrets rotation)

## Exam Domains

| Domain | Weight | Key Focus Areas |
|--------|--------|----------------|
| **Data Ingestion & Transformation** | 34% | Glue, Kinesis, EMR, MSK, Flink, Step Functions, MWAA |
| **Data Store Management** | 26% | S3, Redshift, DynamoDB, RDS/Aurora, Athena, Lake Formation |
| **Data Operations & Support** | 22% | CloudWatch, CloudTrail, EventBridge, DMS, CI/CD, IaC |
| **Data Security & Governance** | 18% | IAM, KMS, VPC, Lake Formation, Macie, Secrets Manager |

## About Code Examples

Code blocks in these notes are for:
- **Conceptual understanding** - Illustrate how services work
- **Parameter reference** - Show configuration options from exam scenarios
- **NOT for memorization** - Focus on concepts, not syntax

## Tags

- `#core` - Core exam topic (must know)
- `#exam-tip` - Exam-specific insight
- `#hands-on` - Practice/lab required
- `#gotcha` - Common pitfall
- `#important` - High priority

## Repository Stats

- **Total Notes:** 67 comprehensive markdown files
- **Total Lines:** 7,665 lines of exam-focused content
- **Exam Tips:** 381 `#exam-tip` tags throughout
- **Coverage:** All 4 AWS DEA-C01 exam domains (100%)
- **Services Covered:** 60+ AWS services
  - Analytics: Athena, EMR, Glue, Lake Formation, Kinesis (Streams, Firehose), Flink, MSK, OpenSearch, QuickSight
  - Databases: RDS, Aurora, DynamoDB, Redshift, DocumentDB, Keyspaces, MemoryDB, Neptune
  - Storage: S3, EBS, EFS, Backup
  - Compute: EC2, Lambda, Batch, SAM, ECR, ECS, EKS
  - Integration: AppFlow, EventBridge, MWAA, SNS, SQS, Step Functions, Data Exchange, API Gateway
  - Migration: DMS, DataSync, Snow Family, Transfer Family, Application Discovery, Application Migration
  - Networking: VPC, Direct Connect, PrivateLink, Route 53
  - Security: IAM, KMS, Secrets Manager, WAF, Shield, Macie
  - Management: CloudWatch, CloudTrail, Config, CloudFormation, Grafana, Systems Manager, Well-Architected, Budgets, Cost Explorer, SageMaker

## Project Structure

```
aws-data-engineer-associate-notes/
├── CLAUDE.md                            # Repository guidance for AI
├── README.md                            # This file
│
├── analytics/                           # Streaming, ETL, Querying, BI
│   ├── amazon-athena.md
│   ├── amazon-emr.md
│   ├── aws-glue.md
│   ├── aws-lake-formation.md
│   ├── amazon-kinesis-streams.md
│   ├── amazon-kinesis-firehose.md
│   ├── amazon-managed-flink.md
│   ├── amazon-msk.md
│   ├── amazon-opensearch.md
│   └── amazon-quicksight.md
│
├── databases/                           # Relational, NoSQL, Warehouse
│   ├── amazon-rds.md
│   ├── amazon-aurora.md
│   ├── amazon-dynamodb.md
│   ├── amazon-redshift.md
│   ├── amazon-documentdb.md
│   ├── amazon-keyspaces.md
│   ├── amazon-memorydb.md
│   └── amazon-neptune.md
│
├── storage/                             # Object, Block, File Storage
│   ├── amazon-s3.md
│   ├── amazon-ebs.md
│   ├── amazon-efs.md
│   └── aws-backup.md
│
├── compute/                             # Compute & Containers
│   ├── amazon-ec2.md
│   ├── aws-lambda.md
│   ├── aws-batch.md
│   ├── aws-sam.md
│   ├── amazon-ecr.md
│   ├── amazon-ecs.md
│   └── amazon-eks.md
│
├── integration/                         # Messaging & Orchestration
│   ├── amazon-appflow.md
│   ├── amazon-eventbridge.md
│   ├── amazon-mwaa.md
│   ├── amazon-sns.md
│   ├── amazon-sqs.md
│   ├── aws-step-functions.md
│   ├── aws-data-exchange.md
│   └── amazon-api-gateway.md
│
├── migration/                           # Data Transfer & Migration
│   ├── aws-dms.md
│   ├── aws-datasync.md
│   ├── aws-snow-family.md
│   ├── aws-transfer-family.md
│   ├── aws-application-discovery.md
│   └── aws-application-migration.md
│
├── networking/                          # VPC & Connectivity
│   ├── vpc.md
│   ├── aws-direct-connect.md
│   ├── aws-privatelink.md
│   └── amazon-route53.md
│
├── security/                            # Identity & Protection
│   ├── aws-iam.md
│   ├── aws-kms.md
│   ├── aws-secrets-manager.md
│   ├── aws-waf-shield.md
│   └── amazon-macie.md
│
├── management/                          # Monitoring & Governance
│   ├── amazon-cloudwatch.md
│   ├── aws-cloudtrail.md
│   ├── aws-config.md
│   ├── aws-cloudformation.md
│   ├── amazon-grafana.md
│   ├── aws-systems-manager.md
│   ├── aws-well-architected.md
│   ├── aws-cost-management.md
│   └── amazon-sagemaker.md
│
├── developer-tools/                     # Dev Tools & CI/CD
│   ├── aws-developer-tools.md
│   └── aws-code-services.md
│
├── guides/                              # Study Resources
│   ├── study-guide.md                   # START HERE!
│   ├── cheat-sheet.md                   # Quick reference
│   ├── extras.md                        # Exam quick facts
│   └── TEMPLATE.md                      # Template for new notes
│
└── .claude/                             # AI Assistant Rules
    └── instructions.md
```

## External Resources

- [AWS Data Engineer Associate Exam Guide](https://aws.amazon.com/certification/certified-data-engineer-associate/)
- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Skill Builder](https://skillbuilder.aws/) - Official practice exams
- [Udemy - Stephane Maarek's Course](https://www.udemy.com/course/aws-data-engineer/)

## License

MIT License - Feel free to use these notes for your own exam preparation!

---

**Good luck with your certification journey!**

If you find these notes helpful, please star this repository.
