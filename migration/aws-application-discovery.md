# AWS Application Discovery Service

**Tags:** `#core` `#exam-tip`

Service for **planning migrations** by collecting configuration and usage data from on-premises servers and databases. Integrates with **AWS Migration Hub** for centralized tracking.

## Discovery Methods `#exam-tip`

| Feature | Agentless Discovery | Agent-Based Discovery |
|---|---|---|
| **Deployment** | **Agentless Collector** in VMware vCenter | **Discovery Agent** on each VM/server |
| **Environment** | VMware vCenter only | Windows and Linux (any) |
| **Install effort** | Low (single appliance) | Higher (agent per server) |
| **Static data** | Hostnames, IPs, MACs, disk allocation, DB versions | Hostnames, IPs, system config |
| **Performance data** | CPU, RAM, disk I/O (avg + peak) | CPU, memory, disk usage |
| **Network data** | No | **Yes** (inbound/outbound connections) |
| **Running processes** | No | **Yes** |
| **DB discovery** | **Yes** (engine versions, schemas) | No |
| **Best for** | **Quick inventory** in VMware | **Detailed planning** with dependencies |

## How It Works

```mermaid
graph LR
    OnPrem[On-Premises Data Center] --> Agent[Discovery Agent<br/>or Agentless Collector]
    Agent --> ADS[Application Discovery Service]
    ADS --> MigHub[AWS Migration Hub<br/>Centralized Dashboard]
    MigHub --> Plan[Migration Planning<br/>Group & Track]
```

## Key Integrations

| Service | Purpose |
|---|---|
| **AWS Migration Hub** | Centralized view, group servers into apps, track progress |
| **AWS DMS Fleet Advisor** | Evaluate database migration options |
| **AWS Application Migration Service** | Execute the actual migration |

## Agentless Discovery Details
- Deploys **Agentless Collector** appliance in VMware vCenter
- Identifies VMs, hosts, and configurations
- Collects **utilization metrics** without per-server install
- Supports database and analytics server discovery

## Agent-Based Discovery Details
- Install **AWS Application Discovery Agent** on each server
- Captures **granular performance metrics** over time
- Tracks **network connections** — critical for understanding dependencies
- Supports both **physical and virtual** servers

## Exam Tips `#exam-tip`

- **"Migration planning"** or **"discover on-premises"** → **Application Discovery Service**
- **"VMware vCenter"** → **Agentless Discovery**
- **"Network dependencies"** or **"running processes"** → **Agent-Based Discovery**
- **"Migration Hub"** → centralized tracking of discovered assets
- Discovery = **planning phase**, Migration Service (MGN) = **execution phase**
- **Does NOT perform the actual migration** — only collects data for planning

## Gotchas `#gotcha`

- **Does NOT migrate** anything — only discovers and collects data
- Agentless works **only with VMware vCenter** — not bare metal or non-VMware
- Agent-based is more detailed but requires **installation on every server**
- Must set **home region** in Migration Hub before use
- Data stored in **Migration Hub** — not directly in S3

## Related Topics
- [AWS Application Migration](./aws-application-migration.md) - Execute lift-and-shift migration
- [AWS DMS](./aws-dms.md) - Database migration execution
