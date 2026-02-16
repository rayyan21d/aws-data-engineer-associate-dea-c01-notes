# VPC

**Tags:** `#core` `#exam-tip`

**Amazon VPC** lets you create a logically isolated network in AWS. You control IP ranges, subnets, route tables, and gateways to secure and segment your resources.

## Architecture Overview `#exam-tip`

```mermaid
graph TB
    subgraph VPC["VPC (10.0.0.0/16)"]
        subgraph AZ1["Availability Zone 1"]
            PubSub1["Public Subnet<br/>10.0.1.0/24"]
            PrivSub1["Private Subnet<br/>10.0.3.0/24"]
        end
        subgraph AZ2["Availability Zone 2"]
            PubSub2["Public Subnet<br/>10.0.2.0/24"]
            PrivSub2["Private Subnet<br/>10.0.4.0/24"]
        end
    end

    IGW["Internet Gateway"] --> PubSub1
    IGW --> PubSub2
    PubSub1 --> NAT["NAT Gateway"]
    NAT --> PrivSub1
    NAT --> PrivSub2

    PrivSub1 --> VPCE["VPC Endpoint<br/>(S3 / DynamoDB)"]
    VPNgw["Virtual Private<br/>Gateway"] --> PrivSub1
    VPNgw --> PrivSub2
```

## Subnets

- **Public Subnet** — has route to **Internet Gateway (IGW)**; instances get public IPs
  - Use cases: web servers, ALBs
- **Private Subnet** — no direct internet route; uses **NAT Gateway** for outbound
  - Use cases: databases, backend services

### CIDR Blocks `#exam-tip`

- Smallest: `/28` (16 IPs) — Largest: `/16` (65,536 IPs)
- Supports **dual-stack** (IPv4 + IPv6)
- AWS reserves **5 IPs** per subnet (first 4 + last 1)

## Internet Gateway (IGW)

- Enables VPC ↔ internet communication
- **Horizontally scaled**, highly available, no bandwidth limits
- Subnets with a route to IGW = **public subnets**
- Instances need **public IP or Elastic IP** + security group rules

## NAT Gateway

- Allows **private subnet → internet** (outbound only)
- Created in a **public subnet** with an **Elastic IP**
- **Fully managed** by AWS — no patching needed
- For **IPv6**: use **Egress-Only Internet Gateway** instead
- Charged per hour + per GB processed

## VPC Endpoints `#exam-tip`

| Type | How It Works | Services | Cost |
|------|-------------|----------|------|
| **Interface Endpoint** | ENI with private IP (powered by **PrivateLink**) | Most AWS services | Hourly + data |
| **Gateway Endpoint** | Route table entry | **S3 and DynamoDB only** | **Free** |

> **Key:** Gateway endpoints for S3/DynamoDB are free and added to route tables. Interface endpoints use ENIs and cost money.

## VPC Peering

- Private connection between **two VPCs** using private IPs
- **NOT transitive** — VPC A↔B and A↔C does NOT mean B↔C
- For hub-and-spoke: use **AWS Transit Gateway**

## VPC Sharing

- Share subnets across accounts via **AWS Resource Access Manager (RAM)**
- Participants create resources in shared subnets but **cannot see other participants' resources**
- Must be within the same **AWS Organization**

## VPC Flow Logs

- Capture IP traffic info for VPC, subnet, or ENI level
- Stored in **S3** (query with **Athena**) or **CloudWatch Logs**
- Monitor **Redshift** COPY/UNLOAD, troubleshoot connectivity
- Does NOT capture: DNS traffic to Route 53, DHCP, metadata (169.254.169.254)

## VPN Connection

- Encrypted **IPsec** tunnel: on-premises → AWS
- Components: **Virtual Private Gateway** + **Customer Gateway**
- Quick setup (minutes), lower cost, uses public internet
- For multiple sites: **VPN CloudHub** (hub-and-spoke model)

## Security Groups vs NACLs `#exam-tip`

| Feature | **Security Groups** | **Network ACLs** |
|---------|-------------------|-----------------|
| **Scope** | Instance-level | Subnet-level |
| **Stateful/Stateless** | **Stateful** (return traffic auto-allowed) | **Stateless** (must allow both directions) |
| **Rules** | **Allow only** | Allow AND Deny |
| **Default** | All outbound allowed, no inbound | All traffic allowed both ways |
| **Evaluation** | All rules evaluated together | **Ordered** — first match wins |
| **Use Case** | Control traffic to specific instances | Additional subnet-level security layer |

## Exam Tips `#exam-tip`

- **Gateway endpoints** are free for **S3 and DynamoDB** — always prefer over interface endpoints for these services
- **VPC peering is NOT transitive** — use Transit Gateway for multi-VPC connectivity
- **Security Groups are stateful**, NACLs are stateless — this is a very common exam question
- **NAT Gateway** in public subnet for private subnet internet access — must update private subnet route table
- **CIDR /16 is the largest** VPC block (65,536 IPs), `/28` is the smallest (16 IPs)
- **VPC Flow Logs** → S3 + Athena for analysis is a common exam pattern
- **PrivateLink** (interface endpoint) for cross-VPC service access without internet exposure
- **5 IPs reserved per subnet** — account for this when sizing

## Gotchas `#gotcha`

- VPC peering requires **non-overlapping CIDR ranges**
- NAT Gateway does **NOT** support IPv6 — use **Egress-Only Internet Gateway**
- Security group changes apply **immediately** to all associated instances
- Gateway endpoints only work for **S3 and DynamoDB** — everything else needs interface endpoints
- VPC Flow Logs have a **~10 minute delay** and do NOT capture all traffic types (DNS to Route 53, DHCP, metadata)

## Related Topics

- [AWS Direct Connect](./aws-direct-connect.md) — Dedicated network connection
- [AWS PrivateLink](./aws-privatelink.md) — Private connectivity to services
- [AWS IAM](../security/aws-iam.md) — Identity and access management
