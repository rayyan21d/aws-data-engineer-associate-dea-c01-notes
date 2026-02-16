# AWS CloudFormation

**Tags:** `#core` `#exam-tip`

**AWS CloudFormation** provisions AWS resources using declarative **Infrastructure as Code (IaC)** templates in **JSON** or **YAML** format. Define desired state; CloudFormation handles creation, ordering, and dependencies.

## Core Concepts

### Stacks
- **Stack** = set of AWS resources created/managed by a single template
- **Stack Creation** — provisions all resources defined in template
- **Stack Updates** — applies changes, handles dependency ordering automatically
- **Stack Deletion** — deletes all resources in the stack `#gotcha`
- **StackSets** — deploy stacks across **multiple accounts and regions** with one template `#exam-tip`

### Template Structure `#exam-tip`
| Section | Purpose |
|---------|---------|
| **Parameters** | User inputs at deploy time |
| **Mappings** | Key-value lookups (e.g., per-environment configs) |
| **Resources** | AWS resources to create (**only required section**) |
| **Outputs** | Values to export (cross-stack references) |
| **Conditions** | Conditional resource creation |

### Mappings
- Key-value pairs for **environment-specific** configurations
- One template → multiple environments (dev/staging/prod)
- Example: EMR cluster size varies by environment

## Key Features

- **Declarative** — specify desired state, not step-by-step process
- **No manual creation** — eliminates human error in resource provisioning
- **Cost tracking** — tag resources per stack, estimate costs before deploy
- **Automation** — create/destroy environments on schedule (e.g., delete dev at night)
- **Reusability** — leverage existing templates from AWS docs or community
- **Custom Resources** — extend to manage non-native resources `#exam-tip`

## CloudFormation vs Other IaC `#exam-tip`

| Feature | **CloudFormation** | **CDK** | **SAM** |
|---------|-------------------|---------|---------|
| **Language** | YAML/JSON | Python, TypeScript, etc. | YAML (extended) |
| **Scope** | All AWS resources | All AWS (generates CFN) | Serverless-focused |
| **Abstraction** | Low-level | High-level constructs | Serverless shortcuts |
| **Use Case** | Full IaC | Developer-friendly IaC | Lambda/API Gateway |

## Exam Tips `#exam-tip`

- **StackSets** = multi-account, multi-region deployments
- Stack deletion removes **all** resources — use **DeletionPolicy: Retain** to keep specific resources
- **Mappings** avoid hardcoding — use `Fn::FindInMap` for environment-specific values
- **Custom Resources** backed by Lambda for unsupported resources
- CloudFormation **drift detection** identifies manual changes outside the template
- **Change Sets** preview updates before applying

## Gotchas `#gotcha`

- Deleting a stack deletes all its resources (unless DeletionPolicy set)
- Circular dependencies cause stack creation failure
- Some resources cannot be updated — require replacement (causes downtime)
- Stack updates can fail mid-way, leaving stack in **UPDATE_ROLLBACK_FAILED** state

## Related Topics
- [AWS CDK](../developer-tools/aws-developer-tools.md) - IaC with programming languages
- [AWS SAM](../compute/aws-sam.md) - Serverless Application Model
- [AWS Systems Manager](./aws-systems-manager.md) - Parameter Store integration
