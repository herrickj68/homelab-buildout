# Self-hosted media and photos

A planned Jellyfin (movies and TV) plus Immich (photo backup) stack on the same Raspberry Pi 5, with a Samba share for dropping files in and optional Tailscale for access away from home. The goal is a local library and photo archive on hardware you own, instead of a monthly streaming or cloud-storage subscription.

**Status (7 December 2026, America/New_York):** **planned**. Nothing in this section has been installed or tested on this Pi. This page is an integration plan for the existing build, not a completed setup.

## Credit

This plan is adapted from:

- Video: [How to Replace Your Subscriptions with a Raspberry Pi](https://www.youtube.com/watch?v=mxYLrubioZI) by [Tucker](https://www.youtube.com/@Loggedbytucker) (`@Loggedbytucker`), published 3 August 2026, about 21 minutes.
- The author's companion command list: [Raspberry Pi 5 media server gist](https://gist.github.com/loggedbytucker-blip/5d131f1ccf90c9f4e945ff23b1586d56) (tested by the author in August 2026 on a Pi 5 8GB running Raspberry Pi OS Lite from a microSD card, with a USB Samsung T7 1TB at `/mnt/storage`).

Use those sources for the author's exact command sequence and for current image tags. This repository does not copy the gist. Official docs, which should win when they disagree with an older write-up:

- Docker Engine on Debian/Raspberry Pi OS: <https://docs.docker.com/engine/install/>
- Immich Docker Compose install: <https://docs.immich.app/install/docker-compose>
- Immich hardware requirements: <https://docs.immich.app/install/requirements/>
- Jellyfin containers: <https://jellyfin.org/docs/general/installation/container/>
- Tailscale install: <https://tailscale.com/download>

## What the video actually covers

Tucker walks through a first-time Pi 5 8GB home server, starting from Raspberry Pi Imager (Raspberry Pi OS Lite, SSH enabled, Ethernet rather than Wi-Fi for video). After first boot he updates the OS, formats an external SSD as ext4, mounts it at `/mnt/storage` from `fstab` by UUID, and creates folders for Immich and Jellyfin.

He then installs Docker from the official script, brings up **Immich** with the project's compose file (LAN port **2283**), brings up **Jellyfin** in Compose (LAN port **8096**), installs **Samba** so a Windows or macOS machine can copy media into the share, and installs **Tailscale** so a phone can reach those same ports off the home network without router port-forwarding. In Jellyfin he sets transcoding hardware acceleration to **none**, because the Pi has no usable hardware video encoder for this job. If Jellyfin restart-loops, he checks `getconf PAGESIZE` and, on a 16KB-page Pi 5 kernel, forces the 4KB `kernel8.img` kernel. He also warns that one Immich disk is not a 3-2-1 backup.

The video does not install Internet in a Box, Ollama, Meshtastic, or a managed switch. It assumes a blank Lite image on a microSD card and a disposable USB disk.

## How it fits this build

The board class matches: this lab already uses a Raspberry Pi 5 with 8GB of RAM. The rest of the starting point does **not** match the video, and that matters.

Already in use on this Pi:

- Boots from a WD SN740 512GB NVMe (`nvme0n1`), with the microSD kept as a rescue copy. See [pi-offline-box/](../pi-offline-box/).
- Internet in a Box is in progress on that same disk.
- Ollama 0.40.19 is installed; a `llama3.2:3b` pull was started. See [local-ai/](../local-ai/).
- Power is the official 27W USB-C supply.

**Do not reflash the OS and do not format the NVMe.** Skip the video's imaging, kit assembly, and "wipe the SSD" steps as written. Those would destroy the offline library and the local AI install.

Once the [Cisco 3750G plan](../network/cisco-3750g/) is in place, this stack belongs on **VLAN 20 (SERVERS)** with the Pi, not on the IoT VLAN, and it should stay off the public internet. Until then, keep it on the private LAN only.

The [ThinkCentre M75s Gen 2](../home-server/) (running Proxmox VE 9.3-1, installed 28 December 2026; no VMs or containers yet) is the better long-term host if this stack outgrows the Pi (RAM, transcoding, or disk). Jellyfin was already listed as a candidate role there. The Pi is a reasonable first experiment only if memory and storage are handled carefully.

This is an always-on, Ethernet-attached service. Do not run Jellyfin, Immich, or their databases from the [planned cyberdeck](../cyberdeck/) battery pack.

## Hardware and software needed

Nothing below is being purchased as part of this documentation change.

| Item | Status on this build |
| --- | --- |
| Raspberry Pi 5 8GB, official 27W supply, Ethernet port | **Owned / in use** |
| Boot disk (NVMe) and rescue microSD | **Owned / in use** — not for library media |
| Dedicated USB SSD or HDD for photos and media (the video used a 1TB Samsung T7) | **Not purchased** |
| Wired Ethernet to the router, or later to the 3750G | Use a cable; the video is explicit that Wi-Fi is a poor path for video |
| Docker Engine and the Compose plugin | **Not installed** (as recorded here) |
| Immich, Jellyfin, Samba, optional Tailscale | **Planned** |

The CanaKit-style case, Lite image, and USB boot SD from the video are not required. This Pi already boots from NVMe.

## Compatibility and caveats

### Memory

Official Immich requirements call for at least 6GB of RAM and recommend 8GB. This Pi also hosts IIAB and may run a 3B Ollama model, which already uses a large share of 8GB. Running Immich (server, Postgres, Redis, and machine learning), Jellyfin, IIAB, and Ollama at once is likely to swap or fail.

Practical options, none of them tested here yet:

1. Stop or leave Ollama unused while the media stack is busy, and the reverse.
2. Start with Jellyfin only; add Immich later. Immich can run with machine-learning features disabled on tight memory, at the cost of smarter search and recognition.
3. Move Jellyfin and Immich to the M75s and leave the Pi as the offline library and small-model AI box.

Watch `docker stats`, `free -h`, and temperature (`vcgencmd measure_temp`) after the first bring-up rather than assuming 8GB is enough.

### Storage and the "wipe the drive" risk

The video's disk setup erases whatever device you point it at. On this build the boot disk is `nvme0n1`, and a rescue microSD may also be plugged in. Identify the new USB disk with `lsblk` (name, size, model) and format **only** that disk. Never run wipe, partition, or `mkfs` against `nvme0n1` or the rescue card.

Keep Docker images and Immich's Postgres data on the NVMe (Immich wants the database on local SSD, not a network share). Put photo uploads and the movie/TV library on the dedicated USB disk, mounted by UUID in `fstab` (for example at `/mnt/storage`) so the mount survives a reboot.

The 512GB NVMe already has to hold the OS, IIAB content, and model files. It is the wrong place for a growing media library.

### Pi 5 memory page size

A Pi 5 often boots with 16KB memory pages. Check with:

```bash
getconf PAGESIZE
```

`16384` means 16KB pages; `4096` means 4KB. In the source video, Jellyfin's container restart-looped on 16KB pages because its .NET runtime expected 4KB. Some older Immich Postgres images also failed on 16KB pages with a jemalloc "unsupported system page size" error; later official images have shipped fixes, so prefer a current Immich release before changing the kernel.

The usual workaround is to append `kernel=kernel8.img` under `[all]` in `/boot/firmware/config.txt` and reboot, which forces the 4KB kernel. That is a **system-wide** change. Only do it if a container actually fails. Back up `config.txt` first, reboot, confirm `getconf PAGESIZE` is `4096`, and then confirm IIAB and Ollama still start.

### Transcoding and Ethernet

Set Jellyfin hardware acceleration to **none**. Prefer clients that can direct-play the stored file. Software transcode on this board is slow and will compete with any local AI workload.

Use Ethernet for playback and for large photo or movie copies. `.local` hostnames work on the LAN; they will not, by themselves, work over Tailscale away from home.

### Remote access

This repo's standing rule is: do not port-forward Ollama, IIAB, switch SSH, or these new ports (8096, 2283, 445, 11434) to the public internet. Tailscale is the method in the video for reaching Jellyfin and Immich from a phone on cellular: a mesh VPN with no router hole. It is a third-party coordination service, not an offline tool, which is a tradeoff against the rest of the offline-box design.

After the first `tailscale up` login, disable key expiry on the Pi in the Tailscale admin console. The video notes that keys otherwise expire (default called out there: six months) and the node quietly drops off. Install the same-account Tailscale app on the phone and test with Wi-Fi off. Do not commit auth keys, account names, or device IDs to this repository.

### Photos are not a complete backup

One Immich library on one disk is not a 3-2-1 backup (three copies, two kinds of media, one copy offsite). Plan a second copy before treating this as the only photo archive.

### Legal media only

Only store photos and media you have the right to keep. This repository does not cover how to obtain commercial movies or shows.

## Setup plan (adapted to this Pi)

High-level order only. For exact flags, compose snippets, and current tags, follow the official Immich/Jellyfin/Docker docs and, where useful, the author's gist. Immich compose files change often; download the current ones from the project rather than pinning an August 2026 copy.

1. **Confirm the existing system.** Root should be on the NVMe (`findmnt /` and `lsblk`). `ollama --version` should still report 0.40.19, and IIAB should still be reachable. Do not image a new Lite card as the boot disk.
2. **Network and time.** Use Ethernet. Confirm the timezone with `timedatectl` (this lab uses America/New_York; Immich uses it to stamp photos).
3. **Attach and mount a dedicated USB disk.** Identify it with `lsblk`. Only if it is an expendable data disk — not `nvme0n1`, not the rescue SD — partition it GPT, make an ext4 filesystem, mount it by UUID in `fstab`, `chown` it to the regular user, and create library folders (Immich upload/library, `media/movies`, `media/tv`). Reboot and confirm the mount comes back. This step erases that USB disk.
4. **Install Docker** from Docker's official instructions, add the user to the `docker` group, log out and back in, then test `docker run --rm hello-world` and `docker compose version`. Be cautious with `curl | sh` installers; use the official URL and understand what it runs.
5. **Immich.** Create a compose directory, fetch the current official `docker-compose.yml` and env example, point upload/library paths at the USB disk and database data at the NVMe, set the timezone, and invent a database password (keep it out of git; `.env` is gitignored). `docker compose up -d`, then open port 2283 on the LAN to create the admin account. In the mobile app, the server endpoint is that URL with `/api` appended.
6. **Jellyfin.** Create the compose project and the config/cache bind-mount folders as the same user first (doing this in the wrong order often causes permission errors). Point media folders at the USB disk. Set the container user to this account's UID and GID (`id -u` and `id -g`). If the container restart-loops, check page size as described above. Open port 8096, create the admin user, add Movies and TV libraries, and set transcoding hardware acceleration to none.
7. **Samba.** Install Samba, share the media folder, set a Samba password (placeholder `CHANGE_ME` in any example; do not commit the real one), and enable the service so it starts on boot. Map the share from a laptop, copy files in, then scan libraries in Jellyfin.
8. **Optional Tailscale.** Official install, `sudo tailscale up`, log in, disable key expiry, install the app on the phone, and test on cellular. Away from home, use the Tailscale hostname and port, not a `.local` name.

## Default ports

| Service | Port | LAN pattern |
| --- | --- | --- |
| Immich | 2283 | `http://HOSTNAME.local:2283` |
| Immich mobile API | 2283 | `http://HOSTNAME.local:2283/api` |
| Jellyfin | 8096 | `http://HOSTNAME.local:8096` |
| Samba | 445 | `smb://HOSTNAME.local/media` |

Replace `HOSTNAME` with this Pi's hostname when you set it up. Do not commit a live hostname, public IP, or account name here.

## Status checklist

| Item | Status |
| --- | --- |
| Source video reviewed and adapted to this Pi | Documented 7 December 2026 |
| Dedicated media/photo disk | Not purchased |
| Docker Engine + Compose | Not installed (as recorded here) |
| Immich | Planned |
| Jellyfin on the Pi | Planned |
| Jellyfin on the M75s | Planned; not installed. The Proxmox host is running; see [home-server/](../home-server/) |
| Samba | Planned |
| Tailscale | Planned |
| Kernel page-size change | Not done; only if a container requires it |
| Verified alongside IIAB and Ollama | Not started |
