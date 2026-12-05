# Pi offline box

A wall-powered Raspberry Pi 5 that boots from NVMe and is meant to serve an offline library (Internet in a Box: Kiwix/Wikipedia, OpenStreetMap, Kolibri, and related content) to devices on the local network.

**Status (5 December 2026, America/New_York):** the Pi boots from the 512GB NVMe drive and the microSD card is kept as a backup. IIAB content downloads are not confirmed complete in this write-up.

Official IIAB install and FAQ:

- <https://download.iiab.io/>
- <https://wiki.iiab.io/go/FAQ>
- Raspberry Pi M.2 HAT+ and NVMe boot: <https://www.raspberrypi.com/documentation/accessories/m2-hat-plus.html>

A longer public content-and-assembly checklist (13 November 2026) is at [Pi Offline Knowledge Box](https://pi-offline-knowledge-box-build-checklist-kmlv.pages.grok.bot/). Recheck Kiwix file sizes before you download; catalogs change.

## Hardware in use

| Item | Detail |
| --- | --- |
| Board | Raspberry Pi 5, 8GB |
| Storage | WD SN740 512GB NVMe, shown as `nvme0n1`, about 476.9G in `lsblk` |
| Adapter | M.2 HAT on the Pi 5 PCIe connector (build plan: official Raspberry Pi M.2 HAT+, 2230/2242 M-key) |
| Power | Official 27W USB-C supply |
| First-boot / rescue media | microSD card (cloned, then removed; kept as a backup of the OS) |

The original kit plan also listed an official Active Cooler and a HighPi Pro 5S case. Those are not separately confirmed in the December setup notes.

Internet in a Box is the Pi path for this library. Official Project NOMAD is x86-64 only and is not what this box runs.

## What we actually ran into

These are the real steps from the December 2026 setup, not a generic FAQ.

### 1. The drive was there — it just was not being used

Early on it looked like the SSD was missing. After a ribbon-cable check and a reboot, `lspci` listed the SN740 ("Non-Volatile memory controller") and `lsblk` showed `nvme0n1` at 476.9G.

The catch: the NVMe still had an old **Windows partition layout**, and the Pi was running entirely off the microSD card. IIAB content would have landed on the card and filled it quickly.

If `lspci` and `lsblk` show nothing at all, work through the "Drive not detected" section below before you try to clone anything.

### 2. Clone the OS to NVMe (this wipes the SSD)

Anything still needed on the SSD has to be copied off first. Then:

1. Open **Accessories → SD Card Copier** on the Pi desktop (or the equivalent if you are on a desktop image).
2. Copy From: `mmcblk0` (the microSD card).
3. Copy To: `nvme0n1`.
4. Tick **New Partition UUIDs**.
5. Start and wait until it finishes.

That copy erases the old Windows partitions and puts a bootable Raspberry Pi OS on the NVMe.

### 3. Boot from NVMe

On a Pi 5, the default boot order tries the microSD card first and then falls through to NVMe. After the copy finished, the working path was:

```bash
sudo poweroff
```

Pull the microSD card, power the Pi back on, and confirm it comes up. Then:

```bash
lsblk
df -h /
```

Root (`/`) should be on `nvme0n1p2` (or the NVMe root partition the copier created), with on the order of ~470G available. Keep the microSD card as a backup of that setup.

`raspi-config` → **Advanced Options** (item 6 on many images) → **Boot Order** → **NVMe/USB Boot** is optional. On some newer `raspi-config` builds, boot order lives under **1 System Options** instead. It was **not required** here: removing the SD card was enough.

If the Pi does not boot with the card out, put the card back in and set NVMe-first in the EEPROM:

```bash
sudo rpi-eeprom-config --edit
```

Set:

```text
BOOT_ORDER=0xf416
```

That value tells the bootloader to try NVMe first, then other devices. Save, exit, and reboot without the microSD card. This EEPROM edit was **not needed** on this build; it is recorded in case a later bootloader change requires it.

### 4. Optional PCIe overlay for third-party HATs

Many third-party M.2 HATs need this line in `/boot/firmware/config.txt`:

```text
dtparam=pciex1
```

The official Raspberry Pi M.2 HAT+ usually does not. Adding the line is harmless if you are unsure. It is unclear whether this Pi needed it; by the time `lspci` was checked, the SN740 was already visible.

An unsupported extra is Gen 3 link speed (`dtparam=pciex1_gen=3`). Official docs do not promise stability. Skip it unless the drive is already detected and you are deliberately testing speed.

## Drive not detected

Work through these in order, with the official 27W supply:

1. **Power off and reseat the PCIe ribbon.** Contacts face inward / toward the board; on the official HAT+ the Pi-side contacts face toward the USB ports, and the HAT-side contacts face up. Both latches must be fully down. A half-seated cable is the usual cause. Use the small port marked PCIe, not a camera connector.
2. **Reseat the SSD.** It should sit flat in the M-key slot and be held by the retention screw. A drive that is tilted up will not appear. Confirm the HAT supports the module length (official HAT+: 2230 and 2242).
3. **HAT power.** If the HAT has pogo pins or a separate power lead, those need solid contact.
4. **Enable PCIe** with `dtparam=pciex1` as above, then reboot.
5. **Firmware:**

   ```bash
   sudo apt update && sudo apt full-upgrade -y
   sudo rpi-eeprom-update -a
   sudo reboot
   ```

6. Check again:

   ```bash
   lspci
   lsblk
   ls -l /dev/nvme*
   sudo dmesg | grep -i nvme
   ```

If `lspci` sees the controller but `lsblk` shows no partitions you want to keep, you can partition and format the drive — or, as we did, clone the running SD card onto it and boot from NVMe.

If the SSD is in a USB enclosure instead of a HAT, use a USB 3 port and run `dmesg | tail -30` right after plugging it in.

## Internet in a Box

Install only after the OS is booting from NVMe, with Ethernet plugged in. Official command (IIAB 8.3 docs):

```bash
curl iiab.io/install.txt | bash
```

The installer uses `sudo` itself. MEDIUM (~16 apps) is a reasonable default; SMALL already includes Kiwix, Kolibri, and OpenStreetMap.

After install, the usual entry points are `http://box.lan`, `http://box`, or the Pi's LAN address. Add content from the Admin Console (Install Content / Kiwix ZIMs / Kolibri), not only by browsing the home page.

**Change the documented default admin and app passwords immediately**, before the box sits on a wider LAN. See the [IIAB FAQ](https://wiki.iiab.io/go/FAQ) for the current default accounts. Do not commit real passwords here.

Large ZIM and Kolibri downloads can take hours. Watch job status and leave 15–20% of the SSD free.

## Content plan (planned, sizes dated 13 November 2026)

These sizes came from download.kiwix.org on 13 November 2026 (America/New_York) unless noted. Recheck before downloading. This is a shopping list for the 512GB drive, **not** a list of files already installed.

Recommended bundle (about 249 GiB of content, plus ~20 GiB estimated for OS + IIAB, on a typical ~477 GiB usable SSD):

| Item | Size then | Why |
| --- | --- | --- |
| English Wikipedia, maxi with pictures | 119G | Core offline encyclopedia |
| English Wiktionary, nopic | 14G | Dictionary |
| English Wikivoyage, maxi | 1.0G | Travel / place guides |
| WikiMed / Wikipedia Medicine, maxi | 1.7G | Focused medical library |
| iFixit English | 3.3G | Repair guides |
| OpenStreetMap, United States (Kiwix ZIM) | 15G | Offline maps; no New England-only ZIM was listed |
| Kolibri: Khan Academy English | ~61 GB (Aug 2025 figure; channel refreshed Feb 2026 — confirm in Kolibri) | Offline lessons and video |
| Stack Exchange homestead set (10 sites) | 4.0G | DIY, gardening, cooking, mechanics, and related |
| Appropedia, maxi | 555M | Appropriate-tech / homestead how-to |
| Ready.gov English | 1.9G | Official US preparedness |
| MedlinePlus English | 1.8G | Consumer health (older snapshot than WikiMed) |
| Plus smaller packs | Gutenberg agriculture/technology/medicine, Wikibooks, Low-tech Magazine, Urban Prepper, CDC Traveler's Health, PhET | See the public checklist linked above |

Full English Gutenberg (~206G) and the large survivorlibrary.com pack (~205G) do not fit alongside Wikipedia maxi and Khan Academy on this drive.

The IIAB map installer may also offer continent packs. Do not install both a full US Kiwix ZIM and a full North America pack without checking the combined size.

IIAB maps are for browsing, not turn-by-turn driving directions.

## After NVMe boot

```bash
df -h /
# Confirm the root filesystem is on the NVMe and has hundreds of gigabytes free
# before starting large IIAB downloads.
```
