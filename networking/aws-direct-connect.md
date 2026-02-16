# AWS Direct Connect

**Tags:** `#core` `#exam-tip`

**AWS Direct Connect** establishes a **dedicated, private network connection** between your on-premises data center and AWS, bypassing the public internet for consistent performance and lower latency.

## Site-to-Site VPN Overview

- Encrypted **IPsec** tunnel over the **public internet**
- Components: **Virtual Private Gateway (VGW)** → **VPN Tunnels** → **Customer Gateway**
- **Two tunnels** per connection for high availability
- Quick setup (minutes), lower cost
- **VPN CloudHub** — hub-and-spoke model for multiple remote sites

## AWS Direct Connect Overview

- **Private, dedicated link** — does NOT traverse the internet
- Speeds: **50 Mbps to 100 Gbps**
- **No encryption by default** — combine with VPN for encrypted private connection
- Setup time: **over 1 month** `#gotcha`
- Associate with:
  - **Transit Gateway** — multiple VPCs in same Region
  - **Virtual Private Gateway** — single VPC

### Connection Types

| Type | Bandwidth | Lead Time |
|------|-----------|-----------|
| **Dedicated** | 1 Gbps, 10 Gbps, 100 Gbps | Weeks to months |
| **Hosted** | 50 Mbps – 10 Gbps | Days to weeks |

### Virtual Interfaces (VIFs)

| VIF Type | Purpose |
|----------|---------|
| **Public VIF** | Access AWS public services (S3, DynamoDB) |
| **Private VIF** | Access VPC resources via private IPs |
| **Transit VIF** | Access VPCs via Transit Gateway |

## VPN vs Direct Connect `#exam-tip`

| Feature | **Site-to-Site VPN** | **AWS Direct Connect** |
|---------|---------------------|----------------------|
| **Connection** | Internet-based, IPsec encrypted | Dedicated private link |
| **Bandwidth** | Limited by internet speed | 50 Mbps – 100 Gbps |
| **Latency** | Higher (internet routing) | **Lower** (private path) |
| **Encryption** | **Built-in** (IPsec) | **None** — add VPN for encryption |
| **Setup Time** | Minutes | **Over 1 month** |
| **Cost** | Lower (uses existing internet) | Higher (dedicated circuit) |
| **Reliability** | Depends on ISP | More consistent |
| **Best For** | Backup, low/moderate bandwidth | High bandwidth, low latency |
| **Redundancy** | Dual tunnels | Dual connections |

## High Availability Patterns

```mermaid
graph LR
    DC["On-Premises<br/>Data Center"] -->|Primary| DX1["Direct Connect<br/>Connection 1"]
    DC -->|Backup| VPN["Site-to-Site VPN<br/>(over internet)"]
    DX1 --> AWS["AWS VPC"]
    VPN --> AWS
```

- **Production**: Two Direct Connect connections at different locations
- **Cost-effective**: Direct Connect (primary) + VPN (backup)
- **Direct Connect + VPN** = encrypted private connection (best of both)

## Exam Tips `#exam-tip`

- **"Consistent network performance"** or **"dedicated connection"** → Direct Connect
- **"Quick setup"** or **"backup connection"** → Site-to-Site VPN
- **Direct Connect does NOT encrypt** — combine with VPN for encryption
- **Setup takes over a month** — cannot be used for urgent migrations
- **Transit Gateway** for connecting Direct Connect to multiple VPCs
- **VPN CloudHub** for multiple remote offices communicating via AWS
- **Direct Connect Gateway** for multi-Region VPC access over single connection

## Gotchas `#gotcha`

- Direct Connect has **no built-in encryption** — this is a common exam trap
- Setup takes **weeks to months** — not suitable for urgent needs
- If the question mentions **"immediately"** or **"quickly"** → VPN, not Direct Connect
- A single Direct Connect connection is a **single point of failure** — always plan for redundancy
- **Hosted connections** are faster to provision than dedicated connections

## Related Topics

- [VPC](./vpc.md) — Virtual Private Cloud
- [AWS PrivateLink](./aws-privatelink.md) — Private service connectivity
