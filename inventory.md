# Service Inventory & Resource Allocations

This table outlines the generalised service layout and resource budgets across the homelab. Specific hostnames, exact software patch versions, and real LAN IP addresses are redacted.

Note: Currently over provisioned for exploration and testing, however not all services run concurrently.

| VMID | Generic Role | Type | Service Category | IP Placeholder | Status | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **101** | `inf-dns-01` | LXC | Ad-Blocking DNS | `192.168.x.x` | Deployed | 1 vCPU, 0.5 GB RAM, 8 GB Disk. Unprivileged. |
| **102** | `inf-vpn-01` | LXC | Mesh VPN Subnet Router | `192.168.x.x` | Deployed | 1 vCPU, 0.5 GB RAM, 4 GB Disk. TUN/TAP passthrough. |
| **103** | `inf-sec-01` | LXC | Intrusion Prevention | `192.168.x.x` | Deployed | 1 vCPU, 0.5 GB RAM, 8 GB Disk. Central LAPI engine. |
| **104** | `inf-syncdb-01` | LXC | Document Sync DB | `192.168.x.x` | Deployed | 1 vCPU, 1 GB RAM, 8 GB Disk. Self-hosted note sync backend. |
| **105** | `inf-vpngw-01` | LXC | Outbound VPN Gateway | `192.168.x.x` | Deployed | WireGuard egress gateway for media guests. |
| **106** | `inf-sql-01` | LXC | Relational Database | `192.168.x.x` | Deployed | 1 vCPU, 1 GB RAM, 2 GB Disk. Isolated SQL backend. |
| **107** | `inf-search-01` | LXC | Meta-Search Engine | `DHCP / Internal` | Deployed | 1 vCPU, 0.5 GB RAM, 4 GB Disk. JSON API enabled. |
| **201** | `aut-hub-01` | VM | Smart Home OS | `DHCP / Internal` | Deployed | 2 vCPU, 2 GB RAM, 32 GB QEMU disk. KVM / UEFI. |
| **202** | `aut-flow-01` | LXC | Workflow Automation | `192.168.x.x` | Deployed | 1 vCPU, 1 GB RAM, 8 GB Disk. LAN-only pipelines. |
| **301** | `mon-metrics-01` | LXC | Metrics & Dashboards | `192.168.x.x` | Deployed | 1 vCPU, 1.5 GB RAM, 16 GB Disk. Time-series & charts. |
| **302** | `mon-hub-01` | LXC | Lightweight Telemetry | `192.168.x.x` | Deployed | 1 vCPU, 0.5 GB RAM, 8 GB Disk. Nesting/Keyctl enabled. |
| **401** | `ai-llm-01` | LXC | Local LLM Runtime | `192.168.x.x` | Deployed | 4 vCPU, 6 GB RAM, 60 GB Disk. Quantised local models. |
| **402** | `ai-agent-01` | LXC | Local AI Agent | `Internal Only` | Deployed | 1 vCPU, 1 GB RAM, 15 GB Disk. Connects to internal LLM API. |
| **501** | `med-stream-01` | LXC | Media Server | `192.168.x.x` | Deployed | 2 vCPU, 2 GB RAM, 24 GB Disk. iGPU passthrough. |
| **502** | `med-roms-01` | LXC | Game Library Manager | `Internal Only` | Deployed | 2 vCPU, 2 GB RAM, 20 GB Disk. FUSE/Nesting enabled. |
