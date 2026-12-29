# Home server — ThinkCentre M75s Gen 2 (running)

A small office PC is the host for the house's always-on services, currently on the normal home LAN by wired Ethernet and planned for **VLAN 20 (SERVERS)** in the [switch plan](../network/cisco-3750g/).

**Planning notes:** [m75s-plan.md](m75s-plan.md) adapts NetBird's "Stop Overthinking Your First Home Server" guide to this chassis: hardware, OS choice, phased services, remote access, and a first-boot checklist.

**Status (28 December 2026, America/New_York):** **running (Proxmox VE 9.3-1, installed 28 December 2026; no VMs or containers yet)**. The earlier install had no Ethernet connected and the wrong IP address, so Proxmox was reinstalled with wired Ethernet connected. The web UI is reachable on the LAN at port 8006, and root login through Linux PAM works. The Proxmox and Ceph enterprise repos are disabled and the No-Subscription repo was added; a full `apt full-upgrade` completed, followed by a reboot. A DHCP reservation on the router is not yet confirmed.

## Installed hardware

| Item | Notes |
| --- | --- |
| Platform | Lenovo ThinkCentre M75s Gen 2 |
| CPU | AMD Ryzen 5 PRO 5650G (6 cores / 12 threads, integrated Radeon graphics) |
| RAM | 16GB DDR4-3200 in one stick (4 DIMM slots total). RAM upgrade not purchased. |
| Storage | 256GB Samsung NVMe (MZVLB256HAHQ) boot drive; both SATA bays empty |
| Network | Realtek 1GbE, wired Ethernet connected |
| Proxmox dashboard | Showed 12 CPU threads, about 15 GiB RAM, and ~209 GB storage |
| Role in the network | Server on the normal home LAN; planned for VLAN 20; one discussion also floated **OPNsense** on this box as the VLAN-aware router/firewall that would trunk to the 3750G. That design is not built. |

### Known limits

These limits were noted when this chassis was being considered; it is not a perfect lab server:

- **Limited drive bays** — Lenovo's PSREF lists up to three internal drives: one M.2 NVMe SSD slot plus one 3.5" and one 2.5" SATA bay. That is enough for a boot SSD and a two-drive mirror, but not a large drive array. See [m75s-plan.md](m75s-plan.md).
- **Proprietary PSU** — replacement and upgrades are not a standard ATX swap
- **Low-profile expansion slot** — full-height cards will not fit without a riser or a different case

Do not assume a spare GPU or a stack of HDDs will drop into this chassis.

## Software roles

Only the Proxmox VE host is running. No VMs or containers have been created yet, and all guest services remain planned:

| Service | Intent | Status |
| --- | --- | --- |
| [Proxmox VE](https://www.proxmox.com/) | Hypervisor for the services below | **Running** — Proxmox VE 9.3-1, installed 28 December 2026 |
| [OPNsense](https://opnsense.org/) | Optional router/firewall for the 802.1Q trunk to the 3750G | Planned / maybe |
| [Home Assistant](https://www.home-assistant.io/) | Home automation | Planned |
| [Nextcloud](https://nextcloud.com/) | File sync and private cloud | Planned |
| [Jellyfin](https://jellyfin.org/) | Local media | Planned. A first experiment on the Pi is documented in [self-hosted-media/](../self-hosted-media/); this chassis is the better long-term host if the Pi runs out of RAM or cannot transcode. |
| [Pi-hole](https://pi-hole.net/) | DNS ad blocking for the LAN and, through Tailscale, for devices away from home. See [network/pihole/](../network/pihole/) | Planned |
| [T3 Code](https://t3.codes) | Remote coding-agent UI, reached over Tailscale HTTPS. See [t3-code/](../t3-code/) | Planned |

The [Pi 5](../pi-offline-box/) stays the offline library and small-model AI box. A [self-hosted Jellyfin and Immich stack](../self-hosted-media/) is also planned as a possible first experiment on that Pi, but 8GB is tight next to Ollama and IIAB, and this machine would be the more comfortable place to run media and photos for real. This chassis is the general-purpose server, not a replacement for Internet in a Box.

## Open questions

- Run OPNsense here, or keep routing on a separate appliance?
- Where does a backup disk live, given the bay limit?

The host is running, but these questions remain open.
