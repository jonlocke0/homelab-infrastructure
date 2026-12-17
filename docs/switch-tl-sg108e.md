# Managed Switch (TP-Link TL-SG108E)

This document covers the lab's switch: how the ports are split into VLANs, 
how the trunk to the router works, and what I check to confirm it's set up correctly.
The switch only separates traffic (layer 2). Routing, DHCP, 
and firewalling all happen on the [OpenWRT router](router-openwrt.md).

## Overview

| | |
|---|---|
| **Hardware** | TP-Link TL-SG108E, 8-port gigabit "Easy Smart" switch |
| **Hardware version** | 6.0 |
| **Firmware** | 1.0.0 Build 20250710 Rel.71093 |
| **VLAN mode** | 802.1Q |
| **Trunk** | Port 2, to the OpenWRT router |
| **Management** | Web UI, reached from the end-devices network |
| **Goal** | Split one physical switch into separate networks and practice VLANs and trunking on real hardware |

## Why a managed switch

The Verizon equipment can't segment the network and I didn't want to change the home network to build a lab.
An unmanaged switch would have put the servers, my laptop, and the uplink in one broadcast domain. 
With 802.1Q the same eight ports carry three separate networks, and the router decides what can cross between them.

I had only done this in Cisco Packet Tracer before, so this was also a way to
practice the CCNA concepts on physical gear.

## VLAN design

| VLAN | Name | Subnet | Purpose |
|------|------|--------|---------|
| 1 | End devices | 10.0.1.0/24 | Laptop, PS5, access point and its Wi-Fi clients |
| 10 | WAN | DHCP from the extender | Carries the internet uplink to the router and nothing else |
| 20 | Servers | 10.0.20.0/24 | Media node and Monitoring node |

The uplink gets its own VLAN because the router only has one network port. 
VLAN 10 carries traffic from the extender on port 1 to the router on port 2 without any other device seeing it.

### Port membership

`U` = untagged member, `T` = tagged member, `-` = not a member.

| Port | Connected to | VLAN 1 | VLAN 10 | VLAN 20 | PVID |
|------|--------------|--------|---------|---------|------|
| 1 | Verizon extender (uplink) | - | U | - | 10 |
| 2 | OpenWRT router (trunk) | U | T | T | 1 |
| 3 | Media node | - | - | U | 20 |
| 4 | Monitoring node | - | - | U | 20 |
| 5 | Spare | U | - | - | 1 |
| 6 | PS5 | U | - | - | 1 |
| 7 | Access Point (Linksys RE6300) | U | - | - | 1 |
| 8 | Main laptop | U | - | - | 1 |

![802.1Q VLAN membership](../images/switch-8021q-vlans.png)
![802.1Q PVID settings](../images/switch-pvid.png)

### Why there are two screens

Membership and PVID are separate settings on this switch. On Cisco IOS, `switchport access vlan 20` handles both.

- **Membership** controls traffic *leaving* a port: which VLANs can exit, and whether the tag stays on.
- **PVID** controls untagged traffic *entering* a port: which VLAN it is placed in.

If the two don't match, a device's outgoing traffic lands in one VLAN while its replies are in another, and the connection fails.

## How traffic crosses the switch

Two devices in the same VLAN talk directly through the switch. Traffic between VLANs has to go up the trunk to the router and back down:

```mermaid
sequenceDiagram
    participant L as Laptop (port 8)
    participant SW as TL-SG108E
    participant R as OpenWRT (port 2)
    participant M as Media node (port 3)
    L->>SW: Untagged frame, placed in VLAN 1 by PVID
    SW->>R: Sent up the trunk untagged (VLAN 1)
    Note over R: Firewall: lan to servers is allowed
    R->>SW: Sent back down the same link, tagged VLAN 20
    SW->>M: Tag removed, delivered untagged
```

The frame uses the trunk twice, once in each direction. Gigabit Ethernet is full duplex, so a one-way transfer still runs at close to full speed, which matches the ~950 Mbit/s I measured with iperf3 from the laptop to the media node.

The two servers share VLAN 20, so traffic between them never reaches the router and its firewall does not apply to it.

## Configuration steps

1. **Connect from a port that stays in VLAN 1.** I use port 8. Changing the VLAN of the port you are managing the switch from cuts you off partway through.
2. **Find the switch's address.** It takes an address by DHCP, so it shows up in the DHCP leases of whichever router it is connected to.
3. **Change the default admin password.**
4. **Enable 802.1Q** under *VLAN > 802.1Q VLAN*. VLANs can't be added until it is on.
5. **Create VLANs 10 and 20** and set each port to tagged, untagged, or not a member, following the table above.
6. **Set the PVIDs** under *VLAN > 802.1Q PVID Setting*.
7. **Remove ports 1, 3, and 4 from VLAN 1.** Every port starts as an untagged member of VLAN 1, so adding a port to a new VLAN does not take it out of the old one.
8. **Back up the configuration** under *System > System Tools* once everything tests correctly.

The router side has to match: sub-interfaces `eth0.10` and `eth0.20` for the tagged VLANs, and `br-lan` on `eth0` for the untagged one. See [`router/network.uci`](../router/network.uci).

## Verification

| Test | Expected | Result |
|------|----------|--------|
| Device on an end-devices port requests DHCP | `10.0.1.x` lease | Pass |
| Server on port 3 or 4 requests DHCP | `10.0.20.x` lease | Pass |
| Router's `eth0.10` requests DHCP | Address from the extender | Pass |
| Internet access from both internal VLANs | Works | Pass |
| iperf3, laptop to media node (crosses VLANs) | Near gigabit | ~950 Mbit/s |

The DHCP lease is the quickest check for a port. An address from the wrong subnet means the membership or PVID on that port is wrong.

## Changes

| Date | Change |
|------|--------|
| Sept 2026 | Switch installed behind the Verizon extender with no VLANs, to learn the interface |
| Oct 2026 | 802.1Q VLANs configured along with the OpenWRT router |
| Oct 26, 2026 | Port 5 moved from the servers VLAN (20) to end devices (1) |

## Known limitations

- **The management page can't be restricted to one VLAN.** The switch has no management VLAN setting, and [owners report](https://community.tp-link.com/en/business/forum/topic/642958) that the page is reachable from any VLAN if you know its IP address. A strong admin password matters more here than it would on an enterprise switch.
- **End devices use VLAN 1**, the default VLAN. Usual practice is to move user traffic to its own VLAN and leave VLAN 1 unused.
- **Port 5 is active but unused.** Anything plugged into it joins the end-devices network.
- **No link redundancy.** If the trunk or the USB adapter behind it fails, every VLAN loses routing.

## Possible improvements

- Move end devices to a new VLAN
- Add guest and IoT VLANs
- Move port 5 to an unused VLAN with no DHCP
- Use port mirroring to send traffic to a capture or IDS machine

## Related

- [OpenWRT router](router-openwrt.md)
- [Main README](../README.md)
