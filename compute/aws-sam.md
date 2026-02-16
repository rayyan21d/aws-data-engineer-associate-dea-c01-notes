# AWS SAM

**Tags:** `#core` `#exam-tip`

Open-source **Infrastructure as Code** framework for building serverless applications. Extends CloudFormation with simplified YAML syntax for Lambda, API Gateway, DynamoDB, and other serverless resources.

## Core Concepts

- **SAM Template** — simplified YAML (extends CloudFormation) defining serverless resources
- **SAM CLI** — build, test, debug, and deploy locally and to AWS
- **SAM Project** — created by `sam init`; contains template + function code

## Key Commands `#exam-tip`

| Command | Purpose |
|---|---|
| `sam init` | Create new SAM project |
| `sam build` | Process template + package code with dependencies |
| `sam deploy` | Upload to S3, create CloudFormation change set, deploy stack |
| `sam local invoke` | Test Lambda function locally (Docker-based) |
| `sam local start-api` | Run API Gateway locally |
| `sam sync` | **Fast sync** — push code changes without full deploy (bypasses CloudFormation) |
| `sam validate` | Validate SAM template |

## Key Features

- **Shorthand YAML** — fewer lines than raw CloudFormation for serverless resources
- **Full CloudFormation compatibility** — supports Outputs, Mappings, Parameters, Resources
- **Local testing** — `sam local invoke` runs Lambda in Docker container locally
- **Local API Gateway** — `sam local start-api` simulates API Gateway
- **CodeDeploy integration** — blue/green deployments for Lambda functions
- **SAM Accelerate** — optimized deployments, reduces iteration latency
- **`sam sync`** — updates Lambda directly without CloudFormation; fastest iteration

## Deployment Flow

```mermaid
flowchart LR
    A[sam init] --> B[Write Lambda Code]
    B --> C[Define SAM Template]
    C --> D[sam build]
    D --> E[sam deploy]
    E --> F[Upload to S3]
    F --> G[CloudFormation Change Set]
    G --> H[Stack Created/Updated]
```

## Debugging & IDE Support

- **SAM CLI Debugging** — simulate Lambda runtime locally, set breakpoints
- **Step-through debugging** via AWS Toolkits for:
  - VS Code, PyCharm, IntelliJ, Cloud9
- **AWS Toolkits** — build, test, debug, deploy Lambda from IDE

## SAM vs CDK vs CloudFormation `#exam-tip`

| Feature | **SAM** | **CDK** | **CloudFormation** |
|---|---|---|---|
| **Focus** | Serverless apps | All AWS infrastructure | All AWS infrastructure |
| **Syntax** | Simplified YAML | Programming languages (TS, Python, Java) | YAML / JSON |
| **Abstraction** | High (serverless) | High (constructs) | Low (raw templates) |
| **Local Testing** | `sam local invoke` ✅ | Limited | None |
| **Deployment** | `sam build` → `sam deploy` | `cdk synth` → `cdk deploy` | Upload template manually |
| **Learning Curve** | Easy (serverless) | Medium (programming) | Steep (verbose templates) |
| **Use Case** | Lambda + API Gateway + DynamoDB | Complex, dynamic infra | Any AWS infrastructure |

### When to Choose `#exam-tip`

- **SAM** → serverless apps (Lambda, API Gateway, DynamoDB); need local testing
- **CDK** → complex infrastructure with programming logic (loops, conditions)
- **CloudFormation** → full control, existing templates, non-serverless workloads

## Supported Services

Lambda, API Gateway, DynamoDB, Step Functions, S3, SNS, SQS, EventBridge, Kinesis, CloudFormation, CodeDeploy, IAM

## Exam Tips `#exam-tip`

- **SAM = serverless IaC** with simplified YAML syntax
- **`sam local invoke`** = test Lambda locally in Docker
- **`sam sync`** = fastest iteration (bypasses CloudFormation for code-only changes)
- SAM templates **compile to CloudFormation** — full compatibility
- **CodeDeploy integration** enables blue/green Lambda deployments
- **SAM vs CDK:** SAM = serverless-focused YAML; CDK = programming languages for all infra
- Know the **command flow:** `sam init` → `sam build` → `sam deploy`

## Gotchas `#gotcha`

- **Serverless only** — not suitable for EC2, ECS, or non-serverless resources
- **YAML syntax** — no programming logic (loops/conditionals); use CDK for that
- **Docker required** for `sam local invoke` — must have Docker installed locally
- **`sam sync` bypasses CloudFormation** — stack may drift from actual state
- SAM template is **still CloudFormation** under the hood — CloudFormation limits apply
- **Limited to serverless resources** — can't replace CloudFormation for complex infra

## Related Topics

- [AWS Lambda](./aws-lambda.md) — Serverless compute
- [AWS CloudFormation](../management/aws-cloudformation.md) — Infrastructure as Code
- [AWS CDK](../developer-tools/aws-developer-tools.md) — IaC with programming languages
