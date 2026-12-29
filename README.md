# Homelab buildout

Documentation for a New Hampshire home lab: an offline Raspberry Pi 5 knowledge box with local AI, a planned self-hosted media and photo stack, a planned Meshtastic mesh, a Cisco Catalyst 3750G switching plan, a running ThinkCentre Proxmox home server, a planned portable cyberdeck, a planned Android phone server, planned Pi-hole ad blocking, a planned T3 Code remote coding-agent UI, and a planned separate local AI agent box.

This repository is a public record of what has actually been set up, plus the plans still waiting on hardware. **Nothing in these files is a live config dump.** Passwords, Wi-Fi names, public IPs, and home addresses are left out on purpose. Where a value has to be filled in, the placeholder is `CHANGE_ME`.

Status dates below are in America/New_York. Last reviewed: 7 December 2026. M75s status updated: 28 December 2026.

## Status at a glance

| Area | Status | Notes |
| --- | --- | --- |
| Raspberry Pi 5 8GB + NVMe boot | **Done** | WD SN740 seen as `nvme0n1` (~476.9G). OS cloned from the microSD card; boots from NVMe with the card removed. microSD kept as a backup. |
| Internet in a Box (IIAB) | **In progress** | Hardware path is ready for content. Full app install and library downloads are not confirmed complete. |
| Ollama on the Pi | **Installed** | Version 0.40.19. A `llama3.2:3b` pull was started; completion and speed were not recorded. |
| Open WebUI / LAN API | **Planned** | Not installed yet. |
| Cisco Catalyst 3750G | **Planned / candidate** | Starter IOS config is in this repo. It has not been loaded onto a switch, and purchase is not confirmed. |
| ThinkCentre M75s Gen 2 home server | **Running (Proxmox VE 9.3-1, installed 28 December 2026; no VMs or containers yet)** | Reinstalled with wired Ethernet connected; LAN web UI (port 8006) reachable. Updated from the No-Subscription repo and rebooted. All guest services are still planned. |
| Meshtastic mesh | **Planned** | A T1000-E purchase was decided on 29 November 2026; receipt and setup are not confirmed. |
| Portable cyberdeck | **Planned** | Case, screen, battery, GPS, and SDR have not been purchased (plan dated 19 November 2026). |
| Self-hosted media (Jellyfin + Immich) | **Planned** | Adapted from Tucker's August 2026 Pi 5 guide. Needs a dedicated data disk. Not installed. RAM will be tight next to Ollama and IIAB. |
| Galaxy S20 Android phone server (Homedroid) | **Planned** | Old phone reused as a low-power server. Not installed. |
| Pi-hole + Tailscale ad blocking | **Planned** | Network-wide DNS ad blocking, extended to phones away from home through Tailscale. Adapted from Enrique Neyra's Short. Not installed. |
| T3 Code + Tailscale remote coding-agent UI | **Planned** | Headless T3 Code on the M75s, reached over Tailscale HTTPS. CLIProxyAPI is not planned. Not installed. |
| Separate local AI agent box (Qwen + NVIDIA NOCA) | **Planned** | Separate future build for local models and a computer-use agent in an isolated VM. No specific equipment selected or purchased. Not installed. |

## Hardware

### In use

- Raspberry Pi 5, 8GB RAM
- M.2 HAT with a WD SN740 512GB NVMe SSD (the written build plan specified the official Raspberry Pi M.2 HAT+, M-key, 2230/2242)
- Official Raspberry Pi 27W USB-C power supply (required; a phone charger can keep the HAT from coming up)
- microSD card used for first boot, then kept as a rescue/backup copy of the OS
- Ollama 0.40.19, installed with the official `install.sh`
- Lenovo ThinkCentre M75s Gen 2 (Ryzen 5 PRO 5650G) running Proxmox VE 9.3-1

### Planned or unconfirmed

- Official Raspberry Pi Active Cooler and a HighPi Pro 5S case were in the original kit plan; installation is not separately confirmed here
- Cisco Catalyst 3750G (for example WS-C3750G-24TS), end-of-life, loud, roughly 70–100 W
- RAM upgrade for the Lenovo ThinkCentre M75s Gen 2. Not purchased.
- Seeed SenseCAP T1000-E and/or a RAK WisBlock Meshtastic starter kit, US 915 MHz
- Cyberdeck parts (hard case, 10.1 inch screen, LiFePO4 pack, RTL-SDR, USB GPS) — see [cyberdeck/](cyberdeck/)
- A dedicated USB SSD or HDD for Jellyfin and Immich libraries (the source video used a 1TB Samsung T7 as an example). Not purchased. Do not use the boot NVMe for this.
- A VLAN-aware router or firewall (OPNsense on the M75s is one option discussed; not built)
- An old Samsung Galaxy S20 as a Homedroid phone server — see [android-server/](android-server/)
- A separate local AI agent box (full-height tower, discrete GPU with 12GB+ VRAM, 32GB+ RAM, SSD storage). No specific parts chosen — see [ai-agent-box/](ai-agent-box/)

## Network diagram

The VLAN layout is the **planned** design in the 3750G starter config. The Pi and the M75s are already running; the switch and inter-VLAN router are not confirmed in place. Addresses are private RFC1918 examples only.

```mermaid
flowchart TB
  ISP[ISP modem] --> RTR["Router / firewall<br/>VLAN-aware — planned<br/>example: OPNsense on the M75s"]
  RTR -->|"802.1Q trunk Gi1/0/1<br/>allowed VLANs 10,20,30,40"| SW["Cisco Catalyst 3750G<br/>candidate — not confirmed"]

  SW -->|"VLAN 10 MGMT<br/>10.10.10.0/24"| MGMT[Admin laptop]
  SW -->|"VLAN 20 SERVERS<br/>10.10.20.0/24"| PI["Raspberry Pi 5<br/>IIAB + Ollama — in use<br/>Jellyfin + Immich — planned"]
  SW -->|"VLAN 20 SERVERS"| M75["ThinkCentre M75s Gen 2<br/>Proxmox VE 9.3-1 — running<br/>VMs + containers — none yet"]
  SW -->|"VLAN 30 HOME<br/>10.10.30.0/24"| HOME["PCs, phones, access point"]
  SW -->|"VLAN 40 IOT<br/>10.10.40.0/24"| IOT["Smart-home devices<br/>Meshtastic gateways — planned"]
```

Until the 3750G and a VLAN-aware router are actually installed, the Pi can sit on a normal home LAN. The M75s is currently connected by wired Ethernet to the normal home LAN. Do not expose Ollama, IIAB, or switch SSH to the public internet.

## Sections

- [pi-offline-box/](pi-offline-box/) — Pi 5, NVMe boot, Internet in a Box, and the troubleshooting steps that got the SSD working
- [local-ai/](local-ai/) — Ollama on the Pi 5, models that fit 8GB, and the planned Open WebUI / LAN endpoint
- [self-hosted-media/](self-hosted-media/) — Planned Jellyfin, Immich, Samba, and Tailscale stack, adapted from Tucker's Pi 5 guide
- [meshtastic/](meshtastic/) — Off-grid LoRa mesh plan (SenseCAP T1000-E, RAK kits, US 915 MHz)
- [network/cisco-3750g/](network/cisco-3750g/) — Starter switch config, VLAN plan, and how to load it
- [network/pihole/](network/pihole/) — Planned Pi-hole DNS ad blocking for the LAN, plus Tailscale for ad blocking away from home, from Enrique Neyra's Short
- [home-server/](home-server/) — ThinkCentre M75s Gen 2 (running Proxmox VE): planned service roles and hardware limits
  - [home-server/m75s-plan.md](home-server/m75s-plan.md) — Planning notes adapted from NetBird's first-home-server guide: OS choice, phased services, remote access, first-boot checklist
- [cyberdeck/](cyberdeck/) — Planned rugged-case deck around the same Pi 5
- [android-server/](android-server/) — Planned Galaxy S20 phone server with Homedroid, from a frames.explains Instagram reel
- [t3-code/](t3-code/) — Planned headless T3 Code on the M75s, reached over Tailscale from a phone or laptop, with a note on why CLIProxyAPI is skipped
- [ai-agent-box/](ai-agent-box/) — Planned separate build for local models (such as Qwen 4 35B through `llama.cpp`) with NVIDIA NOCA in an isolated VM; no specific equipment chosen yet

## Rules for this repo

- Public means **no secrets**. Use `CHANGE_ME` for passwords. Do not commit live `running-config` dumps, SSH keys, tokens, or `.env` files.
- Do not commit a home street address, phone numbers, personal email addresses, Wi-Fi SSIDs, or public IP addresses.
- Use only private RFC1918 examples (the `10.10.x.0/24` ranges in the switch config).
- Label planned and untested items clearly. Do not treat a shopping list as a completed build.

## License

[MIT](LICENSE).
