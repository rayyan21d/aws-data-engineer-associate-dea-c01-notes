# AWS WAF & Shield

**Tags:** `#core` `#exam-tip`

**AWS WAF** protects web applications from Layer 7 (HTTP) exploits. **AWS Shield** provides DDoS protection at Layers 3/4. Together, they form a comprehensive defense against web attacks and volumetric threats.

## AWS WAF — Web Application Firewall

### Overview

- Operates at **Layer 7** (HTTP/HTTPS)
- Protects against: **SQL injection**, **XSS**, **bot attacks**, **DDoS at app layer**
- Deployed on: **ALB**, **API Gateway**, **CloudFront**, **AppSync**, **Cognito User Pool**

### Key Components

| Component | Description |
|-----------|------------|
| **Web ACL** | Set of rules to allow/block/count web requests |
| **Rules** | Conditions that evaluate requests (IP, headers, body, URI) |
| **Rule Groups** | Reusable sets of rules across Web ACLs |
| **IP Set** | Up to 10,000 IPs; multiple rules for more |
| **Rate-Based Rules** | Block IPs exceeding request threshold (DDoS mitigation) |

### WAF Rule Types

- **IP matching** — allow/block specific IPs or CIDR ranges
- **Geo-match** — block traffic from specific **countries**
- **String/regex match** — inspect headers, body, URI
- **Size constraints** — block oversized requests
- **Rate-based** — limit requests per 5-minute window per IP
- **Managed Rules** — pre-built rules from AWS and Marketplace

### Deployment Scope `#exam-tip`

- **Regional** when deployed on ALB, API Gateway, AppSync
- **Global** when deployed on **CloudFront** (applied at edge locations)

## AWS Shield — DDoS Protection

### Shield Standard (Free)

- **Automatically enabled** for all AWS accounts
- Protects against common Layer 3/4 attacks: SYN/UDP floods, reflection attacks
- Covers: EC2, ELB, CloudFront, Route 53

### Shield Advanced ($3,000/month per org)

- Enhanced protection for **sophisticated DDoS attacks** including Layer 7
- **24/7 DDoS Response Team (DRT)** access
- **Cost protection** — covers usage spikes caused by DDoS attacks
- **Near real-time attack visibility** and diagnostics
- Works with **AWS WAF** for automatic Layer 7 mitigation
- Protects: **EC2, ELB, CloudFront, Global Accelerator, Route 53**
- **Multi-account** support under consolidated billing

## WAF vs Shield `#exam-tip`

| Feature | **AWS WAF** | **AWS Shield Standard** | **AWS Shield Advanced** |
|---------|-----------|----------------------|----------------------|
| **Layer** | Layer 7 (HTTP) | Layers 3/4 | Layers 3/4 + Layer 7 |
| **Protection** | SQL injection, XSS, bots | Common DDoS | Sophisticated DDoS |
| **Cost** | Pay-per-request | **Free** | $3,000/month/org |
| **Deployed On** | CloudFront, ALB, API GW | All resources (auto) | EC2, ELB, CF, GA, R53 |
| **Custom Rules** | Yes | No | Yes (via WAF integration) |
| **DRT Access** | No | No | **Yes (24/7)** |
| **Cost Protection** | No | No | **Yes** |
| **Setup** | Manual rules | Automatic | Manual enrollment |

## AWS Firewall Manager `#exam-tip`

- **Centrally manage** WAF rules, Shield Advanced, security groups across **multiple accounts**
- Requires **AWS Organizations**
- Automatically applies rules to new resources
- Integrates with: WAF, Shield Advanced, VPC Security Groups, Network Firewall

## Architecture Pattern

```mermaid
graph LR
    Users["Users"] --> CF["CloudFront<br/>(Shield + WAF)"]
    CF --> ALB["ALB<br/>(WAF)"]
    ALB --> App["Application"]
    Attacker["Attacker"] -->|DDoS L3/4| CF
    Attacker -->|SQL Injection| CF
    CF -->|Shield blocks DDoS| X1["❌ Blocked"]
    CF -->|WAF blocks injection| X2["❌ Blocked"]
```

## Exam Tips `#exam-tip`

- **"Protect against SQL injection or XSS"** → AWS WAF
- **"DDoS protection"** → Shield (Standard = free, Advanced = paid)
- **"Cost protection during DDoS"** → Shield Advanced
- **"24/7 DDoS response team"** → Shield Advanced
- **Shield Standard is always on** — no action needed
- **WAF on CloudFront** = global protection at edge locations
- **Firewall Manager** for applying WAF/Shield rules across **multiple AWS accounts**
- **Rate-based rules** in WAF for application-layer DDoS mitigation
- **WAF + Shield Advanced** = comprehensive protection (Layers 3, 4, and 7)

## Gotchas `#gotcha`

- **Shield Standard** is free but only covers basic Layer 3/4 attacks
- **WAF alone does NOT protect** against Layer 3/4 DDoS — need Shield for that
- Shield Advanced costs **$3,000/month per organization** — significant commitment
- **WAF is regional** except on CloudFront (global)
- WAF **IP Set limit** is 10,000 IPs — need multiple rules for more
- **Firewall Manager requires AWS Organizations** — doesn't work for standalone accounts
- Shield Advanced must be **manually enabled** on each account

## Related Topics

- [AWS IAM](./aws-iam.md) — Access control policies
- [Amazon API Gateway](../integration/amazon-api-gateway.md) — API protection with WAF
- [Amazon CloudWatch](../management/amazon-cloudwatch.md) — Monitoring WAF metrics
