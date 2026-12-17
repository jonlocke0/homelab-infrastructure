# Host Security
 
This document covers how the two Debian servers are protected: who can reach them, how logins work, and what happens when something looks wrong. Network segmentation is in the [router](router-openwrt.md) and [switch](switch-tl-sg108e.md) docs, and container images are in [container vulnerability management](container-vulnerability-management.md).
 
## Layers
 
| Layer | Control | What it does |
|-------|---------|--------------|
| Network | VLANs and OpenWRT firewall zones | Servers can't open connections to end devices |
| Remote access | Tailscale with Tailnet Lock | No ports forwarded from the internet; new devices need approval from a trusted one |
| Host firewall | UFW, default deny inbound | Only traffic arriving over Tailscale is allowed in |
| Login | SSH keys only, no root login | Removes password guessing as a way in |
| Detection | CrowdSec and Fail2Ban | Spots and blocks abusive sources |
| Patching | `unattended-upgrades` | Installs Debian security updates automatically |
| Recovery | Encrypted configuration backups | Lets me rebuild after a failure |
 
## Remote access
 
Both servers are on my tailnet, and nothing is port-forwarded from the internet. With Tailnet Lock, a new device has to be signed by a device I already trust, so getting into the Tailscale account isn't enough to join the network.
 
## SSH
 
SSH settings are applied to both servers by the Ansible [`ssh_hardening`](../ansible/roles/ssh_hardening/tasks/main.yml) role, so they stay the same and can be reapplied after a rebuild:
 
```
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
```
 
The role refuses to run if the login user has no authorized key, and checks the file with `sshd -t` before installing it. Locking yourself out of a headless laptop means digging it out of the rack and finding a monitor. See the [Ansible README](../ansible/README.md) for details.
 
## Host firewall
 
UFW denies inbound traffic by default and allows traffic arriving over Tailscale:
 
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on tailscale0
sudo ufw enable
```
 
### Docker publishes ports around UFW
 
Docker writes its own firewall rules, and traffic to a published port is [diverted before UFW sees it](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw). A container published as `8096:8096` is reachable from the network even with UFW set to deny everything.
 
The address in the compose file is therefore the real control:
 
| Compose port | Reachable from |
|--------------|----------------|
| `127.0.0.1:8082:80` | The host itself only |
| `${TAILSCALE_IP}:9100:9100` | Tailnet devices |
| `8096:8096` | Anything that can route to the host |
 
The [media node](media-node.md#services-and-exposure) and [monitoring node](monitoring-node.md#services-and-exposure) docs list how each service is published.
 
## Detection and blocking
 
CrowdSec is split across the two servers:
 
- The **CrowdSec engine** runs as a container on the media node. It reads the media node's SSH log, decides which addresses to block, and pulls in CrowdSec's community blocklist.
- A **firewall bouncer** on each node enforces those decisions. On the monitoring node it runs as a systemd service and contacts the engine over Tailscale.
 
One engine serves both nodes, so an address flagged there is blocked on both. It only sees the media node's logs, though. Fail2Ban runs on each node and watches that node's own SSH logins.
 
Useful checks:
 
```bash
docker exec crowdsec cscli metrics          # are logs being read and parsed?
docker exec crowdsec cscli decisions list   # what is blocked right now?
docker exec crowdsec cscli bouncers list    # are both bouncers checking in?
sudo fail2ban-client status sshd
```
 
The first one matters most, for the reason below.
 
![CrowdSec metrics showing auth.log being read and parsed](../images/crowdsec-metrics.png)
 
### CrowdSec was running but not watching
 
While writing this page I ran `cscli metrics` and found that CrowdSec wasn't reading any logs. Nothing else pointed to a problem: the container was up, both bouncers were connected, and each was blocking more than 3,500 addresses. All of those came from the community blocklist, and none from activity on my own servers.
 
There were two causes:
 
1. **The log file didn't exist.** My minimal Debian 13 install sent SSH logs only to the systemd journal, so there was no `/var/log/auth.log`.
2. **CrowdSec was never told what to read.** Its `acquis.yaml` was still the container image's placeholder, which points to `/does/not/exist`.
 
To fix it, I installed `rsyslog` so that `auth.log` is written, and pointed CrowdSec at it:
 
```yaml
# /etc/crowdsec/acquis.yaml
filenames:
  - /var/log/auth.log
labels:
  type: syslog
```
 
I tested it by trying to log in with a username that doesn't exist. The attempt appeared in `auth.log`, CrowdSec parsed it, and it was counted by the SSH brute-force scenarios.
 
**Takeaway:** A security tool that is running isn't necessarily working. The way to know is to trigger the thing it should detect and check that it noticed.
 
## Secrets
 
Passwords, keys, and the Tailscale addresses live in `.env` files that are excluded by `.gitignore`. The repository has only `.env.example` files with placeholder values, and the router exports and screenshots are sanitized before they are committed.
 
## Backups
 
Compose files, `.env` files, and container configuration are kept on a LUKS-encrypted USB drive, so losing the drive doesn't expose the credentials on it. The media library isn't included, because the drive is small and the configuration is what I need to rebuild.
 
I restored every stack from a backup of these files when I [moved the media node from MX Linux to Debian 13](server-migration.md). That restore used a copy on an external SSD, because it was faster than the USB drive.
 
## Known limitations
 
- **The Docker socket is effectively root.** Portainer, Homepage, Diun, and CrowdSec all mount it. Adding `:ro` doesn't help much, because it protects the socket file and not the Docker API behind it. If one of these containers were compromised, the host would be too.
- **Tailscale traffic doesn't pass through the VLAN firewall rules.** It is encrypted between devices, so the router can't tell what is inside. Access between tailnet devices is controlled by the Tailscale policy, which has to be as strict as the VLAN rules for the isolation to hold.
- **The two servers aren't isolated from each other.** They share a VLAN, so the router doesn't filter between them.
- **CrowdSec only reads the media node's SSH log.** It doesn't see the monitoring node's logs or the logs of the services in containers.
- **Backups are manual.**
 
## Possible improvements
 
- Put a socket proxy in front of the Docker socket with only the API calls each tool needs
- Write a Tailscale policy that stops servers from opening connections to end devices
- Publish Homepage and Nextcloud on loopback or Tailscale only
- Add the UFW rules to Ansible
- Schedule backups and test restores regularly
 
## Related
 
- [Ansible roles](../ansible/README.md)
- [Container vulnerability management](container-vulnerability-management.md)
- [Main README](../README.md)
