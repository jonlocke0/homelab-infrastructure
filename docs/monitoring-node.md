# Monitoring Node

The monitoring node watches both servers, and it is where I test things before they go on the media node. This page covers why it is a separate machine and why it is built differently.

## Overview

| | |
|---|---|
| **Hardware** | HP Pavilion dm4 (2011), 6 GB RAM, 128 GB SSD |
| **OS** | Debian 13 (Trixie), no desktop |
| **Containers** | Podman with Podman Compose |
| **Network** | Servers VLAN (20), switch port 4 |
| **Compose files** | [`monitoring-node/`](../monitoring-node/) |

## Why it's set up this way

- **Separate hardware.** Monitoring that runs on the server it watches goes down with it. The laptop cost $20, and its SSD came from the laptop that became the router.
- **Podman instead of Docker.** Docker relies on a background service running as root, and access to its socket is effectively root on the host. Podman doesn't need that service and can run containers as a normal user. I wanted to compare the two here before changing the media node.
- **Two kinds of monitoring.** Prometheus and Grafana show how the machines are doing. Uptime Kuma shows whether a service is answering. A server can look healthy while one of its containers is down.

```mermaid
flowchart LR
    subgraph MEDIA["Media node"]
        NE2["Node Exporter"]
        SVC["Services"]
    end
    subgraph MON["Monitoring node"]
        NE1["Node Exporter"] --> P["Prometheus"]
        P --> G["Grafana"]
        UK["Uptime Kuma"]
    end
    NE2 -- over Tailscale --> P
    UK -- is it up? --> SVC
```

## Services and exposure

| Service | Published on | Reachable from |
|---------|--------------|----------------|
| Grafana, Prometheus, Uptime Kuma | `127.0.0.1` | The host itself; I connect through Tailscale |
| Node Exporter | `127.0.0.1` | The host itself; Prometheus uses the container network |
| Minecraft server (on demand) | Tailscale address | Tailnet devices |

Monitoring tools are useful to an attacker, because they list what is running and where. Prometheus and Node Exporter also have no login by default, so nothing here is published to the LAN. The media node's exporter is published only on its Tailscale address, which is how Prometheus reaches it.

## What was different with Podman

- **Full image names.** `grafana/grafana` may not resolve, so the compose files use `docker.io/grafana/grafana`.
- **Folder ownership.** Prometheus and Grafana run as non-root users and can't write to folders owned by someone else. Adding `:U` to the volume tells Podman to fix the ownership.
- **Image patching.** Arcane can scan images here but [can't patch them](container-vulnerability-management.md#example-3-patching-isnt-available-on-the-podman-node). That led me to the slim Uptime Kuma image, which removed a known-exploited vulnerability along with the browser that contained it.

## Known limitations

- **This node isn't always on.** When it is off, nothing is being monitored.
- **Nothing watches this node from outside**, so a failure here is silent.
- **CrowdSec doesn't read this node's logs.** Its bouncer blocks addresses flagged on the media node, and Fail2Ban covers SSH here.
- **The router isn't monitored**, even though everything depends on it.

## Possible improvements

- Keep the node running and add an outside check that alerts when it is down
- Add a Prometheus exporter to the OpenWRT router
- Grafana alerts for low disk space and memory

## Related

- [Media node](media-node.md)
- [Host security](host-security.md)
- [Main README](../README.md)
