# AWS Developer Tools

**Tags:** `#core` `#exam-tip`

**AWS CLI**, **AWS Cloud9**, and **AWS CDK** are foundational developer tools for interacting with, developing on, and provisioning AWS infrastructure programmatically.

---

## AWS CLI `#core`

The **AWS Command Line Interface (CLI)** enables direct interaction with AWS service APIs from a command-line shell.

### Key Features
- **Direct API access** to all AWS public service APIs
- **Open-source** tool ([GitHub](https://github.com/aws/aws-cli))
- **Scripting & automation** -- automate repetitive tasks (EC2 launches, S3 management, IAM configuration)
- **SSH access** to EC2 instances directly from terminal
- **Alternative to Console** -- ideal for automation, CI/CD, and headless environments

### Common CLI Patterns `#exam-tip`

```bash
# Configure credentials
aws configure

# S3 operations
aws s3 cp localfile.txt s3://bucket-name/
aws s3 sync ./local-dir s3://bucket-name/prefix/

# Lambda invocation
aws lambda invoke --function-name my-func output.json

# Glue job management
aws glue start-job-run --job-name my-etl-job

# IAM role assumption (cross-account)
aws sts assume-role --role-arn arn:aws:iam::123456789012:role/RoleName
```

### CLI Credential Resolution Order `#exam-tip`
1. **Command-line options** (`--region`, `--profile`)
2. **Environment variables** (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`)
3. **CLI credential file** (`~/.aws/credentials`)
4. **CLI config file** (`~/.aws/config`)
5. **Container credentials** (ECS task role)
6. **Instance profile** (EC2 instance role)

---

## AWS Cloud9 `#core`

**AWS Cloud9** is a cloud-based IDE accessible from any web browser with built-in AWS tooling.

### Key Features
- **Browser-based IDE** -- code editor, terminal, and debugger in one
- **Preconfigured** with AWS SDKs, CLI, and SAM CLI
- **Real-time collaboration** -- pair programming with team members
- **Multi-language support** -- Python, JavaScript, PHP, Ruby, Go, and more
- **Built-in terminal** -- run AWS CLI commands directly
- **Runs on EC2** -- managed instance or connect to existing instance

### Use Cases `#exam-tip`
- **Serverless development** -- tight integration with Lambda and SAM
- **Remote development** -- no local setup required
- **Team collaboration** -- shared environments for real-time coding
- **Quick prototyping** -- preconfigured tools for rapid development

> **Note:** Cloud9 environments run on EC2 instances; costs include EC2 instance charges.

---

## AWS CDK `#core`

The **AWS Cloud Development Kit (CDK)** defines cloud infrastructure using familiar programming languages, which compiles to **CloudFormation** templates.

### Key Features
- **Supported languages:** TypeScript, JavaScript, Python, Java, C#/.NET, Go
- **Constructs** -- reusable, high-level components representing AWS resources
- **Compiles to CloudFormation** -- generates JSON/YAML templates under the hood
- **Deploy infra + app code together** -- ideal for Lambda functions, ECS/EKS containers
- **Supports all AWS services** -- full flexibility over infrastructure

### Construct Levels `#exam-tip`
| Level | Name | Description |
|-------|------|-------------|
| **L1** | CFN Resources | 1:1 mapping to CloudFormation resources (low-level) |
| **L2** | Curated | Higher-level with sensible defaults and helper methods |
| **L3** | Patterns | Multi-resource architectures (e.g., LambdaRestApi) |

### CDK Workflow

```bash
# Initialize a CDK project
cdk init app --language typescript

# Synthesize CloudFormation template
cdk synth

# Deploy stack
cdk deploy

# Compare deployed vs local
cdk diff

# Destroy stack
cdk destroy
```

---

## CDK vs SAM vs CloudFormation `#exam-tip`

| Feature | **AWS CDK** | **AWS SAM** | **AWS CloudFormation** |
|---------|-------------|-------------|------------------------|
| **Type** | Imperative (code) | Declarative (YAML/JSON) | Declarative (YAML/JSON) |
| **Languages** | TypeScript, Python, Java, C#, Go | YAML/JSON only | YAML/JSON only |
| **Scope** | All AWS services | Serverless-focused (Lambda, API GW, DynamoDB) | All AWS services |
| **Abstraction** | High-level constructs | Simplified serverless syntax | Low-level resource definitions |
| **Local Testing** | Limited | `sam local invoke`, `sam local start-api` | None |
| **Learning Curve** | Requires programming skills | Easier for serverless | Steepest -- verbose templates |
| **Best For** | Complex multi-service infra | Quick Lambda/API Gateway setups | Fine-grained resource control |
| **Underlying Engine** | Generates CloudFormation | Extends CloudFormation | Native engine |

### When to Use What `#exam-tip`
- **CloudFormation** -- need full control, compliance templates, existing YAML/JSON skills
- **SAM** -- serverless-only apps, local Lambda testing needed
- **CDK** -- complex infrastructure, want to use programming language, need loops/conditionals

---

## Exam Tips `#exam-tip`

- **CLI credential chain** -- know the resolution order (command line > env vars > credentials file > config > container > instance profile)
- **CDK synth** produces CloudFormation templates -- CDK is NOT a replacement for CloudFormation, it generates it
- **SAM is a CloudFormation extension** -- SAM templates are valid CloudFormation with extra transforms
- **Cloud9 runs on EC2** -- it's not free; you pay for the underlying instance
- **CLI `--dry-run`** -- tests permissions without making actual API calls
- **CLI `--query`** -- uses JMESPath to filter JSON output (useful for scripting)
- **CDK Bootstrapping** -- `cdk bootstrap` must be run once per account/region before first deploy

## Gotchas `#gotcha`

- **CLI pagination** -- some commands return paginated results; use `--no-paginate` or `--page-size` for large datasets
- **CDK context values** -- cached in `cdk.context.json`; stale values can cause drift
- **Cloud9 timeout** -- environments auto-hibernate after inactivity; cost-saving but can lose running processes
- **SAM local ≠ production** -- local testing doesn't replicate IAM permissions or VPC configurations
- **CDK version mismatches** -- all CDK construct libraries must use the same version

## Related Topics
- [AWS CloudFormation](../operations/aws-cloudformation.md)
- [AWS SAM](../operations/aws-sam.md)
- [AWS Code Services](./aws-code-services.md)
- [AWS IAM](../security/aws-iam.md)
- [AWS Lambda](../ingestion-transformation/aws-lambda.md)
