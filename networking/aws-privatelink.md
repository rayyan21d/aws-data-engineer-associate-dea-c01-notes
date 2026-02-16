# AWS PrivateLink

**Tags:** `#core` `#exam-tip`

**AWS PrivateLink** enables private connectivity between VPCs and AWS services (or third-party services) **without traversing the public internet**. Traffic stays entirely within the AWS network.

## How It Works

```mermaid
graph LR
    subgraph Consumer["Consumer VPC"]
        App["Application"] --> ENI["Interface Endpoint<br/>(ENI with private IP)"]
    end
    ENI -->|AWS Network| NLB["Network Load<br/>Balancer"]
    subgraph Provider["Provider VPC"]
        NLB --> Service["Service"]
    end
```

- **Service Provider VPC** — exposes service via **Network Load Balancer (NLB)**
- **Service Consumer VPC** — creates an **interface endpoint** (ENI) to access the service
- No VPC peering, VPN, or internet gateway needed
- Uses **Elastic Network Interfaces (ENIs)** with private IPs

## Key Characteristics

- Traffic **never leaves AWS network**
- Works **across accounts** and **across VPCs**
- Supports **AWS services**, **custom services**, and **third-party SaaS**
- **No route table changes** needed (unlike Gateway endpoints)
- Scales automatically, no bandwidth limits

## VPN vs Direct Connect vs PrivateLink `#exam-tip`

| Feature | **Site-to-Site VPN** | **AWS Direct Connect** | **AWS PrivateLink** |
|---------|---------------------|----------------------|-------------------|
| **Purpose** | Connect on-prem to AWS | Dedicated private link to AWS | Access specific services privately |
| **Connection** | Over internet (IPsec) | Dedicated physical circuit | AWS internal network |
| **Scope** | Network-to-network | Network-to-network | **Service-to-service** |
| **Encryption** | Built-in IPsec | None by default | Encrypted within AWS |
| **Latency** | Varies (internet) | Low (private) | Low (AWS backbone) |
| **Cost** | Low | High | Pay per endpoint + data |
| **Setup** | Minutes | Over a month | Minutes |

## Use Cases

- **Cross-VPC service access** — expose microservices to other VPCs without public IPs
- **Access AWS services privately** — S3, DynamoDB, etc. without internet gateway
- **Third-party SaaS** — many vendors offer PrivateLink-enabled integrations
- **Compliance** — keep traffic off the public internet for regulatory requirements
- **ECS in one VPC, app in another** — use NLB + PrivateLink (service provider model)

## Exam Tips `#exam-tip`

- **"No internet exposure"** + **"access service in another VPC"** → PrivateLink
- PrivateLink uses **interface endpoints (ENIs)** — not gateway endpoints
- Provider side needs a **Network Load Balancer (NLB)**
- PrivateLink is for **service access**, not **network-to-network** connectivity (that's VPN/Direct Connect)
- **Gateway endpoints** (free) for S3/DynamoDB — **PrivateLink** (paid) for everything else
- Works across **different AWS accounts**

## Gotchas `#gotcha`

- PrivateLink is **NOT** the same as VPC peering — it provides one-way service access
- The **provider** must set up an NLB — you can't PrivateLink to any arbitrary service
- Interface endpoints have an **hourly cost + data processing cost**
- PrivateLink does **NOT** support transitive routing
- Only works within the **same Region** (unless using inter-region peering)

## Related Topics

- [VPC](./vpc.md) — Virtual Private Cloud and endpoints
- [AWS Direct Connect](./aws-direct-connect.md) — Dedicated network connectivity
