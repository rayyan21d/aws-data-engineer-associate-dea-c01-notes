# Amazon API Gateway

**Tags:** `#core` `#exam-tip`

Fully managed service for creating, publishing, maintaining, and securing **APIs at any scale**. Acts as the "front door" for applications to access backend data and services.

## API Types `#exam-tip`

| Type | Protocol | Use Case |
|---|---|---|
| **REST API** | HTTP | Traditional request/response, full features |
| **HTTP API** | HTTP | Simpler, lower cost, lower latency |
| **WebSocket API** | WebSocket | Real-time bidirectional communication |

## Key Integrations `#core`

| Backend | Use Case |
|---|---|
| **AWS Lambda** | Serverless compute — most common |
| **Amazon Kinesis** | Data ingestion to streams |
| **Amazon DynamoDB** | Direct DB operations |
| **Amazon SQS** | Queue messages |
| **AWS Step Functions** | Start workflow executions |
| **HTTP endpoints** | On-premises or ALB backends |
| **Any AWS service** | Via AWS service integration |

## Authentication & Authorization `#exam-tip`

| Method | Best For |
|---|---|
| **IAM Roles/Policies** | Internal AWS applications, cross-account |
| **Amazon Cognito User Pools** | External users (mobile, web apps) |
| **Lambda Authorizer** | Custom auth logic (JWT, OAuth, etc.) |
| **API Keys** | Simple access control + usage plans |

## Caching `#exam-tip`

- **API caching** stores endpoint responses
- **Default TTL**: 300 seconds (max 3600 seconds)
- **TTL = 0**: Caching disabled
- Reduces backend calls, improves latency, lowers costs

## Deployment Strategies `#exam-tip`

| Strategy | Description |
|---|---|
| **Canary Release** | Deploy to small % of traffic first, then roll out |
| **Stages** | Deploy to dev/staging/prod stages |
| **Versioning** | v1, v2, etc. for backward compatibility |

## Throttling & Limits

- Uses **token bucket algorithm**
- Controls **steady-state** rate and **burst** requests
- Prevents backend overload
- Default: 10,000 requests/sec, 5,000 burst

## Endpoint Types `#exam-tip`

| Type | Details |
|---|---|
| **Edge-Optimized** | Routed through CloudFront. Cert must be in **us-east-1** |
| **Regional** | For clients in same region. Cert in API Gateway region |
| **Private** | Accessible only within VPC via VPC endpoint |

## Custom Domain Names
- HTTPS via **AWS Certificate Manager (ACM)**
- Configure **CNAME** or **A-alias** in **Route 53**
- Edge-optimized: ACM cert in **us-east-1**
- Regional: ACM cert in **same region**

## Common Patterns for Data Engineering `#exam-tip`

| Pattern | Architecture |
|---|---|
| **Serverless ingestion** | API Gateway → Lambda → S3/DynamoDB |
| **Streaming ingestion** | API Gateway → Kinesis Data Streams |
| **Queue-based** | API Gateway → SQS → Lambda |
| **Orchestration** | API Gateway → Step Functions |

## Exam Tips `#exam-tip`

- **"Serverless API"** or **"REST API for data ingestion"** → API Gateway + Lambda
- **"Real-time bidirectional"** → WebSocket API
- **"Throttle requests"** → API Gateway throttling (token bucket)
- **"Canary deployment"** for APIs → API Gateway canary release
- **Edge-Optimized** = CloudFront, cert in **us-east-1**
- **Cognito** for external user auth, **IAM** for internal/cross-account
- **Lambda Authorizer** for custom auth logic

## Gotchas `#gotcha`

- **29 second timeout** for integration (Lambda must respond within this)
- **10 MB payload limit** for REST APIs
- Edge-Optimized cert **must** be in us-east-1 (even if API is elsewhere)
- HTTP API is cheaper but has fewer features than REST API
- API keys alone are **NOT sufficient** for authorization — use with usage plans
- WebSocket APIs have **different pricing** than REST/HTTP APIs

## Related Topics
- [AWS Lambda](../compute/aws-lambda.md) - Primary serverless backend
- [Amazon DynamoDB](../databases/amazon-dynamodb.md) - NoSQL integration
- [AWS IAM](../security/aws-iam.md) - Authentication & authorization
