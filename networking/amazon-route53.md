# Amazon Route 53

**Tags:** `#core` `#exam-tip`

**Amazon Route 53** is a highly available, scalable **DNS web service**. It translates domain names to IP addresses and provides health checking, traffic routing, and domain registration.

## Record Types `#exam-tip`

| Record | Maps To | Zone Apex? | Cost | Notes |
|--------|---------|-----------|------|-------|
| **A** | Domain → **IPv4** address | Yes (as Alias) | Charged | Standard DNS record |
| **AAAA** | Domain → **IPv6** address | Yes (as Alias) | Charged | IPv6 equivalent of A |
| **CNAME** | Domain → **another domain** | **NO** | Charged | Cannot be at zone apex |
| **Alias** | Domain → **AWS resource** | **YES** | **Free** (for AWS resources) | AWS-specific extension |

> **Alias vs CNAME**: Alias records work at the **zone apex** (e.g., `example.com`) and are **free** for AWS resources. CNAME cannot be at zone apex.

## Hosted Zones

| Type | Resolves For | Accessible From |
|------|-------------|----------------|
| **Public** | Internet-facing domains | Anywhere on the internet |
| **Private** | Internal domains within VPC(s) | Only within associated VPCs |

### Private Hosted Zone Requirements `#exam-tip`

- `enableDnsHostnames` = **true**
- `enableDnsSupport` = **true**
- Both settings **must be enabled** on the VPC

## Routing Policies `#exam-tip`

| Policy | Description | Use Case |
|--------|------------|----------|
| **Simple** | Single resource, no health checks | Basic routing |
| **Weighted** | Split traffic by weight values | A/B testing, gradual rollouts |
| **Latency** | Route to lowest-latency Region | Global apps needing speed |
| **Geolocation** | Route by user's geographic location | Content localization, compliance |
| **Geoproximity** | Route by location + bias value | Shift traffic between Regions |
| **Failover** | Active-passive with health checks | Disaster recovery |
| **Multivalue** | Multiple healthy IPs returned | Simple load balancing |

## Health Checks & Failover

- Monitor endpoint health → route traffic only to **healthy resources**
- **Active-Passive**: primary handles traffic; secondary on standby
- **Active-Active**: all resources active; unhealthy ones removed from rotation
- Integrates with **Elastic Load Balancing (ELB)**

## DNS Resolver

- Default **VPC DNS server** resolves public + private domains
- **Inbound Endpoints** — on-premises DNS → Route 53 (queries INTO AWS)
- **Outbound Endpoints** — Route 53 → on-premises DNS (queries OUT of AWS)
- **Resolver Rules** — forward specific domains to target resolvers

## TTL (Time to Live)

- Controls how long DNS resolvers **cache** a record
- **Longer TTL** = fewer queries, lower cost, slower propagation
- **Shorter TTL** = faster propagation, more queries, higher cost
- Set low TTL **before** making DNS changes

## Exam Tips `#exam-tip`

- **Alias record** is the answer when routing to AWS resources at zone apex (CloudFront, S3, ALB)
- **CNAME cannot be at zone apex** — this is tested frequently
- **Private hosted zone** needs both `enableDnsHostnames` and `enableDnsSupport`
- **Weighted routing** for A/B testing or blue-green deployments
- **Latency-based routing** when the question mentions "fastest response time" or "lowest latency"
- **Failover routing** for disaster recovery scenarios
- **Geolocation routing** for compliance / data residency requirements
- Alias records to AWS resources are **free** — CNAME queries are charged

## Gotchas `#gotcha`

- **CNAME at zone apex is NOT allowed** — use Alias instead
- Private hosted zones **won't work** without both DNS settings enabled on VPC
- Health checks cost extra and monitor from **outside your VPC**
- Route 53 is a **global service** — not Region-specific
- **TTL caching** means DNS changes don't propagate instantly — plan accordingly

## Related Topics

- [VPC](./vpc.md) — DNS settings for private hosted zones
- [Amazon CloudWatch](../management/amazon-cloudwatch.md) — Monitoring and alarms
