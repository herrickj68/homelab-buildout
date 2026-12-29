# Network-wide and mobile ad blocking — Pi-hole + Tailscale (planned)

Pi-hole filters ads and trackers at the DNS level for every device on the home network. Paired with Tailscale, phones and laptops keep that filtering when they are away from home, without a browser extension on each device.

**Status (12 December 2026, America/New_York):** **planned**. Nothing in this section has been installed or tested. This page is a setup plan, not a completed build.

## Credit

- Idea: the YouTube Short [Block Ads ANYWHERE You Go!](https://youtube.com/shorts/7OBGXPn7frE) by [Enrique Neyra](https://www.youtube.com/@Enrique-Neyra), December 2025, about 43 seconds.
- Software: [Pi-hole](https://pi-hole.net/) (open-source DNS sinkhole) and [Tailscale](https://tailscale.com/).

The Short shows a Raspberry Pi Zero 2 W running Pi-hole, then Tailscale installed on it and added to the creator's devices, so ad blocking follows the phone on and off the home network. It points to a longer step-by-step video on his channel. This page adapts the idea to this lab and does not copy the video's commands.

## Where it would run

| Option | Pros | Cons |
| --- | --- | --- |
| **Proxmox LXC container on the [ThinkCentre M75s](../../home-server/)** (preferred; host running Proxmox VE 9.3-1) | Wired Ethernet, snapshots and backups, very little RAM and CPU; DNS filtering is already listed as a light-tier extra in the [M75s plan](../../home-server/m75s-plan.md) | Proxmox host and LAN networking are done; the Pi-hole container itself has not been created |
| Raspberry Pi 5 ([pi-offline-box](../../pi-offline-box/)) | Already running | 8GB is shared with IIAB and Ollama; the Pi is meant to be an offline box, and DNS filtering is an always-on network service |

If the M75s is the only Pi-hole, DNS stops working for anything pointed at it whenever that machine is down or being rebooted. Keep the router's fallback behavior in mind, and consider a second Pi-hole later if that matters.

## How it works

1. **At home:** devices (or the home router, as the DNS server it hands out over DHCP) ask Pi-hole to look up names. Pi-hole blocks known ad and tracker domains and forwards everything else to an upstream resolver.
2. **Away from home:** Tailscale's **global nameserver** setting tells every device on the tailnet to send its DNS lookups to Pi-hole's Tailscale address. The phone reaches Pi-hole over the encrypted Tailscale connection, so ad blocking continues on cellular or other Wi-Fi.

This assumes **Tailscale** is the chosen overlay. The [M75s plan](../../home-server/m75s-plan.md#remote-access-netbird-vs-tailscale) leaves NetBird vs Tailscale open; NetBird has its own DNS settings, which are not covered here.

## Planned setup checklist

- [ ] Decide where Pi-hole runs (LXC on the M75s preferred).
- [ ] Create a small Debian LXC on Proxmox (or prepare the Pi) and give it a **fixed LAN address** through a DHCP reservation or static configuration.
- [ ] Install Pi-hole from its official documentation, set a strong admin password (keep it out of git), and choose an upstream DNS resolver.
- [ ] Open the admin page on the LAN (`http://<pihole-host>/admin`) and confirm lookups resolve and known ad domains are blocked.
- [ ] Point the home router's DHCP DNS setting at Pi-hole so LAN devices use it. Renew leases or reconnect devices to pick it up.
- [ ] Install Tailscale on the Pi-hole host and sign in to the tailnet. Disable key expiry for this node in the Tailscale admin console so it does not drop off.
- [ ] In the Tailscale admin console's DNS settings, add Pi-hole's **Tailscale IP** as a global nameserver and enable "Override local DNS".
- [ ] Install Tailscale on a phone, turn Wi-Fi off, and confirm ad blocking still works on cellular. Test a normal site too, to make sure lookups are not broken.
- [ ] Add blocklists gradually and allowlist sites that break.

## Notes and caveats

- **Never expose DNS to the public internet.** Do not port-forward port 53 (or the admin page) on the router. An open DNS resolver can be abused for attacks and leaks browsing data. Pi-hole should answer only devices on the home LAN and the tailnet; its interface/listening settings and any firewall rules should enforce that.
- **Protect the admin page.** It is plain HTTP on the LAN by default. Keep it on the LAN or tailnet only.
- **Tailscale DNS behavior.** If the Pi-hole node is offline, devices using it as their only nameserver can lose DNS until it is back or the setting is changed. Know how to turn the override off from the Tailscale admin console.
- **Some apps ignore network DNS.** Apps that use their own encrypted DNS or built-in ad systems may bypass Pi-hole.
- **Remote-access choice.** Using Pi-hole over Tailscale ties this service to the Tailscale plan.
- **Backups.** Snapshot or back up the LXC once the blocklists and settings are tuned.

## Status checklist

| Item | Status |
| --- | --- |
| Source Short reviewed | Documented 12 December 2026 |
| Pi-hole host chosen (M75s LXC or Pi 5) | Not decided |
| Pi-hole installed | Planned |
| Router DHCP DNS pointed at Pi-hole | Planned |
| Tailscale on Pi-hole host | Planned |
| Tailscale global nameserver set to Pi-hole | Planned |
| Tested away from home on cellular | Not started |
