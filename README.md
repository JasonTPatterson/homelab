# Homelab

A self-hosted infrastructure lab running on a Raspberry Pi 4, providing network-wide DNS ad blocking, remote VPN access, game hosting, and service monitoring.

## Hardware

| Component | Spec |
| :--- | :--- |
| SBC | Raspberry Pi 4 Model B (4GB RAM) |
| Network | Wired Gigabit Ethernet |
| ISP | Brightspeed (2 Gbps symmetrical fiber) |
| Router | Calix GigaSpire BLAST |
| Connection Type | Static IP + DHCP reservation |

## Services

| Service | Purpose | Access |
| :--- | :--- | :--- |
| Pi-hole v6 | Network-wide DNS ad blocking | `https://pihole.home` |
| Tailscale | Mesh VPN + exit node | WireGuard UDP |
| Minecraft BDS | Bedrock Dedicated Server (`box64`) | `19132/udp` |
| Portainer | Docker container management | `https://portainer.home` |
| Uptime Kuma | Service health monitoring | `https://uptime-kuma.home` |
| Homepage | Primary status dashboard | `https://homepage.home` |
| Homarr | Secondary dashboard | `https://homarr.home` |
| Traefik | Reverse proxy + HTTPS | `https://traefik.home` |

## Network Configuration

```text
ISP (2 Gbps fiber)
  └── Calix GigaSpire BLAST
        ├── DHCP reservation -> Pi 192.168.1.139 (static)
        ├── DNS override -> 192.168.1.139 (pushed to all devices via DHCP)
        ├── Port forward 19132/udp -> Pi (Minecraft Bedrock)
        └── Gigabit LAN -> Raspberry Pi 4
```

* **DNS:** Router DHCP pushes `192.168.1.139` as the upstream DNS resolver for every device on the network. All queries pass through Pi-hole before forwarding upstream, with custom `.home` DNS records for internal service discovery.
* **VPN:** Tailscale exit node provides full-tunnel remote access, routing traffic securely through the Pi from external networks.
* **Reverse Proxy:** Traefik routes all internal services via `.home` domains with self-signed HTTPS, eliminating raw `IP:port` access.

## Pi-hole Stats

| Metric | Value |
| :--- | :--- |
| Blocklist | 551,426 domains |
| Block Rate | ~46% |
| Coverage | Network-wide (all DHCP clients) |
| Version | v6.4.2 (FTL v6.6.2) |

## Minecraft Server

Official Bedrock Dedicated Server running on ARM64 via `box64` x86_64 emulation. Port-forwarded at the router level with no third-party wrappers—just the stock BDS binary translated at runtime.

## Stack

* **OS:** Debian 12 (Raspberry Pi OS)
* **Runtime:** Docker + Docker Compose v2
* **Provisioning:** Ansible
* **Emulation:** `box64` (x86_64 -> ARM64)
* **VPN:** Tailscale (WireGuard)
* **DNS:** Pi-hole v6
* **Reverse Proxy:** Traefik (file provider, HTTPS)
* **Monitoring:** Uptime Kuma + Homepage

## Infrastructure Notes

* All persistent service data is bind-mounted to host directories (no anonymous Docker volumes).
* Traefik centralizes internal routing and TLS termination across all `.home` services.
* Homepage pulls live metrics from the Pi-hole v6 API, Open-Meteo, and host system monitors.
* Uptime Kuma tracks container and service availability with automated alerting.
* Portainer handles quick container lifecycle checks without needing SSH for routine maintenance.
* Tailscale operates as a full-tunnel exit node rather than split-tunnel.

## Skills Demonstrated

* Linux system administration (Debian)
* Docker & Docker Compose orchestration
* Ansible infrastructure provisioning
* Reverse proxy & TLS configuration (Traefik)
* DNS, DHCP, and network routing
* VPN deployment (Tailscale / WireGuard)
* Service monitoring & automated backups
* ARM64 / x86_64 binary translation (`box64`)

## Planned Improvements

* [x] Automated Minecraft world backups (daily cron job with timestamped archives)
* [x] Reverse proxy implementation (Traefik deployed)
* [x] Internal HTTPS across all .home services
* [x] Migrate Docker Compose stack to Ansible playbooks
* [ ] Multi-node expansion: Add a Lenovo ThinkCentre Tiny (x86_64) for heavier compute/containers while keeping Pi-hole and Tailscale isolated on the Raspberry Pi 4
* [ ] Centralized log aggregation
* [ ] Local AI agent deployment