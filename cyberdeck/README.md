# Pi 5 offline cyberdeck (planned)

A rugged-case build around the **same** Raspberry Pi 5 already in use as the [offline knowledge box](../pi-offline-box/): a ~10 inch touchscreen, mini keyboard, GPS, SDR, offline library, a Meshtastic radio, and a large battery.

**Status:** **planned**. Nothing in the shopping list below was purchased as of the 19 November 2026 plan (America/New_York), except the Pi 5, M.2 HAT, NVMe SSD, and rescue microSD card that are already in use on the bench. Totals leave those owned parts out, and also leave out tax, shipping, and unpriced consumables (wire, screws, panel sheet).

The desk Pi should stay working (IIAB content on NVMe, official 27W supply) **before** any of this is assembled in a case.

## Target

Reference concept: a finished Raspberry Pi 5 cyberdeck (GPS, SDR, worldwide maps, Wikipedia, 24+ hour battery) in a black hard-shell case, with a ~10 inch touchscreen in the lid, a mini wireless keyboard in the base, a main power switch, speaker grilles, panel USB/charge ports, and a telescoping antenna.

## Tiers and power (19 November 2026)

| Tier | Parts total then | What changes |
| --- | --- | --- |
| Budget | $355.63 | Apache 3800 case, 10.1 in resistive 1024×600 screen |
| Better | $526.63 | Pelican 1450 with foam, 10.1 in capacitive 1280×800 screen with case |

Both tiers use a 12V 20Ah (256 Wh) LiFePO4 pack. Runtime figures in the original plan were **estimates**, not measurements:

- About **22 hours** at a default load (medium screen, light Pi load, SDR on), after converter loss
- Past 24 hours only if you dim the screen and leave the SDR off
- A 100 Wh bank was estimated at about 8 hours

A 256 Wh battery **cannot fly** under standard FAA carry-on rules (100 Wh, or 160 Wh with airline approval). Charge LiFePO4 only above freezing.

The RTL-SDR Blog V4 was already discontinued when the plan was written; the plan uses the **V3** dipole kit instead.

## Layout (conceptual, not to scale)

- **Lid:** 10.1 in touchscreen in a plate; HDMI and micro-USB leads loop down the hinge side.
- **Base panel:** keyboard well (Rii i8+), power switch, USB jacks, speaker, SMA antenna jacks.
- **Under the panel:** LiFePO4 pack lying flat, Pi 5 + HAT + SSD, 12V-to-5V 5A USB-C converter and fuse, SDR dongle, GPS puck, and (optional) Meshtastic node on short USB cables.

The Pelican 1450 lid/base depths in the plan were 1.75 in / 4.37 in. Apache 3800 lid depth was not found. **Measure the case and screen frame before cutting.** Screen outline fit was **unverified**.

## Parts list (prices 19 November 2026)

Owned and already in use (not in the totals): Raspberry Pi 5 8GB, M.2 HAT + 512GB NVMe, rescue microSD.

| Part | Budget | Better | Notes |
| --- | --- | --- | --- |
| Case | $39.99 Apache 3800 | $169.95 Pelican 1450 with foam | Interior roughly 15 × 10.5 × 6 in; IP65 / IP67 |
| 10.1 in touchscreen | $69.99 Waveshare resistive 1024×600 | $110.99 Waveshare capacitive 1280×800 with case | HDMI video, USB touch; no extra Pi driver. Resistive has no frame, so you build the mount. Fit unverified. |
| Mini keyboard | $26.99 Rii i8+ | same | 2.4 GHz backlit with touchpad. Confirm the USB dongle on arrival; the listing mixed Bluetooth and 2.4 GHz wording. |
| USB GPS | $11.95 VK-162 | same | u-blox 7; intended for `gpsd` |
| SDR | $49.95 RTL-SDR Blog V3 dipole kit | same | Store listed $44.95–$49.95; the plan used the high figure |
| SMA bulkhead cables, 2-pack | $6.99 | same | Second cable is for a LoRa antenna |
| 12V 20Ah LiFePO4 | $45.59 | same | 256 Wh, 20A BMS; charge only 32–122°F |
| 14.6V 4A LiFePO4 charger | $30.05 Powerwerx | same | Ends in Anderson Powerpole; you splice or crimp the battery end |
| 12V to 5V 5A USB-C converter | $9.99 | same | No USB-PD — see the Pi setting below |
| Fuse holders and fuses | $16.99 | same | You need one holder and a 5A or 7.5A blade fuse |
| Main power switch | $4.95 Adafruit 916 | same | 16 mm rugged metal latching switch |
| Panel USB-A (2) + USB-C | $7.90 + $4.50 | same | Adafruit 908 and 6069 |
| Speaker + I2S amp | $3.95 + $5.95 | same | Adafruit 3W 4 ohm + MAX98357A |
| Pi 5 Active Cooler | $12.95 | same | Skip if already owned |
| Micro-HDMI to HDMI, 1 m | $6.95 | same | Price last checked 5 November 2026 in the plan |

Not in the totals: 14–16 AWG wire, ring terminals, M2.5/M3 hardware, 1/8 in ABS or acrylic panel, velcro, foam, short USB cables.

### Optional Meshtastic node inside the deck

[Meshtastic plan](../meshtastic/). Mount a WisBlock (RAK4631) under the panel, USB to the Pi, antenna to the second SMA bulkhead, kept far from the SDR antenna. The 19 November plan quoted a ZBM2 starter kit at $36.97, not rechecked that day, US 915 MHz to be confirmed with the seller. A 29 November decision was to buy a SenseCAP T1000-E for this project; receipt is not confirmed.

Decide Meshtastic vs MeshCore before flashing (see the mesh notes). Test the node on the bench before it goes in the case.

## Planned build order (not started)

1. Finish the bench Pi: NVMe boot, IIAB content, official 27W supply. Keep the microSD as rescue media.
2. Test every module **outside** the case (screen, SDR++, `gpsd`, keyboard).
3. Test the power chain on the bench: battery → fuse → switch → converter. Measure 5.0–5.2 V at the converter **before** plugging in the Pi. Then enable the 5A USB setting below and log watts with a USB meter.
4. Dry-fit and measure; mark cuts on paper first. Keep holes away from the case seal.
5. Mount the Pi on standoffs and strap the battery flat with foam. Wire battery plus through the fuse and switch to the converter; battery minus straight to the converter. Fit the fuse last.
6. Route lid cables along the hinge with a service loop and strain relief.
7. Burn-in 2–3 hours with the lid closed and watch SoC temperature. If it climbs past 70°C, add airflow or prop the lid. Drilling vents ends the waterproofing.
8. Full discharge test with a normal workload — that number, not the estimate above, is the real runtime.

## Software planned for the deck

| Job | Tool | Notes |
| --- | --- | --- |
| OS | Raspberry Pi OS 64-bit with desktop | Use the release IIAB asks for |
| Library | Internet in a Box | Open it in the Pi's browser |
| SDR | SDR++ or Gqrx | Blacklist `dvb_usb_rtl28xxu` so the dongle is not grabbed as a TV tuner. SDR++ arm64 availability should be checked at install time. |
| GPS | gpsd | VK-162 often appears as `/dev/ttyACM0` |
| Clock | chrony fed by gpsd | Time without internet |
| Live map with a GPS dot | QGIS or Navit plus a regional OSM extract | Called out in the plan as the roughest part, **not tested**. IIAB maps are for browsing, not a turn-by-turn blue dot. |
| Mesh | Meshtastic Python CLI | Offline over USB |

Because the 5V converter has no USB-PD, the plan adds this after you have confirmed the 5A converter and a fused battery:

```text
# /boot/firmware/config.txt
usb_max_current_enable=1
```

Total USB draw (screen, SDR, GPS, keyboard dongle) was estimated near 1.2 A, under the 1.6 A limit. That estimate is untested.

Power-saving habits from the plan: dim the screen, close the SDR app when idle, turn off Wi-Fi/Bluetooth when the dongle and USB already cover input, and **do not run Ollama on battery**.

## Safety

A 256 Wh pack can deliver a lot of current. The fuse is not optional. Use 14–16 AWG, cover the battery terminals, and tie every wire down. Charge only with the 14.6 V LiFePO4 charger, indoors in a New Hampshire winter. Do not fly with this pack. Keep the SDR and LoRa antennas at opposite ends of the case.

## Caveats from the original plan

- Waveshare 10.1 in (B) outline size was not confirmed against the lid. One reseller listed a similar panel at 229 × 143 mm.
- Harbor Freight listed two slightly different Apache 3800 interior sizes.
- Several prices can move; Amazon figures were page prices on 19 November 2026.
- The plan's layout followed a described reference photo; the author of the plan did not treat mechanical fit as verified.

## What is already done vs still to buy

| Item | Status |
| --- | --- |
| Raspberry Pi 5 8GB, M.2 HAT, 512GB NVMe, rescue microSD | **Owned / in use** on the bench |
| Case, screen, keyboard, GPS, SDR, battery, charger, converter, fuse, switch, panel jacks, speaker, cables | **Not purchased** as of 19 November 2026 |
| Meshtastic node | **Planned**; T1000-E purchase decided 29 November 2026, receipt not confirmed |
| Assembly, wiring, burn-in, runtime test | **Not started** |
