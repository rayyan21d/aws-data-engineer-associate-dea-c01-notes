# AWS Data Engineer Associate Notes - Repository Guide

This repository contains study notes for the **AWS Certified Data Engineer - Associate (DEA-C01)** certification exam.

## For AI Assistants

**READ THIS FIRST:** All detailed instructions for working with this repository are in:

**[`.claude/instructions.md`](./.claude/instructions.md)** - Complete AI assistant guidelines

That file contains:
- Repository structure and organization (11-folder layout)
- Git workflow rules (NEVER auto-commit)
- README.md update requirements (MANDATORY after content changes)
- Content style and formatting guidelines
- Autonomous reorganization permissions
- File management and cross-referencing rules
- Exam-focused content priorities
- Response patterns for user queries

## Quick Reference for AI

### Current Structure
```
Repository Organization:
├── analytics/        (10 files) - Streaming, ETL, querying, BI
├── databases/        (8 files)  - RDS, Aurora, DynamoDB, Redshift, etc.
├── storage/          (4 files)  - S3, EBS, EFS, Backup
├── compute/          (7 files)  - EC2, Lambda, Batch, Containers
├── integration/      (8 files)  - AppFlow, EventBridge, MWAA, SQS, SNS, etc.
├── migration/        (6 files)  - DMS, DataSync, Snow Family, etc.
├── networking/       (4 files)  - VPC, Direct Connect, PrivateLink, Route 53
├── security/         (5 files)  - IAM, KMS, Secrets Manager, WAF, Macie
├── management/       (9 files)  - CloudWatch, CloudTrail, Config, etc.
├── developer-tools/  (2 files)  - Dev tools, CI/CD
└── guides/           (4 files)  - Study guide, cheat sheet, extras, template
```

### Critical Rules (Full details in .claude/instructions.md)

1. **NEVER commit automatically** - Only suggest commit messages
2. **ALWAYS update README.md** after modifying content files
3. **Use folder structure** - Place files in appropriate folders
4. **Cross-reference paths** - Use `../folder/file.md` for cross-folder links
5. **Keep files focused** - Split when files exceed 500 lines

## For Students

See **[README.md](./README.md)** for:
- Study guide and exam domain overview
- Repository structure and navigation
- Service coverage
- External resources

---

**Quick Start for AI:** Read [`.claude/instructions.md`](./.claude/instructions.md) before making any changes!
