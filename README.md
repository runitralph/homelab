# Homelab
Documenting my ongoing journey into homelabbing, self-hosting, networking, and local AI.

# Homelab Journey & Architecture Log

A work-in-progress repository documenting my ongoing journey into **homelabbing, self-hosting, networking, and local AI**. Everything here is retrospective and reflects what has been built, tested, and learned so far. I store a separate log of the detailed architecture should I wish to rebuild or upgrade.

> **Security & Privacy Note:** This is a sanitised public reference. All internal IP addresses use RFC1918 placeholders (`192.168.x.x`), container hostnames are generalised, and private internal DNS domain names have been redacted to prevent reconnaissance.

---

## Navigation

* **[Service Inventory & Allocations](docs/inventory.md)**: Generalised LXC/VM resource tiers, VMID layout, and stack overview.
* **[Deployment Milestones & Log](docs/milestones.md)**: Chronological record of what has been built so far, key lessons learned, and what's next.

---

## Hardware & Network Overview

* **Compute Node:** Compact Mini PC (Quad-Core APU, 16 GB DDR4 RAM, 512 GB NVMe SSD) dual-booted alongside Windows 11 with most of the storage allocated to [Proxmox VE](https://proxmox.com/en/products/proxmox-virtual-environment/overview).
* **Network:** Mesh Wi-Fi router &rarr; Unmanaged Gigabit Switch &rarr; Proxmox Host.
* **Exposure Policy:** Zero inbound port forwards on the edge router. All remote access is handled exclusively over an encrypted mesh VPN.

---

## VMID Functional Block Strategy

All virtual guests follow a structured 3-digit VMID block scheme and `<env>-<role>-<index>` naming convention:

| Range | Category | Example Roles | Naming Pattern |
| :--- | :--- | :--- | :--- |
| `100–199` | Core Network & Infrastructure | DNS, Mesh VPN, Security Engine, Sync DB, VPN Gateway, SQL DB, Search | `inf-<role>-<index>` |
| `200–299` | Home Automation & Workflows | Smart Home OS, Workflow Engine | `aut-<role>-<index>` |
| `300–399` | Monitoring & Telemetry | Metrics Stack, Lightweight Hub | `mon-<role>-<index>` |
| `400–499` | Local AI & Agents | Local LLM Runtime, AI Agent | `ai-<role>-<index>` |
| `500–599` | Media & Storage | Media Server, ROM Manager | `med-<role>-<index>` |
| `900–999` | Templates & Base Images | Cloud-Init Templates | `tpl-<distro>-<ver>` |

---

## Current Focus & Learning Goals
* Refining Grafana dashboards and container telemetry.
* Tuning local LLM context windows and wiring self-hosted meta-search into local AI agents.
* Planning future expansion to a secondary low-power node for 24/7 core infrastructure, hardware transcoding, and Proxmox Backup Server (PBS).

---

## Acknowledgements
I have learned and implemented all shared in this repo via a combination of Gemini (using Notebooks and skills), homelabbing YouTube tutorials, Proxmox VE Documentation, guidance available on the Proxmox VE community scripts, and curious exploration.
