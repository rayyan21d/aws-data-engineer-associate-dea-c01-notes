# Amazon ECR

**Tags:** `#core` `#exam-tip`

**Amazon Elastic Container Registry (ECR)** is a fully managed Docker container image registry. Stores, manages, and deploys container images with deep integration into **ECS** and **EKS**.

## Key Features

| Feature | Description |
|---|---|
| **Private Repositories** | Secured, IAM-controlled access for internal images |
| **Public Repositories** | Share images via [ECR Public Gallery](https://gallery.ecr.aws) |
| **ECS/EKS Integration** | Seamless image pulls for task definitions and pods |
| **S3-Backed** | Images stored in S3 for high durability and availability |
| **IAM Access Control** | Fine-grained push/pull/manage permissions |
| **Vulnerability Scanning** | Detect known security issues in images |
| **Image Versioning & Tags** | Tag and manage multiple image versions |
| **Lifecycle Policies** | Auto-delete/archive old images based on rules |

## How It Works

```mermaid
graph LR
    A[Developer] -->|docker push| B[Amazon ECR]
    B -->|docker pull| C[Amazon ECS]
    B -->|docker pull| D[Amazon EKS]
    B -->|docker pull| E[AWS Batch]
    B ---|Stored in| F[Amazon S3]
```

## Image Lifecycle Policies `#exam-tip`

- Auto-manage image lifecycle based on **age**, **tags**, or **count**
- Delete untagged or outdated images to optimize costs
- Example: Keep only last 10 tagged images; delete untagged after 7 days

## Security

- **IAM Policies** - Control who can push, pull, and manage images
- **Encryption** - Images encrypted at rest using **AWS KMS**
- **Vulnerability Scanning** - On-push or on-demand scanning
- **Cross-Account Access** - Share repositories via resource-based policies

## Exam Tips `#exam-tip`

- ECR = **managed Docker registry** for AWS container services
- Images backed by **S3** for durability
- **Lifecycle policies** automate image cleanup and cost optimization
- ECR integrates natively with **ECS**, **EKS**, and **Batch**
- Use **IAM** for access control (not Docker Hub credentials)
- **Vulnerability scanning** helps meet security compliance

## Gotchas `#gotcha`

- ECR images are **region-specific**; replicate cross-region if needed
- Public repositories visible to **everyone**; use private for sensitive images
- Lifecycle policies only manage images in ECR (not running containers)

## Related Topics

- [Amazon ECS](./amazon-ecs.md)
- [Amazon EKS](./amazon-eks.md)
- [AWS Batch](./aws-batch.md)
