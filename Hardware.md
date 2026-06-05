# Hardware

LoraWalk is built around the LILYGO T3-S3 MVSR development board — a purpose-designed module that integrates the ESP32-S3 microcontroller, SX1262 LoRa radio, MSM261 MEMS microphone, and MAX98357A audio amplifier onto a single board. Everything you need to make voice travel through the air is already soldered together.

---

## Bill of Materials

| Component | Part | Notes |
|---|---|---|
| Main Board | LILYGO T3-S3 MVSR V1.0 or V1.1 | Includes MCU, radio, mic, amp |
| Microcontroller | Espressif ESP32-S3 | Dual-core Xtensa LX7, 240 MHz |
| Radio IC | SX1262 | FSK/LoRa, -148 dBm sensitivity |
| Microphone (V1.0) | MSM261 | I2S MEMS microphone |
| Microphone (V1.1) | MP34DT05TR | PDM MEMS microphone |
| Amplifier | MAX98357A | I2S class D, 3.2W |
| Antenna | SMA whip, 915 MHz tuned | MANDATORY. Not optional. See warning. |
| Speaker | 8 ohm, 0.5–3W | Match your enclosure volume |
| Battery | LiPo 3.7V, 500–2000 mAh | Any JST-PH 2.0 compatible cell |
| Push-to-Talk Button | Tactile switch on GPIO 0 | Uses onboard BOOT button |
| USB Cable | USB-C | For flashing and power |

---

## Antenna Warning

This section has its own heading because it deserves it.

**NEVER power up the radio and transmit without an antenna connected.**

The SX1262 is capable of 22 dBm output power. That is ~160 milliwatts. Without an antenna, that energy reflects back into the PA stage. One transmission without an antenna will not always kill the chip immediately. Several will. Eventually it will fail silently — you will get no error, just a radio that no longer receives anything useful, and you will spend a long time debugging what is actually a dead front end.

The antenna rule is simple:
1. Connect antenna.
2. Power on.
3. In that order. Every time.

For 915 MHz, a quarter-wave whip is 8.2 cm. A half-wave dipole is 16.4 cm. The LILYGO board ships with an SMA connector — use a proper 915 MHz antenna rated for the band. Duck antennas marketed as "LoRa antennas" vary wildly in quality; a properly tuned whip will outperform a cheap flexible duck consistently.

---

## Board Variants

The firmware supports two board revisions, selected by compile-time define:

| Board Revision | Define | Microphone | I2S Mode |
|---|---|---|---|
| V1.0 | `T3_S3_MVSRBoard_V1_0` | MSM261 (I2S standard) | `I2S_MODE_MASTER` |
| V1.1 | `T3_S3_MVSRBoard_V1_1` | MP34DT05TR (PDM) | `I2S_MODE_PDM` |

Select the correct variant in your `platformio.ini` build flags. The firmware will refuse to compile without one of these defines — a deliberate `#error` guard prevents silent misconfiguration. If you are building a custom board with a different ESP32-S3 module and an external SX1262, you will need to update `pin_config.h` to match your wiring: `LORA_CS`, `LORA_SCLK`, `LORA_MISO`, `LORA_MOSI`, `LORA_DIO1`, `LORA_RST`, and `LORA_BUSY`.

---

## Power Requirements

| Mode | Approximate Current | Notes |
|---|---|---|
| Idle / Receive | 80–150 mA | Radio in continuous receive, ESP32-S3 active |
| Transmitting | 180–280 mA | SX1262 at 22 dBm, codec running |
| Deep sleep | Not implemented | Future roadmap item |

At 22 dBm, the SX1262 draws approximately 120 mA from its supply. The ESP32-S3 adds another 80–100 mA when both cores are active. Plan your battery accordingly:

- **500 mAh LiPo**: approximately 2 hours mixed use, 1.5 hours heavy TX
- **1200 mAh LiPo**: approximately 5 hours mixed use
- **2000 mAh LiPo**: approximately 8 hours mixed use

The LILYGO T3-S3 MVSR includes onboard LiPo charging via USB-C at approximately 500 mA charge rate.

---

## Enclosure Options

LoraWalk has no official enclosure. This is an opportunity.

**Handheld PTT form factor (recommended):** A 3D-printed case with a side-mounted PTT button wired to GPIO 0, a small speaker grille, an SMA passthrough for the antenna, and a USB-C cutout for charging. Keep the board upright so the SMA connector clears the lid.

**Clip-mount field unit:** A thin rectangular enclosure with a belt clip and a 1200 mAh cell, roughly the size of a classic walkie-talkie handset.

**Breadboard/workbench:** For development, the bare LILYGO board works fine. Do not forget the antenna and do not drop it.

Suggested materials: PETG for toughness, ASA for outdoor UV resistance. The board generates mild heat during TX — leave a few millimeters of clearance around the radio module.

---

## SX1268 Variant Note

The SX1268 is pin-compatible with the SX1262 and designed for 410–810 MHz operation, covering 433 MHz and 470 MHz ISM bands used in parts of Asia and Europe. To use SX1268, replace the `SX1262` RadioLib object with `SX1268` and adjust `FSK_FREQ` accordingly. The register map and API are identical — RadioLib handles the abstraction cleanly.
