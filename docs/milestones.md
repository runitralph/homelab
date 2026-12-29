# Deployment Milestones & Learning Log

A somewhat chronological summary of what has been built so far and the key lessons learned along the way. All/most services were deployed using the relevant [community scripts](https://community-scripts.org/).

## Completed Milestones
* **Dual-Boot Host Setup:** Partitioned a single NVMe SSD to run Windows 11 alongside Proxmox VE via GRUB. Configured static host networking and fallback upstream DNS to prevent boot loops.
* **Core DNS Layer:** Deployed unprivileged ad-blocking DNS via Pi-hole with custom internal domain aliases.
* **Zero-Port-Forward Remote Access:** Configured a dedicated mesh VPN LXC with `/dev/net/tun` passthrough, IP forwarding, and subnet routing.
* **Intrusion Prevention:** Deployed a centralised security engine container for log ingestion and host/container bouncer testing.
* **Self-Hosted Note Sync:** Deployed a document database backend for end-to-end encrypted Obsidian LiveSync across desktop and mobile over the mesh VPN.
* **Outbound VPN Gateway & Media:** Built a dedicated WireGuard egress gateway container and routed media library services through it.
* **Database & Meta-Search:** Provisioned an isolated MariaDB container (opted for MariaDB over MySQL to avoid third-party GPG key expiry issues and skipped phpMyAdmin to save RAM) and a private SearXNG instance with JSON API enabled.
* **Home Automation:** Deployed Home Assistant OS as a KVM.
* **Workflows:** Deployed n8n for workflow automation.
* **Monitoring & Telemetry:** Deployed Prometheus/Grafana alongside a lightweight Beszel Hub with agents reporting across containers.
* **Local AI Pipeline:** Installed Ollama natively paired with Open WebUI, and Hermes Agent in separate LXCs.

## Open Tasks & Next Steps
1. Finish customising Grafana panels and dashboards.
2. Tune context length limits for local models e.g. `gemma4:e2b-it-qat`, `hermes3:8b`, `qweb3:4b`.
3. Wire up automated backup routines (VZDump / Restic) and services (Immich) and evaluate a secondary low-power node for 24/7 core infrastructure.
