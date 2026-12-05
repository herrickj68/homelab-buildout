# Meshtastic mesh (planned)

A license-free LoRa text mesh for short messages and GPS positions when the cell network and home internet are down. This is a **plan**, not a finished network.

**Status (5 December 2026, America/New_York):**

- No nodes are documented as received, flashed, or walk-tested.
- As of the 17 November 2026 shopping plan, nothing had been ordered.
- On 29 November 2026 a decision was made to buy one [Seeed SenseCAP T1000-E](https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-Meshtastic-p-5913.html) ($39.90) as the Meshtastic radio for the [cyberdeck](../cyberdeck/) project. Purchase and delivery are **not confirmed** here.

Prices and stock below were checked **17 November 2026** (America/New_York) unless noted. Recheck before buying.

## What it can and cannot do

Meshtastic sends short text and locations between small radios, with no internet and no cell service. In the US it uses 902–928 MHz (set the app **Region to US**; the radio does not transmit until a region is set). Firmware caps US power at 30 dBm. Messages can hop through a node on high ground. Channels can be encrypted for a private family group. Power draw is low enough for battery and solar use.

It is text only: no voice, no photos, no web pages. Range is line of sight. Hills and wet trees cut it hard. Seeed claims 2–5 km per hop for the T1000-E in typical outdoor use; in hilly woods plan on far less and **test before you trust it**. This is not a phone replacement.

## New Hampshire community note

[NHMesh](https://nhmesh.com/) is the volunteer New Hampshire network. As of the November 2026 plan, most of its infrastructure runs **MeshCore**, a different mesh stack that uses the same class of radios on the same 915 MHz band. Meshtastic and MeshCore **cannot talk to each other directly**. The hardware below can be flashed either way.

- Private family/property mesh: Meshtastic is fine and has the better phone app.
- Joining the wider NH network: ask NHMesh (Discord) which stack to use in your part of the state first.

The public NHMesh Meshtastic channel key is public by design. If you use that community channel, keep a **separate** family channel with its own random key. Do not publish private channel keys in this repo.

Coverage in any given town should be checked on the [NHMesh live map](https://nhmesh.live/) before buying more than a starter node. That check was not completed in the original plan.

## Hardware plan

Both tiers use nRF52840-based boards, which Meshtastic's docs favor for battery and solar use over ESP32.

### Budget tier — $150.69 before shipping and tax (17 Nov 2026)

| Role | Part | Price then |
| --- | --- | --- |
| Home base | [RAK WisBlock Meshtastic Starter Kit](https://store.rakwireless.com/products/wisblock-meshtastic-starter-kit), RAK19007 + OLED (soldered), US915 | $30.99 |
| Family pocket nodes (3) | Seeed SenseCAP T1000-E, $39.90 each | $119.70 |
| Power for the base | USB power bank or charger already on hand | $0 |

The base would sit in an upper window or attic with its stock antenna. Each T1000-E has **no screen**; you read and type in the Meshtastic phone app over Bluetooth.

### Better tier — $361.52 before shipping and tax (17 Nov 2026)

Adds an outdoor antenna for the house, a pocket-sized base with a battery, and a solar node for a high spot.

| Role | Part | Price then |
| --- | --- | --- |
| Home base | [RAK WisMesh Pocket V2](https://store.rakwireless.com/products/wismesh-pocket) (3200 mAh, GPS, OLED, SMA) | $89.97 |
| Base antenna | ALFA AOA-915-5ACM, 5 dBi, N-male, outdoor (Rokland) | $14.97 |
| Base cable | SMA male to N-female, 6 ft, 240-grade low-loss (Rokland) | $19.97 |
| Base mount | L-type wall/pole kit (confirm fit) | $24.97 |
| Remote solar node | RAK WisBlock Starter Kit, RAK19003 + RAK4631, US915 | $24.99 |
| Solar enclosure | WisMesh Unify Enclosure 150x100x45, solar panel, pre-mounted RP-SMA | $52.00 |
| Solar battery | 3.7 V Li-ion/LiPo, example Adafruit #328 2500 mAh | $14.95 |
| Pocket nodes (3) | SenseCAP T1000-E | $119.70 |

Seeed listed an automatic 10% discount on two or more T1000-E units; confirm at checkout.

### Other boards considered (not in the default kit)

| Board | Price then | Why you might pick it |
| --- | --- | --- |
| LilyGO T-Echo (e-ink, GPS) | $48.49 LilyGO / $64.97 Rokland US | Screen in sunlight; no phone needed to read messages |
| LilyGO T-Deck Plus | $77.16 (Meshfield, 5 Nov 2026) | Keyboard and screen; recheck LilyGO before buying |
| Heltec WiFi LoRa 32 V4 (Rokland) | $26.97 | Cheapest Wi-Fi board, useful as an MQTT gateway to the Pi; needs your own case and battery |
| RAK WisMesh Repeater Mini V1/V2 | $99 / from $89.90 | Easiest solar repeater; **sold out** at RAK on 17 Nov 2026 |

A later cyberdeck plan (19 November 2026) also listed a ZBM2 WisBlock starter kit (RAK4631 + RAK19007) at $36.97 as an optional node **inside the deck**, with the antenna on a panel SMA. That price was not rechecked on 19 November.

## Setup outline (untested on this project)

None of these steps have been run on owned hardware yet.

1. Confirm the USB cable carries data, not just power. **Attach the antenna before applying power** — Meshtastic warns that transmit without an antenna can damage the radio.
2. Update firmware in Chrome or Edge at [flasher.meshtastic.org](https://flasher.meshtastic.org/). nRF52 boards use a drag-and-drop UF2 file.
3. Install the Meshtastic app and pair over Bluetooth. **Change the factory-default Bluetooth PIN immediately** (the current default is documented in Meshtastic's getting-started guide).
4. Set **LoRa → Region → US**. Nothing transmits until you do.
5. Give each node a long name and a 4-character short name (examples: `HOUSE` / `HS01`, `RIDGE` / `RDGE`).
6. Create a private family channel with a random encryption key and share it by QR code. Do not reuse the default key. Do not commit keys here.
7. Assign roles and keep hop limit at 3:

   | Node | Role | Why |
   | --- | --- | --- |
   | Pocket nodes (T1000-E, Pocket V2) | CLIENT | Normal carried node |
   | Home base | CLIENT_BASE | Rebroadcasts for nodes marked as favorites |
   | Remote solar node | ROUTER_LATE | Fills your own dead spots without crowding the air |
   | Anything you are unsure about | CLIENT | Meshtastic's default advice |

8. Fixed nodes can have a fixed position so distance readouts work. If you ever join a **public** map, fuzz that position. Do not publish precise home coordinates in this repo.
9. Walk-test coverage before permanent mounts. Export each node's config after it works.

```bash
# On a Pi or laptop, after the Python CLI is installed — not yet done here
meshtastic --export-config > base-node.yaml
meshtastic --set device.role CLIENT_BASE
meshtastic --set device.role ROUTER_LATE
```

## Antennas, height, and winter power (plan notes)

- Height beats amplifier gain. Get the antenna above the tree line or onto a ridge before buying a high-gain stick. A 3–6 dBi omni is the intended range; higher gain flattens the pattern and can miss uphill/downhill nodes.
- Keep the antenna vertical and away from large metal. Keep coax short. Never key the radio without an antenna.
- Seal outdoor connectors and ground a mast. A lightning arrestor belongs on a tall outdoor feed.
- **Do not charge lithium cells below 0°C / 32°F.** That includes Li-ion, LiPo, and LiFePO4. Use a pack with a low-temperature charge cutoff, or charge indoors. Discharge still loses capacity in a deep freeze.
- RAK WisBlock base boards charge at normal Li-ion voltage — do not hang a LiFePO4 cell on them without a proper LiFePO4 charge path.
- The Pocket V2 documents temperature monitoring that stops charging in extreme conditions, which is why it was the safer outdoor-facing base in the plan. The solar-enclosure battery path was not confirmed to have the same cutoff; treat a remote solar node as seasonal until that is checked.
- Size solar for several sunless days, tilt the panel steeply so snow slides off, and use a gasketed box with desiccant.
- Check battery connector polarity against RAK's guide before plugging a pack in.

## Tie-in to the Raspberry Pi 5 (planned)

The intended home-base setup is a USB data cable from the base node to the Pi, then the Meshtastic Python CLI:

```bash
sudo apt install pipx
pipx install "meshtastic[cli]"
pipx ensurepath
sudo usermod -aG dialout $USER
# log out and back in

meshtastic --info
meshtastic --listen | tee -a ~/mesh-log.txt
meshtastic --sendtext "Hello from the Pi"
```

These commands have **not** been run on this Pi yet.

- Keep the log on the NVMe so it survives reboots.
- The official web client is meant to be used from a laptop or phone, not hosted on the Pi by default.
- MQTT is optional. If you turn it on, point it at a Mosquitto instance **you** run, leave map reporting off, and never publish the family channel to the public MQTT server. The T1000-E and RAK nodes have no Wi-Fi, so a phone Client Proxy or an ESP32 gateway (for example the Heltec V4) is required.
- A USB LoRa stick (for example Elecrow MeshStick) plus `meshtasticd` could turn the Pi itself into a node. That stick was out of stock when the plan was written and is not part of the kit.

## Sources

- [Meshtastic getting started](https://meshtastic.org/docs/getting-started/)
- [Device roles](https://meshtastic.org/docs/configuration/radio/device/)
- [Region / initial config](https://meshtastic.org/docs/getting-started/initial-config/)
- [MQTT module](https://meshtastic.org/docs/configuration/module/mqtt/)
- [Python CLI](https://meshtastic.org/docs/software/python/cli/installation/)
- [Web flasher](https://flasher.meshtastic.org/)
- [Cold-weather operation notes](https://wiki.meshamerica.com/books/diy-build-guides/page/cold-weather-winter-operation)
- [NHMesh](https://nhmesh.com/) · [live map](https://nhmesh.live/) · [Meshtastic vs MeshCore](https://nhmesh.live/kb?section=meshtastic-vs-meshcore)
