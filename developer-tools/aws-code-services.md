# AWS Code Services

**Tags:** `#core` `#exam-tip`

AWS provides a suite of fully managed CI/CD services -- **CodeCommit** (source), **CodeBuild** (build), **CodeDeploy** (deploy), and **CodePipeline** (orchestration) -- that together automate software delivery.

---

## CI/CD Pipeline Overview

```mermaid
graph LR
    A[CodeCommit<br/>Source Control] -->|trigger| B[CodeBuild<br/>Build & Test]
    B -->|artifact| C[CodeDeploy<br/>Deploy]
    D[CodePipeline] -.->|orchestrates| A
    D -.->|orchestrates| B
    D -.->|orchestrates| C

    style A fill:#f9a825,stroke:#333,color:#000
    style B fill:#42a5f5,stroke:#333,color:#000
    style C fill:#66bb6a,stroke:#333,color:#000
    style D fill:#ab47bc,stroke:#333,color:#fff
```

**CodePipeline** orchestrates the entire flow: source changes in **CodeCommit** trigger **CodeBuild** to compile/test, then **CodeDeploy** pushes to production.

---

## AWS CodeCommit `#core`

**AWS CodeCommit** is a fully managed, Git-based source control service for hosting private repositories.

> **Important:** CodeCommit is being phased out. No new customers after July 25, 2024. AWS recommends migrating to **GitHub** or other Git providers.

### Key Features
- **Private Git repositories** -- secure, scalable, highly available
- **IAM integration** -- fine-grained access control (user/role-level permissions)
- **Encryption** -- at rest (AWS KMS) and in transit (HTTPS/SSH)
- **Event notifications** -- triggers via SNS, Lambda, or CloudWatch Events
- **Pull requests** -- code review workflows with approval rules

### Authentication Methods `#exam-tip`
| Method | Protocol | Details |
|--------|----------|---------|
| **HTTPS (Git credentials)** | HTTPS | IAM-generated username/password |
| **SSH keys** | SSH | Upload public key to IAM user |
| **AWS CLI credential helper** | HTTPS | Uses IAM credentials directly |

---

## AWS CodeBuild `#core`

**AWS CodeBuild** is a fully managed, serverless build service that compiles code, runs tests, and produces deployment-ready artifacts.

### Key Features
- **Fully managed** -- no servers to provision or manage
- **Auto-scaling** -- scales automatically to handle concurrent builds
- **Pay-per-use** -- charged only for build minutes consumed
- **`buildspec.yml`** -- defines build commands, phases, and artifacts
- **Docker support** -- custom build environments via Docker images
- **VPC access** -- builds can access resources inside a VPC

### buildspec.yml Structure `#exam-tip`

```yaml
version: 0.2
phases:
  install:
    runtime-versions:
      python: 3.11
    commands:
      - pip install -r requirements.txt
  pre_build:
    commands:
      - echo "Running tests..."
      - pytest
  build:
    commands:
      - echo "Building artifact..."
      - zip -r app.zip .
  post_build:
    commands:
      - echo "Build complete"
artifacts:
  files:
    - app.zip
cache:
  paths:
    - '/root/.cache/pip/**/*'
```

### Build Phases
1. **SUBMITTED** -- build queued
2. **PROVISIONING** -- environment setup
3. **DOWNLOAD_SOURCE** -- pulling source code
4. **INSTALL** -- install dependencies
5. **PRE_BUILD** -- pre-build commands (tests, linting)
6. **BUILD** -- main build commands
7. **POST_BUILD** -- post-build commands (notifications, cleanup)
8. **UPLOAD_ARTIFACTS** -- store output artifacts (S3)
9. **FINALIZING** -- cleanup

---

## AWS CodeDeploy `#core`

**AWS CodeDeploy** automates application deployments to **EC2**, **Lambda**, **ECS**, and **on-premises** servers.

### Key Features
- **Multi-target** -- EC2, Lambda, ECS, on-premises servers
- **Deployment strategies** -- rolling, blue/green, in-place, canary
- **Rollback** -- automatic rollback on failure or CloudWatch alarm
- **`appspec.yml`** -- defines deployment actions and lifecycle hooks
- **CodeDeploy Agent** -- required on EC2/on-premises instances

### Deployment Strategies `#exam-tip`

| Strategy | Target | How It Works | Downtime |
|----------|--------|--------------|----------|
| **In-Place (Rolling)** | EC2, On-Prem | Updates instances in batches | Brief per batch |
| **Blue/Green** | EC2, ECS | Spins up new environment, shifts traffic | Zero |
| **Canary** | Lambda, ECS | Routes % of traffic to new version first | Zero |
| **Linear** | Lambda, ECS | Shifts traffic in equal increments | Zero |
| **All-at-Once** | Lambda | Shifts 100% traffic immediately | Zero (Lambda) |

### appspec.yml Lifecycle Hooks (EC2) `#exam-tip`

```
BeforeInstall → Install → AfterInstall → ApplicationStart → ValidateService
```

- **BeforeInstall** -- pre-installation scripts (backup, cleanup)
- **AfterInstall** -- post-installation tasks (config, permissions)
- **ApplicationStart** -- start application services
- **ValidateService** -- verify deployment health

---

## AWS CodePipeline `#core`

**AWS CodePipeline** is a fully managed CI/CD orchestration service that automates build, test, and deploy workflows.

### Key Features
- **End-to-end automation** -- orchestrates source → build → test → deploy
- **Multi-source support** -- CodeCommit, GitHub, S3, Bitbucket, ECR
- **Stage-based** -- define sequential or parallel stages with actions
- **Manual approvals** -- gate deployments with human review (SNS notifications)
- **Cross-region/cross-account** -- deploy to multiple accounts and regions
- **CloudWatch Events** -- trigger pipelines on schedule or events

### Pipeline Structure `#exam-tip`

```
Pipeline
├── Stage 1: Source (CodeCommit / GitHub / S3)
│   └── Action: PollForSourceChanges
├── Stage 2: Build (CodeBuild)
│   └── Action: Build & Test
├── Stage 3: Approval (Manual)
│   └── Action: SNS notification → Human review
└── Stage 4: Deploy (CodeDeploy / CloudFormation / ECS)
    └── Action: Deploy to production
```

### Artifact Flow
- Each stage produces/consumes **artifacts** stored in **S3**
- Artifacts pass between stages via the pipeline's **artifact bucket**
- **Input artifacts** -- consumed by an action
- **Output artifacts** -- produced by an action, passed to next stage

---

## Service Comparison `#exam-tip`

| Feature | **CodeCommit** | **CodeBuild** | **CodeDeploy** | **CodePipeline** |
|---------|----------------|---------------|----------------|------------------|
| **Purpose** | Source control | Build & test | Deploy | Orchestration |
| **Type** | Git repository | Build service | Deployment service | Pipeline service |
| **Config File** | N/A | `buildspec.yml` | `appspec.yml` | Pipeline JSON/YAML |
| **Pricing** | Per active user | Per build minute | Free for EC2; per Lambda/ECS deploy | Per active pipeline/month |
| **Targets** | N/A | N/A | EC2, Lambda, ECS, On-Prem | All Code* services + third-party |
| **Managed** | Fully managed | Serverless | Agent-based (EC2) / Managed (Lambda) | Fully managed |
| **Status** | Deprecated (new) | Active | Active | Active |

---

## Common Integration Patterns `#exam-tip`

### GitHub as Source (replacing CodeCommit)
- CodePipeline supports **GitHub v2 connections** (via AWS CodeStar Connections)
- GitHub Actions can also replace CodeBuild

### CloudFormation Deployments
- CodePipeline can deploy via **CloudFormation actions** (create/update stacks)
- Common for infrastructure changes alongside application code

### Multi-Account Deployments
- Use **cross-account roles** in CodePipeline
- Deploy to dev → staging → production across separate AWS accounts

---

## Exam Tips `#exam-tip`

- **`buildspec.yml`** = CodeBuild, **`appspec.yml`** = CodeDeploy -- know which file belongs to which service
- **Blue/Green** deployment is the safest strategy -- instant rollback by switching traffic back
- **CodePipeline** is the orchestrator -- it doesn't build or deploy itself
- **CodeCommit is deprecated** -- expect exam questions to reference GitHub integration
- **Manual approval** stages use **SNS** for notifications
- **Cross-account deployments** require IAM roles in target accounts
- **CodeBuild can run inside a VPC** -- needed when build needs access to RDS, ElastiCache, etc.
- **Lambda deployments** use **traffic shifting** (canary/linear) via CodeDeploy + alias

## Gotchas `#gotcha`

- **CodeDeploy Agent** must be installed and running on EC2/on-premises targets -- Lambda/ECS don't need it
- **buildspec.yml must be in repo root** by default (or specify path in CodeBuild project config)
- **CodePipeline artifacts** are stored in S3 -- ensure bucket policy and KMS key access are correct
- **CodeDeploy rollback** creates a NEW deployment (not a revert) -- it re-deploys the last known good revision
- **Pipeline execution** -- a new commit while pipeline is running queues the next execution (doesn't cancel current)
- **CodeCommit triggers** -- max 10 triggers per repository

## Related Topics
- [AWS Developer Tools](./aws-developer-tools.md)
- [AWS CloudFormation](../operations/aws-cloudformation.md)
- [AWS Lambda](../ingestion-transformation/aws-lambda.md)
- [Amazon ECS](../compute/amazon-ecs.md)
- [Amazon S3](../data-store/amazon-s3.md)
- [AWS IAM](../security/aws-iam.md)
