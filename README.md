# Homelab Infrastructure

A self-hosted lab built for hands-on practice with Linux servers, containers, monitoring, and enterprise-style network segmentation. It runs on repurposed laptops and a small managed switch, and is documented here as I build and change it.

**What this lab demonstrates**

- Network segmentation with 802.1Q VLANs and an OpenWRT router-on-a-stick design
- Containerized services managed with Docker Compose and Podman on Debian
- Monitoring and alerting with Prometheus, Grafana, and Uptime Kuma
- Container vulnerability scanning, prioritization, and patching with Trivy and Copacetic
- Server configuration and SSH hardening with Ansible
- Secure remote access with Tailscale
- Troubleshooting and documenting real failures (see [Lessons Learned](#lessons-learned))

---
## Documentation
All located in 'docs/' folder for more in depth explanation/showcase of decisions made when building this homelab.

| Document | Covers |
|----------|--------|
| [Router](docs/router-openwrt.md) | OpenWRT router-on-a-stick, firewall zones, DHCP |
| [Switch](docs/switch-tl-sg108e.md) | 802.1Q VLANs, trunking, and PVIDs on the TL-SG108E |
| [Media node](docs/media-node.md) | Why it's set up this way, and how each service is exposed |
| [Monitoring node](docs/monitoring-node.md) | Why monitoring runs on separate hardware, and why Podman |
| [Host security](docs/host-security.md) | SSH, UFW, CrowdSec, Tailscale, and backups |
| [Container vulnerability management](docs/container-vulnerability-management.md) | Scanning, prioritizing, and patching images |
| [Ansible](ansible/README.md) | Baseline and SSH hardening roles |

## Architecture

```mermaid
flowchart TD
    ISP[Verizon Router] -- coax --> EXT[Verizon Wi-Fi Extender]
    EXT -- WAN VLAN --> SW --- P1

    subgraph SW["TP-Link TL-SG108E - 802.1Q managed switch"]
        P1["Port 1: Extender"]
        P2["Port 2: OpenWRT trunk"]
        P3["Port 3: Media node"]
        P4["Port 4: Monitoring node"]
        P5["Port 5: Empty"]
        P6["Port 6:PS5 (Remote Play)"]
        P7["Port 7 Access Point"]
        P8["Port 8 Main Laptop"]
    end

    P2 ==>|trunk, VLANs 10 and 20 tagged, end devices untagged| R["OpenWRT Router<br/>Lenovo Yoga 3 Pro"]
    P3 --- MEDIA["Media Node<br/>Debian + Docker"]
    P4 --- MON["Monitoring Node<br/>Debian + Podman"]
    P5 --- Empty
    P6 --- PS5
    P7 --- AP["Access Point<br/>Wi-Fi"]
    P8 --- Laptop
```

All inter-VLAN routing, DHCP, and firewalling happen on the OpenWRT router over a single physical trunk link to the switch. The existing home network is untouched: the lab sits behind the router and reaches the internet through the extender.

## Picture of Homelab 

![Picture of Homelab](images/picofhomelab.jpg)

---

## Hardware

| Role | Device | Notes |
|------|--------|-------|
| Media node | HP Notebook 15 Laptop (8GB Ram) (2016) | Debian 13 (Trixie), Docker Compose |
| Monitoring node | HP Pavilion DM4 Laptop (6 GB Ram) (2011) | Debian 13 (Trixie), Podman Compose|
| Router | Lenovo Yoga 3 Pro (Core M5Y71, 8 GB RAM) | OpenWRT 25.12, booted from a USB 3 drive, USB 3 gigabit Ethernet adapter as the trunk interface |
| Switch | TP-Link TL-SG108E | 8-port gigabit managed switch, 802.1Q VLANs |
| Access point | Linksys Wi-Fi Extender (RE6300) | Wi-Fi for end devices |
| Uplink | Verizon Wi-Fi extender | Wired to the Verizon router over coax; acts as the lab's internet source |
| Gaming | PlayStation 5 | On the end-devices VLAN, used with Remote Play |

---

## Network

### VLANs

| VLAN | Name | Subnet | Members | Policy |
|------|------|--------|---------|--------|
| 10 | WAN | n/a | Extender uplink | Untagged to the extender port only |
| 20 | Servers | 10.0.20.0/24 | Media node, monitoring node | Internet access; cannot reach end devices, and only DNS and DHCP on the router |
| 1 | End devices | 10.0.1.0/24 | Laptop, access point clients, PS5 | Internet access; can reach servers as needed |

### Switch port map (TL-SG108E)

| Port | Connected to | VLAN mode |
|------|--------------|-----------|
| 1 | Verizon extender | WAN, untagged |
| 2 | OpenWRT router | 802.1Q trunk (VLANs 10 and 20 tagged, end devices untagged) |
| 3 | Media node | Servers, untagged |
| 4 | Monitoring node | Servers, untagged |
| 5 | spare port | End devices, untagged |
| 6 | PS5 for remote play | End devices, untagged |
| 7 | Access point (linksys wifi extender) | End devices, untagged | 
| 8 | Main laptop | End devices, untagged |

### Router (OpenWRT)

- **Design:** router-on-a-stick. One USB 3 gigabit adapter carries VLANs 10 and 20 tagged, end devices untagged; OpenWRT does inter-VLAN routing and NAT.
- **Firewall:** separate zones per VLAN. The servers VLAN can't reach end devices, and can reach the router only for DNS and DHCP.
- **Throughput:** iperf3 measured about 950 Mbit/s router-to-server and laptop-to-server, so the single-link design is not a bottleneck on gigabit.
- **Wi-Fi:** provided by a dedicated access point on the end-devices VLAN 

### Remote access

Tailscale provides access to the servers from outside the network. Services that don't need to be public are reachable only over the tailnet.

---

## Servers

### Media node

Runs on Debian 13 with Docker Compose. Each stack has its own compose file and an `.env` file for configuration (examples in [`media-node/`](media-node/)).

| Service | Purpose |
|---------|---------|
| Jellyfin | Media streaming |
| Navidrome | Music streaming |
| Nextcloud (with PostgreSQL and Redis) | File storage and sync, also used to share media files to other devices |
| Vaultwarden | Self-hosted password manager |
| Homepage | Dashboard linking all services |
| Portainer | Container management across both nodes |
| Arcane (manager) | Image vulnerability scanning and patching for both nodes |
| Crowdsec + Firewall Bouncer | Security engine to detect threats and block malicious IPs with a firewall bouncer |
| Diun | Notifies when container images can be updated |
| Tailscale | Remote access |

### Monitoring node

Runs on Debian 13 with Podman (Podman Compose) (see [`monitoring-node/`](monitoring-node/)).

| Service | Purpose |
|---------|---------|
| Prometheus | Metrics collection |
| Grafana | Dashboards |
| Uptime Kuma | Service uptime checks and alerts |
| Node exporter | Metrics collection of both nodes for Grafana |
| Arcane (agent) | Lets the manager on the media node scan and patch images here |
| Crowdsec Firewall Bouncer | Not a container but a systemd service to implement into the crowdsec container on the media node |
| Minecraft Server | Run on demand (I don't play as much anymore) |
| Tailscale | Remote access |

---

## Lessons Learned

- **Config before cable.** Plugging the OpenWRT router into the switch while it still used the Verizon router's default IP caused an address conflict and took down the household network for about 10 minutes. I now verify addressing and DHCP settings on an isolated port before connecting anything to the live network.
- **Removing beats patching.** Switching to a smaller image and deleting unused ones did most of the work in cutting vulnerability findings from 9,075 to 2,444.
- **A successful patch can still break the service.** Patching packages inside a third-party image left its Chromium and ChromeDriver on different versions. I now test the service after patching, not only the scan result.
- **USB NICs need care.** The USB 3 Ethernet adapter on the router sometimes negotiates at USB 2 speed until it is fully unplugged and reseated. Verifying link speed with iperf3 after any change catches this.
- **Containers talk by name, not IP.** Compose networks resolve service names, which avoids breakage when addresses change.
- **UID mismatches cause permission errors.** Bind-mounted data directories must match the container user's UID/GID.
- **YAML indentation fails silently** in some configs (Homepage in particular), so I validate before restarting.

---

## Security note

No secrets are committed to this repository. Compose files use `.env.example` templates with placeholder values, and credentials, API keys, Wi-Fi passphrases, and Tailscale identifiers are excluded.

---

## About

Built and maintained by Jonathon Locke
[LinkedIn](https://linkedin.com/in/jonathon-locke-5a68a0212) · [GitHub](https://github.com/jonlocke0)
