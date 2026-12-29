# Android phone server — Galaxy S20 + Homedroid (planned)

An old Samsung Galaxy S20 reused as a small, low-power home server with **Homedroid**, a free, open-source Android app that runs Jellyfin, Immich, Home Assistant, file sharing from a USB drive or microSD card, and a local AI model. It needs no root and no Termux.

**Status (9 December 2026, America/New_York):** **planned**. Nothing in this section has been installed or tested on the phone. This page is a setup plan, not a completed build.

## Credit

- Idea: an Instagram reel from [frames.explains](https://www.instagram.com/reel/DgvZXQKIPqS/) describing Homedroid as a way to turn an old Android phone into a home server.
- Software: [sudiptacmd/homedroid](https://github.com/sudiptacmd/homedroid) by Sudipta Goswami and contributors, GPL-3.0. Latest release at the time of writing: [v1.1.0](https://github.com/sudiptacmd/homedroid/releases/tag/v1.1.0) (8 December 2026).

Use the upstream README and release notes for current versions. This repository does not copy them.

## Why

- **Reuse an old phone.** A phone in a drawer already has a CPU, storage, Wi-Fi, and a built-in battery that rides through short power blips.
- **Low power.** A phone draws only a few watts, far less than an always-on desktop.
- **Simple install.** One APK, then a web dashboard on port 8800 to install the modules you want. Homedroid bundles its own tools and runs Linux apps inside Alpine Linux under PRoot.

## About Homedroid (checked 9 December 2026)

| Item | Finding |
| --- | --- |
| Repository | [github.com/sudiptacmd/homedroid](https://github.com/sudiptacmd/homedroid), created 29 September 2026, actively maintained |
| License | GPL-3.0 |
| Install source | Signed APKs on GitHub Releases only (no F-Droid listing found). Obtainium can follow the GitHub releases for update notices. |
| Download check | The v1.1.0 arm64 APK matched the published `SHA256SUMS` file |
| Requirements | Android 8 or newer; 64-bit recommended (Immich and local llama.cpp need 64-bit) |
| Caveats | Young project with frequent releases; sideloaded APK; the security reviews in the repo were done by the project itself; the dashboard on port 8800 is plain HTTP on the LAN |

## Galaxy S20 compatibility

| Item | Galaxy S20 | Homedroid need |
| --- | --- | --- |
| RAM | 8 GB or 12 GB LPDDR5 | 6 GB or more recommended for Immich or local AI |
| CPU | 64-bit Snapdragon 865 (US) or Exynos 990 | 64-bit recommended |
| Android | Up to Android 13 / One UI 5.1 | Android 8 or newer |
| Storage | 128 GB; microSD on most models | Leave room for modules (Immich about 1.6 GB, Home Assistant about 900 MB, Jellyfin about 420 MB) |

**Compatible on paper.** One known Samsung-specific problem is listed under [USB drives](#usb-drives-and-microsd-cards) below.

### Android 12+ child-process limit

Android 12 and newer can kill apps that run many child processes, which can stop Homedroid's services. The app's own guidance (Settings, "Keep services reliable") is this one-time change from a computer with [Android platform tools](https://developer.android.com/tools/releases/platform-tools) and USB debugging enabled:

```bash
adb shell device_config set_sync_disabled_for_tests persistent
adb shell device_config put activity_manager max_phantom_processes 2147483647
```

Only needed if services keep getting stopped. It relaxes an Android limit system-wide.

## Setup plan

1. **Prep the phone.** Sign out of the Google and Samsung accounts, then factory reset (Settings → General management → Reset) so the phone starts clean.
2. **Update.** Skip signing into Google if offered. Install the latest available updates (the S20 stays on Android 13) and join the home Wi-Fi.
3. **Install Homedroid.** From the [v1.1.0 release](https://github.com/sudiptacmd/homedroid/releases/tag/v1.1.0), download `homedroid-1.1.0-arm64-v8a.apk` on the phone and, if possible, compare its SHA-256 with the release's `SHA256SUMS` file. Allow installs from the browser when Android asks, then install.
4. **Start the server.** Open Homedroid and tap **Start server**. From a computer on the same network, open the dashboard address it shows (`http://<phone-ip>:8800`) and log in with the password shown under **Dashboard login**. Do not commit that password or the phone's IP here.
5. **Keep it running in the background.** In Homedroid, go to Settings → Battery settings and allow background running. Then apply the [Samsung battery settings](#samsung-battery-settings) below.
6. **Optional.** Run the [adb commands](#android-12-child-process-limit) above once if services are being killed.
7. **Install modules one at a time.** Start with a light one such as Home Assistant or file sharing, then try Jellyfin or Immich.
8. **Remote access.** Install the Tailscale module from the dashboard and follow its login link. Use its HTTPS option for the dashboard. Do not port-forward Homedroid ports on the home router.
9. **Extra storage.** Add a USB drive through a USB-C OTG adapter, or a microSD card. See the note below.

## Samsung battery settings

A phone used as a server lives on its charger, so set Samsung's battery limits up front:

| Setting | Where (One UI 5.1) |
| --- | --- |
| Never sleeping apps: add Homedroid | Settings → Battery and device care → Battery → Background usage limits → Never sleeping apps → + |
| Unrestricted battery use for Homedroid | Settings → Apps → Homedroid → Battery → Unrestricted |
| Protect battery (85% charge limit) | Settings → Battery and device care → Battery → More battery settings → Protect battery |

## USB drives and microSD cards

Homedroid can show a USB OTG drive or microSD card in its Files page and let modules store media there. Settings and databases stay on internal storage, because removable drives are often FAT32 or exFAT. FAT32 cannot hold files over 4 GB; exFAT can.

**Known issue:** [issue #82](https://github.com/sudiptacmd/homedroid/issues/82) reports a USB drive (exFAT, and an NTFS hard drive) that shows in Samsung's My Files but not in Homedroid on a **Galaxy S20+**. A later release improved drive detection, but the reporter still could not see the drive as of 8 December 2026. The maintainer's suggestion: grant Homedroid **All files access**, then do a **full phone reboot with the drive plugged in**. A **microSD card** avoids the OTG path entirely and is the simpler workaround on this phone.

## Caveats

- **No Android security updates.** Samsung ended security updates for the S20 series in April 2025. Keep the phone on the home LAN or Tailscale, and never expose it with port-forwarding.
- **Battery wear and swelling.** A lithium battery held at full charge while warm wears out and can swell. Use Protect battery (85%), keep the phone ventilated, and stop using it if the battery swells. Homedroid 1.1.0 added an experimental "Battery guard" that switches a smart plug on and off to hold the charge between two levels; it has not yet been tested with a real plug.
- **Performance.** Fine for light services. PRoot adds overhead, Jellyfin transcoding is heavy, and Wi-Fi is slower and less reliable than a wired desktop.
- **Backups.** Homedroid is a young app. Keep a second copy of anything important somewhere else.

## Role split with the M75s and the Pi 5

The [ThinkCentre M75s Proxmox server](../home-server/) (running Proxmox VE) is the planned main home for Immich and Jellyfin, with wired Ethernet and more RAM and disk. The [Raspberry Pi 5](../pi-offline-box/) stays the offline library (Internet in a Box) and small-model AI box. The S20 fits best as a low-power Home Assistant box, or as a test and spare server for trying Homedroid; if Immich is ever run on both, the phone could hold an extra copy of the photo library.

## Status checklist

| Item | Status |
| --- | --- |
| Reel and Homedroid repo reviewed | Documented 9 December 2026 |
| Galaxy S20 prepared (reset, updated) | Not started |
| Homedroid installed | Planned |
| Samsung battery settings | Planned |
| adb child-process change | Optional; not done |
| Modules (Home Assistant, file sharing, others) | Planned |
| Tailscale | Planned |
| USB drive or microSD storage | Planned; see issue #82 |
