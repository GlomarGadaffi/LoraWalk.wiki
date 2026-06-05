# Getting Started

This guide takes you from a bare LILYGO T3-S3 MVSR board to two LoraWalk units exchanging voice. You will need two boards, two antennas, and approximately 30 minutes of patient attention. The most important step is listed first because it bears repeating.

**Attach the antenna before you power on. Both of them.**

---

## Prerequisites

- [PlatformIO IDE](https://platformio.org/) — install via the VS Code extension or as a standalone CLI tool
- [Git](https://git-scm.com/) — for cloning the repository
- A USB-C cable that actually carries data (charging-only cables are a special kind of frustration)
- Two LILYGO T3-S3 MVSR boards (V1.0 or V1.1 — note which revision you have)
- Two 915 MHz antennas with SMA connectors
- A second person, or a willingness to walk back and forth across a room talking to yourself

---

## Step 1 — Clone the Repository

```bash
git clone https://github.com/GlomarGadaffi/LoraWalk.git
cd LoraWalk
```

---

## Step 2 — Configure Board Variant

Open `platformio.ini`. Locate the `build_flags` section and ensure the correct board revision is defined:

**For V1.0 (MSM261 microphone):**
```ini
build_flags =
    -D T3_S3_MVSRBoard_V1_0
```

**For V1.1 (MP34DT05TR microphone):**
```ini
build_flags =
    -D T3_S3_MVSRBoard_V1_1
```

Getting this wrong will compile but produce no audio from the microphone. The two boards use different I2S modes (standard vs. PDM) and different enable pin polarities. The `#error` guard catches a missing define; it will not catch a wrong one.

---

## Step 3 — Install Dependencies

PlatformIO handles library installation automatically on first build. The key dependencies are:

- **RadioLib** — SX1262 driver and FSK protocol stack
- **Arduino_DriveBus_Library** — I2S audio abstraction for LILYGO boards
- **codec2** — Codec2 speech codec (open-source, by David Rowe)

If PlatformIO cannot resolve a library, check that `lib_deps` in `platformio.ini` points to the correct library identifiers. The codec2 library for Arduino/ESP32 may require a specific fork — consult the repository's `platformio.ini` for the exact source reference.

---

## Step 4 — Build

```bash
pio run
```

A successful build ends with something like:

```
RAM:   [==        ]  17.3% (used 56732 bytes from 327680 bytes)
Flash: [====      ]  38.1% (used 997432 bytes from 2621440 bytes)
========================== [SUCCESS] ==========================
```

Codec2 is not a small library. Flash usage will be significant. This is expected.

---

## Step 5 — Antenna First, Then Power

Connect the 915 MHz antenna to the SMA connector on the board.

This is not optional. This is not a suggestion. Transmitting without an antenna risks permanent damage to the SX1262 PA stage. The radio has no protection circuit against reflected power. You will probably survive once. You will probably not survive ten times.

Antenna. Then USB. In that order.

---

## Step 6 — Flash

```bash
pio run --target upload
```

If the ESP32-S3 does not enter download mode automatically, hold the BOOT button while pressing RESET, then release RESET, then release BOOT. This forces the ROM bootloader. PlatformIO will detect the port automatically on most systems; if it does not, specify it in `platformio.ini`:

```ini
upload_port = /dev/ttyUSB0   ; Linux/Mac
upload_port = COM3            ; Windows
```

Flash both boards.

---

## Step 7 — Open Serial Monitor

```bash
pio device monitor --baud 115200
```

On startup you should see:

```
[SX1262] Initializing FSK ... Success!
Audio Engine: 160 samples/frame, 8 bytes/frame, 5 frames/packet (100ms)
<<< LISTEN MODE >>>
```

If you see `Failed, code -2` on radio initialization, check SPI wiring and antenna connection. If you see `Codec2 Init Failed!`, verify the codec2 library is correctly installed.

---

## Step 8 — First Call Test

1. Place both powered units within line of sight (same room works fine).
2. On Unit A, press the BOOT button. Serial monitor shows `>>> TALK MODE <<<`.
3. Speak into the microphone.
4. On Unit B, serial monitor shows received RSSI: `RX: -45 dBm` (value varies with distance).
5. Audio plays through Unit B's speaker.
6. Press BOOT on Unit A again to release (`<<< LISTEN MODE >>>`).
7. Press BOOT on Unit B to reply.

The latency you hear is real. At 100 ms per packet plus codec framing and buffer time, expect 120–250 ms of end-to-end delay. This is the physics of the system. See LoRa-Concepts for an honest accounting of where every millisecond goes.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| No radio init | Wrong SPI pins or missing antenna | Check `pin_config.h`, connect antenna |
| No audio out | Wrong board define | Set correct `T3_S3_MVSRBoard_V1_x` |
| Audio distorted | `AUDIO_GAIN` too high | Reduce from 5 toward 2 |
| Self-echo | Self-MAC filter not working | Verify both units have unique EFuse MACs |
| No RX packets | Frequency mismatch between units | Ensure both use identical `FSK_FREQ` |
| OOM crash | RX buffer overflow under poor signal | Increase `Radio_Rx_Ring` capacity |
