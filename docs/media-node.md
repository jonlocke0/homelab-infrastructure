# Media Node

The media node is the lab's main server. It runs the services I use, which gives me something real to secure, patch, and keep running. This page covers why it is set up the way it is, more than the services themselves.

## Overview

| | |
|---|---|
| **Hardware** | HP Notebook 15 (2016), 8 GB RAM |
| **OS** | Debian 13 (Trixie), no desktop |
| **Containers** | Docker with Docker Compose |
| **Network** | Servers VLAN (20), switch port 3 |
| **Compose files** | [`media-node/`](../media-node/) |

## Why it's set up this way

- **Debian without a desktop.** This started on MX Linux with a desktop, which a headless server doesn't need. A minimal install leaves more memory for containers and has less software to patch.
- **On its own VLAN.** The server can reach the internet but can't open connections through the router to the laptop or other end devices. If a service is compromised, the damage should stop there.
- **Separate compose stacks.** Media, file storage, and management each have their own compose file, so I can update or break one without touching the others.
- **Data outside the containers.** Configuration is bind-mounted from the host, so a container can be deleted and rebuilt from its compose file. That made it easy to swap images during the [vulnerability work](container-vulnerability-management.md).
- **Settings in `.env` files.** The compose files can be public because nothing secret is in them.

## Services and exposure

Docker's published ports [bypass UFW](host-security.md#docker-publishes-ports-around-ufw), so the address a port is published on decides who can reach it.

| Service | Published on | Reachable from |
|---------|--------------|----------------|
| Vaultwarden, Portainer, Navidrome | `127.0.0.1` | The host itself; I connect through Tailscale |
| CrowdSec API, Node Exporter | Tailscale address | Tailnet devices |
| Jellyfin, Homepage, Nextcloud | All addresses | End devices, the other server, and the tailnet |
| PostgreSQL, Redis, Diun | Not published | Other containers in the same stack |

Nothing is forwarded from the internet. The password manager and the management tool are the most sensitive services here, so they have the tightest setting. Jellyfin is open to the end-devices network because TVs can't run Tailscale.

Two smaller choices follow the same idea:

- Nextcloud can see the media library, but the mount is **read-only**. A mistake or a compromised Nextcloud can't delete it.
- The Nextcloud database has no published port, so only containers in its own stack can connect to it.

## Known limitations

- Homepage and Nextcloud are published more widely than they need to be.
- Several containers mount the Docker socket, which is [effectively root on the host](host-security.md#known-limitations).
- There is one server for these services and no disk redundancy.

## Possible improvements

- Publish Homepage and Nextcloud on loopback only
- Pin image versions instead of using `latest`
- Move to Podman, after testing it on the [monitoring node](monitoring-node.md)

## Related

- [Host security](host-security.md)
- [Container vulnerability management](container-vulnerability-management.md)
- [Main README](../README.md)
