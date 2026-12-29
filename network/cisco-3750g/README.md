# Cisco Catalyst 3750G starter config

A home-lab IOS config for a used 24-port Catalyst 3750G (for example WS-C3750G-24TS).

**Status:** this is a **starter config that has not been loaded onto a switch**. The 3750G itself is a candidate, not a confirmed install. Replace every `CHANGE_ME` value before the file ever touches a device.

## Should you use a 3750G?

It will work as a learning and segmentation switch in a basement or closet lab. It will not work as a "home server" — it is a switch. It would sit in front of the [M75s](../../home-server/) and the [Pi](../../pi-offline-box/) and carry VLANs between them and a VLAN-aware router.

Caveats, recorded when this config was written:

- The platform dates to around 2004. Cisco no longer supports it (end-of-life).
- It is loud.
- Plan on roughly **70–100 W** around the clock, which is a real cost in a house that already worries about winter outages.
- Used units are inexpensive, and the IOS CLI is worth learning.
- If you only want quiet, low-power switching, a modern managed 8-port switch (TP-Link, Netgear, and similar) often costs about the same and draws under 10 W.

The uplink (Gi1/0/1) must go to a router or firewall that understands 802.1Q VLAN tags. OPNsense on the M75s is one option that was discussed. If the current router cannot trunk VLANs, either put everything in one VLAN for now or replace the router before you rely on this config.

## VLAN plan

All prefixes are private RFC1918 **examples**. Do not publish a real public IP here.

| VLAN | Name | Prefix | Ports | Purpose |
| --- | --- | --- | --- | --- |
| 10 | MGMT | 10.10.10.0/24 | Gi1/0/23 | Switch management, admin laptop. Switch SVI: 10.10.10.2, gateway 10.10.10.1 |
| 20 | SERVERS | 10.10.20.0/24 | Gi1/0/2–8 | Pi 5, M75s (running; VLAN placement planned), NAS |
| 30 | HOME | 10.10.30.0/24 | Gi1/0/9–16 | PCs, phones, Wi-Fi access point |
| 40 | IOT | 10.10.40.0/24 | Gi1/0/17–22 | Cameras, smart plugs, planned Meshtastic gateways |
| 999 | PARKING | — | unused ports, trunk native | Shutdown / unused |

Other ports:

- **Gi1/0/1** — trunk to the router/firewall; allowed VLANs 10,20,30,40; native VLAN 999
- **Gi1/0/24** and **Gi1/0/25–28** (SFP) — shutdown in the parking VLAN

The switch is Layer 2 in this file. Inter-VLAN routing is left to the router. Commented-out SVIs are included if you later want the 3750G to route instead.

Management access is SSH only (needs a **k9** crypto IOS image), and only from 10.10.10.0/24. HTTP/HTTPS and CDP are disabled; LLDP is enabled.

## Files

- [`c3750g-homelab.cfg`](c3750g-homelab.cfg) — the starter config
- This README — how to load it

## How to load the config

1. If the switch is used, reset it: hold **MODE** for about 10 seconds at boot, or `write erase`, `delete flash:vlan.dat`, and `reload` (answer no to saving).
2. Connect a USB-to-RJ45 console cable to the **CONSOLE** port. Settings: 9600 baud, 8 data bits, no parity, 1 stop bit, no flow control. Linux/macOS: `screen /dev/ttyUSB0 9600`. Windows: PuTTY in serial mode.
3. Answer **no** to the initial setup dialog.
4. Edit every `CHANGE_ME` in the `.cfg` (enable secret and the `admin` user password). Paste in chunks of about 20 lines — old switches drop characters if you paste too fast. Alternatively, serve the file over TFTP:

   ```text
   copy tftp://<laptop-on-mgmt-or-local-ip>/c3750g-homelab.cfg running-config
   ```

   Use a private address, not a public one, and do not commit a live laptop IP into this repo if you add notes later.

5. Verify, then save:

   ```text
   show version          ! image name should include k9 for SSH
   show vlan brief
   show interfaces trunk
   show ip ssh
   write memory
   ```

6. If `crypto key generate` fails, the image lacks crypto. Load a k9 image such as `c3750-ipservicesk9-mz.122-55.SE12.bin` (or `ipbasek9`) before SSH will work.

Do not commit a `show running-config` from a live switch. It can contain the hashed passwords you actually set.
