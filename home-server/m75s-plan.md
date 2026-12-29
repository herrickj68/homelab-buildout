# ThinkCentre M75s Gen 2 home-server plan

Planning notes for the home server, written against NetBird's first-home-server guide. They cover hardware, operating system, a phased service plan, remote access, and a first-boot checklist.

**Status (28 December 2026, America/New_York):** **running (Proxmox VE 9.3-1, installed 28 December 2026; no VMs or containers yet)**. Proxmox was reinstalled with wired Ethernet connected because the earlier install had no Ethernet and the wrong IP address. The host is updated and reachable on the LAN; the services planned below are not installed. Back to the [home-server overview](README.md).

## Credit

- Video: [Stop Overthinking Your First Home Server](https://www.youtube.com/watch?v=xtwAb2pBbkM) by Brandon on the [NetBird YouTube channel](https://www.youtube.com/@netbirdio), September 2026, about 14 minutes.
- Companion article by Brandon Hopkins: [Home Server Starter Guide: Hardware, OS, and What to Run](https://netbird.io/knowledge-hub/home-server-starter-guide) (published 11 September 2026).

This page is an adaptation for one specific machine. It summarizes the guide in our own words and links to it for the original walkthrough and screenshots. NetBird publishes both, so its remote-access section features NetBird; the comparison below also covers Tailscale.

## What the guide recommends

The guide's core advice is to **match the machine to the job**, and to **start with one to three services** you will actually use every day before adding more.

**Hardware.** Three cheap ways in: a new low-power mini PC (Intel N100/N150 class), a used business mini PC (for example a ThinkCentre M720q/M920q, EliteDesk 800 G4/G5 Mini, or OptiPlex 7070 Micro), or an old desktop tower you already own. Then check three things:

- **Storage** decides what you can keep. Prefer an SSD, ideally NVMe, for the OS and apps. Put growing media and photo libraries on separate data drives. Two 4 TB drives in a mirror is the guide's example, and a mirror is not a backup.
- **RAM** decides how many things run at once. A few Docker or LXC services go a long way on 8 GB. Proxmox with two or three modest VMs plus containers: start at 16 GB, 32 GB gives room. A heavier mix of media, photo processing, and many services: 32–64 GB with room to upgrade.
- **CPU** decides the kind of work. For media, the guide likes Intel Quick Sync because it takes transcoding off the CPU. It says AMD has hardware transcoding too, but with fewer supported formats and a more complicated setup.

**Operating systems.** Bare-metal Linux with Docker (plus Cockpit, Portainer, or Dockge for a web UI); **Proxmox VE**, a Debian-based hypervisor running KVM VMs and LXC containers side by side, with snapshots, scheduled backups, and clustering; **TrueNAS** when storage is the main job (ZFS, SMB/NFS shares, VMs and apps too); **Unraid**, which handles mismatched drive sizes with parity drives but needs a paid license; and **CasaOS / ZimaOS**, a beginner-friendly app dashboard worth watching. The guide's matching table: existing PC around 8 GB for a few services → bare-metal Debian + Docker; mini PC with 16–32 GB to learn, isolate workloads, or cluster later → Proxmox; desktop tower full of data drives → TrueNAS or Unraid.

**Services, by tier.** Light: DNS filtering (Pi-hole, AdGuard Home, Technitium), Home Assistant, Uptime Kuma, a password manager (Vaultwarden), remote access. Heavy, needs drives: Jellyfin or Plex, Immich, Nextcloud, Paperless-ngx, and backups (Proxmox Backup Server, restic, Kopia, or Borg), with an offsite copy once family photos live on the server.

**Remote access.** Don't port-forward. An overlay mesh VPN (WireGuard-based) connects the server and your devices from anywhere, works behind CGNAT, and needs no static IP or dynamic DNS. The guide shows NetBird: a routing peer for the LAN, group-based access policies (for example, family phones reach Jellyfin and Immich, only your devices reach the Proxmox UI and SSH), and pointing NetBird DNS at a local DNS server so home names work remotely.

## The M75s Gen 2 against that advice

The M75s Gen 2 is a small-form-factor (SFF) business desktop, in the same "used business PC" category the guide recommends, just a larger case than the tiny M720q/M920q. Typical figures below are from [Lenovo's PSREF for the M75s Gen 2](https://psref.lenovo.com/product/ThinkCentre/ThinkCentre_M75s_Gen_2). This unit has an **AMD Ryzen 5 PRO 5650G** (6 cores / 12 threads, Radeon integrated graphics), **16GB DDR4-3200** in one stick, a **256GB Samsung NVMe (MZVLB256HAHQ)** boot drive, both SATA bays empty, and **Realtek 1GbE**. The Proxmox dashboard showed 12 CPU threads, about 15 GiB RAM, and ~209 GB storage. A RAM upgrade has not been purchased.

| Component | Typical M75s Gen 2 | What it means for this plan |
| --- | --- | --- |
| CPU | AMD Ryzen PRO with Radeon integrated graphics. This unit has the **Ryzen 5 PRO 5650G** (6 cores / 12 threads) with Radeon Graphics. | Plenty for several VMs and containers. No Intel Quick Sync; use AMD VAAPI (below). |
| RAM | **Four DDR4 DIMM slots** (desktop UDIMMs, dual-channel), up to **128 GB** DDR4-3200 | Room to grow into the guide's 16–32 GB Proxmox range without replacing the machine. |
| Storage | Up to **three internal drives**: 1× M.2 2280 NVMe SSD slot (PCIe 3.0 x4) + 1× 3.5" bay + 1× 2.5" bay. A second M.2 slot is for WLAN. Slim optical bay also listed. | Boot from NVMe; the two SATA bays can hold a mirrored data pair. |
| Expansion | One PCIe 3.0 x16 and one PCIe 3.0 x1, both **low-profile** | Room for a low-profile second NIC or SATA/HBA card later, not full-height cards. |
| Power supply | Fixed 180 W, 260 W, or 310 W depending on configuration | Enough for a couple of drives; not a drive-shelf machine. |
| Network | One built-in Ethernet port (Realtek 1GbE on this unit) | Fine for one VLAN-20 access port; a low-profile NIC could add a second port if OPNsense is ever virtualized here. |

About the overview page's "limited bays" note: the SFF chassis is tighter than a tower, but it does have two SATA bays plus an M.2 slot, which is enough for a boot SSD and a two-drive mirror.

### RAM sizing for this box

Following the guide's ranges:

- **Bare-metal Linux + a few containers:** 8 GB is workable.
- **Proxmox with a Docker VM, a media/photo VM or LXC, and a couple of small services:** aim for **16 GB minimum, 32 GB comfortable**.
- Installed RAM is 16GB DDR4-3200 in one stick, out of four slots; a RAM upgrade has not been purchased. Because there are four slots, upgrading later is easy; buy matched pairs to keep dual-channel.

If OPNsense were ever run as a VM on this box, give it its own memory budget on top of these numbers.

### CPU and transcoding: AMD VAAPI instead of Quick Sync

The guide's Quick Sync point is real, but it does not rule out this AMD machine. On Linux, Jellyfin supports AMD integrated graphics through **VA-API**, which Jellyfin's [AMD hardware acceleration page](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/amd/) calls the preferred method on Linux (it advises against AMF on Linux).

What to expect from a Ryzen 5000G-class Radeon iGPU (video engine VCN 2.x), based on Jellyfin's docs and community reports:

- Hardware **decode**: H.264, HEVC 8-bit, **HEVC 10-bit**, VP9. HEVC 10-bit decode is what matters for most 4K HDR files.
- Hardware **encode**: H.264, and Jellyfin lists HEVC encoding from the Ryzen 4000-series APUs onward. H.264 output is still the safest choice for client compatibility.
- **No AV1** decode or encode on this generation. Don't tick AV1 in Jellyfin's hardware options; AV1 files fall back to software.
- The iGPU shares system RAM, so there's nothing extra to install, but there is also no separate video memory.

Best practice is still the one in the [self-hosted media notes](../self-hosted-media/): **direct play when the client can**, so no transcoding happens at all. Then let VAAPI handle the cases that need it.

Verify on the machine itself, rather than trusting a spec sheet:

```bash
ls -l /dev/dri
# Look for renderD128 (the iGPU render node)

# Inside the official Jellyfin container:
docker exec -it jellyfin /usr/lib/jellyfin-ffmpeg/vainfo --display drm --device /dev/dri/renderD128
```

In Jellyfin: Dashboard → Playback → Transcoding → Hardware acceleration = **Video Acceleration API (VAAPI)**, device `/dev/dri/renderD128`, and enable hardware decoding only for the codecs `vainfo` lists.

**Giving Jellyfin the iGPU under Proxmox:** in an LXC container, the container is given access to `/dev/dri/renderD128` plus the matching `render`/`video` group IDs, and the Proxmox host keeps the GPU. In a full VM, the iGPU has to be passed through with PCI passthrough (IOMMU/AMD-Vi enabled in BIOS), which takes it away from the Proxmox host. Start with an LXC container, or a Docker VM with the render device passed into it, and test before considering full passthrough.

## Operating system recommendation

**Proxmox VE 9.3-1 is installed on the M75s**; the plan is Docker running **inside a VM** (Proxmox's own guidance) or services in LXC containers.

Why Proxmox fits:

- It is now running as the hypervisor for this chassis; see the [overview](README.md).
- The guide's matching table puts a mini PC with 16–32 GB on Proxmox for learning, isolating workloads, and clustering later, and 32 GB is within reach with four DIMM slots.
- Snapshots before risky changes and scheduled backups to a separate disk are the easiest safety net for a first server.
- It leaves the OPNsense question open: a firewall VM is possible later, though putting the router on the same box as the servers means a host reboot takes the network down.

Alternatives, and when each would win:

| OS | Pick it if… | Trade-off here |
| --- | --- | --- |
| Bare-metal Debian + Docker | You only want a few containers and prefer the simplest stack | No VM snapshots; less isolation between services. Cockpit/Portainer give a web UI. |
| TrueNAS | Storage and shares become the main job | Wants dedicated boot and data drives; only two SATA bays here, and the app/Docker experience is less polished per the guide. |
| Unraid | Mismatched drives and gradual expansion | Paid license; same bay limit. |
| CasaOS / ZimaOS | You want the most beginner-friendly dashboard | Younger platform; plan to migrate data if you move later. |

## Phased service plan

The guide says pick one to three services, use them daily, learn updates and backups, then expand. Applied here, and lined up with the [self-hosted media plan](../self-hosted-media/):

| Phase | What | Where | Status |
| --- | --- | --- | --- |
| 0 | First-boot checklist (below), record hardware | M75s | CPU, RAM, drives, and network recorded; Proxmox installed |
| 1 | Install Proxmox VE on the NVMe; create one Docker VM; set up backups/snapshots | M75s | In progress: Proxmox VE 9.3-1 installed 28 December 2026 with wired networking working; Docker VM and backups/snapshots still planned |
| 2 | Remote access: choose **one** of NetBird or Tailscale (see comparison) and install it on the server plus your phone/laptop | M75s + devices | Planned |
| 3 | Move **Jellyfin** here from the Pi plan; enable VAAPI; point libraries at the data drives | M75s | Planned |
| 4 | Move **Immich** and **Samba** here; keep the Immich database on SSD | M75s | Planned |
| 5 | Backups: Proxmox Backup Server or restic/Kopia to a separate disk, plus an offsite copy | Separate disk | Planned |
| Later | Light-tier extras one at a time: Uptime Kuma, Home Assistant, DNS filtering, Nextcloud | M75s | Optional |

The [Pi 5](../pi-offline-box/) stays the offline library (IIAB) and small-model AI (Ollama) box. Moving the media stack here is what frees the Pi's 8 GB of RAM. If the Pi experiment is never done, the M75s can be the first home for Jellyfin/Immich/Samba directly.

### Network placement: VLAN 20 SERVERS

In the [3750G plan](../network/cisco-3750g/), VLAN 20 (SERVERS, example `10.10.20.0/24`, access ports Gi1/0/2–8) is for the Pi, the M75s (running on the normal home LAN), and a NAS. Plan:

- Plug the M75s into one of the VLAN 20 access ports. An access port carries a single untagged VLAN, so the on-board NIC doesn't need to handle VLAN tags. It would only need that if OPNsense ran as a VM on this box and had to carry the trunk.
- Household devices on VLAN 30 (HOME) reach Jellyfin/Immich through the VLAN-aware router, which is itself still planned. Until VLANs exist, everything can share the normal home LAN.
- Keep Proxmox's web UI (port 8006) and SSH reachable only from management devices, not from IoT.
- No port-forwarding of Jellyfin (8096), Immich (2283), Samba (445), or Proxmox (8006) on the home router.

### Storage layout (suggested)

- **M.2 NVMe:** Proxmox, VM/LXC disks, and Immich's Postgres database.
- **Two SATA drives (3.5" + 2.5" bay):** a mirror for media and photos, either ZFS mirror in Proxmox or a mirror managed by the storage OS. A mirror protects against one drive failing; it is not a backup.
- **Separate backup disk** (USB or elsewhere) plus an offsite copy for irreplaceable photos.

The 256GB Samsung NVMe is installed as the Proxmox boot drive, and both SATA bays are empty. Data and backup drives are not purchased. Sizes depend on the library.

## Remote access: NetBird vs Tailscale

Both were in scope: Tailscale appears in the earlier [self-hosted media notes](../self-hosted-media/), and this guide features NetBird. Both solve the same problem the same basic way.

| | NetBird | Tailscale |
| --- | --- | --- |
| Transport | WireGuard tunnels, peer-to-peer with relay fallback | WireGuard tunnels, peer-to-peer with relay (DERP) fallback |
| Port-forwarding needed | No | No |
| Works behind CGNAT | Yes | Yes |
| Hosted free tier (as listed publicly, Oct 2026) | NetBird Cloud free: up to 5 users, 100 machines | Personal free: up to 6 users, unlimited user devices, non-commercial |
| Self-host the control plane | Official, documented self-hosted option | Via Headscale, a community reimplementation |
| Access control | Groups, networks, access policies | ACLs / grants, tags |
| Reach devices without a client | Routing peer ("Networks") | Subnet router |
| Server enrollment without browser | One-off setup keys | Auth keys |
| Integrations named in the guide | Proxmox host or LXC routing peer, Unraid plugin, TrueNAS app, Docker | Broad client support incl. Linux, phones, desktops |

Either is fine for a household. Practical suggestion: **pick one and use it everywhere** rather than running both. If the Pi media experiment ends up on Tailscale first, staying on Tailscale keeps one account and one set of apps. Choose NetBird if an officially self-hostable control plane or its group/network model matters more. Check current free-plan limits before relying on them.

Whichever is chosen: do not commit setup keys, auth keys, account names, or device IDs to this repository.

## First-boot checklist

The machine is now in hand and running Proxmox VE 9.3-1. The steps below are kept as a reference; individual BIOS steps are not confirmed complete. Record results in a private note; only non-identifying hardware facts belong in this public repo. **Do not record serial numbers, asset tags, or MAC addresses here.**

1. **Physical check.** Note the model/machine type from the label (not the serial), PSU wattage label, and whether drive bays have caddies and SATA cables.
2. **Record CPU, RAM, drives** from BIOS (F1 at boot) or, after installing an OS:
   ```bash
   lscpu | grep -E 'Model name|^CPU\(s\)'
   sudo dmidecode -t memory | grep -E 'Size:|Speed:|Locator:' | grep -v 'No Module'
   lsblk -o NAME,SIZE,MODEL,TRAN
   lspci | grep -Ei 'vga|ethernet|network'
   ```
3. **Back up anything on the existing drives** before wiping them for Proxmox. A used business PC may still have the previous owner's OS or data.
4. **BIOS update.** Check the BIOS version in setup, compare with Lenovo's support page for the M75s Gen 2, and update only if needed, using Lenovo's instructions for the package provided. Use a UPS or stable power during flashing.
5. **Virtualization.** Enable SVM (AMD-V) in BIOS for Proxmox VMs. Enable IOMMU/AMD-Vi only if you plan GPU or device passthrough.
6. **Wake-on-LAN.** ThinkCentre BIOS lists **Wake on LAN** with options such as Automatic / Primary / Disabled. Set it to something other than Disabled, then enable WoL in the OS (`sudo ethtool <nic>`; look for `Wake-on: g`).
7. **Power on after an outage.** Set **Power → After Power Loss = Power On** (default is Last State). Useful for winter outages, so the server comes back without someone pressing the button.
8. **Boot order / boot mode.** UEFI; confirm the NVMe is first after install.
9. **BIOS passwords.** Optional. If set, store them in a password manager, never in this repo.
10. **Install Proxmox VE** from the official ISO on a USB stick written with a reliable imager. Then update, set a static address or DHCP reservation in VLAN 20, and take a first backup of the Proxmox config.

**Install and networking — done (28 December 2026):** Proxmox VE 9.3-1 was reinstalled on the NVMe with wired Ethernet connected, replacing an earlier install that had no Ethernet and the wrong IP address. The web UI is reachable on the LAN at port 8006 and root login through Linux PAM works. The Proxmox and Ceph enterprise repos were disabled, the No-Subscription repo was added, `apt full-upgrade` completed, and the host was rebooted. A DHCP reservation on the router is not yet confirmed.

## Open questions

- NetBird or Tailscale for remote access?
- Where does the backup disk live, given two SATA bays?
- OPNsense here, or on a separate appliance?
