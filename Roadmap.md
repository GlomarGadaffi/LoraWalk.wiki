# Roadmap

This page describes what LoraWalk does today, what it does not do, and what might come next. It is written as engineering, not marketing. The limitations are listed with the same enthusiasm as the working features, because knowing what a system cannot do is as useful as knowing what it can.

---

## Working Features

| Feature | Notes |
|---|---|
| FSK voice over radio | 19.2 kbps, 914.6 MHz, SX1262 |
| Codec2 Mode 3200 compression | 3.2 kbps, 8 bytes per 20 ms frame |
| Push-to-talk via BOOT button | Non-blocking debounce via `millis()` |
| Thread-safe ring buffers | FreeRTOS mutex-protected, O(1) push/pop operations |
| Self-MAC filtering | ESP32-S3 EFuse MAC used as device identifier |
| Dual-core task separation | Audio on Core 1, radio on Core 0 |
| CRC error rejection | Hardware CRC on SX1262; corrupted packets discarded |
| Data whitening | Spectrum flattening, helps with regulatory compliance |
| Board variant support | V1.0 (MSM261 I2S) and V1.1 (MP34DT05TR PDM) |
| Saturating audio gain | int32_t intermediate prevents silent wrap-around clipping |
| Bounded RX buffer | Drops oldest data on overrun, prevents OOM crash |
| RSSI reporting | Serial output on each received packet |
| Mode switch buffer flush | TX/RX ring buffers cleared on PTT toggle to prevent stale audio |

---

## Current Limitations

These are real constraints, honestly stated.

**No encryption.** Transmissions are plaintext FSK. Anyone with a compatible radio and matching sync word can receive and decode your audio. Treat LoraWalk like a CB radio: assume you can be heard by anyone nearby.

**No addressing.** There is no destination addressing beyond the self-MAC filter (which only prevents echo). In a group of three or more units, all units receive all transmissions simultaneously. There is no selectcall, no private channel, no group management.

**No squelch.** The receiver is always on. Weak signals below usable quality still get decoded and played back as audio artifacts. There is no signal-strength threshold that silences the speaker.

**Point-to-point only.** No relay, no mesh, no digipeater. If two units cannot hear each other directly, they cannot communicate through a third unit.

**No power management.** Deep sleep is not implemented. The ESP32-S3 and radio run at full power continuously. Battery life is constrained by raw current draw, not intelligent sleep management.

**No frequency agility.** Frequency is fixed at compile time. No scanning, no channel hopping. Frequency conflicts require a reflash.

**No VOX.** Voice-operated transmission is not implemented. PTT is the only TX trigger.

**Single codec mode.** Codec2 Mode 3200 is the only option. Lower-rate modes (2400, 1400, 1200, 700C bps) are not selectable at runtime.

**No display.** No screen, no LED state indication, no visual feedback for signal strength or battery. Serial monitor is the diagnostic interface.

---

## Near-Term Planned Features

Straightforward extensions of the current architecture:

- **RSSI-based squelch** — discard received packets below a configurable signal strength threshold, reducing artifact playback in marginal conditions
- **LED status indicators** — TX/RX state, received RSSI indication via brightness or blink pattern, visible without a serial monitor
- **Configurable codec mode** — runtime selection among Codec2 Mode 3200, 2400, and 1400 for range/quality trade-off
- **Deep sleep in RX mode** — radio interrupt wake, significant battery life extension
- **VOX mode** — microphone amplitude threshold triggers transmission automatically

---

## Medium-Term Planned Features

Requiring more significant architecture changes:

- **Destination addressing** — extend the 12-byte packet header to include a destination MAC, enabling selective communication among multiple units in range
- **Lightweight encryption** — AES-128 or ChaCha20 applied to payload bytes before transmission, with pre-shared key configuration at flash time
- **Channel selection** — compile-time or button-selectable frequency channels within the ISM band, enabling multiple independent pairs in proximity
- **Display support** — OLED or e-ink showing signal strength, battery level, TX/RX mode, and call duration without requiring serial monitor

---

## Long-Term Possibilities

Requiring substantial new engineering:

- **Relay/digipeater mode** — a third unit receives and retransmits, extending range beyond direct line of sight
- **Codec2 700C** — the 700 bps mode produces intelligible speech at remarkably low bit rates, potentially enabling LoRa CSS modulation and dramatically extended range at reduced audio quality
- **Meshtastic gateway** — bridge LoraWalk voice into a Meshtastic mesh network for range extension through existing infrastructure
- **PTT-over-internet relay** — hybrid mode where out-of-range units bridge through an internet relay, preserving the radio interface for local use

---

## A Note on Scope

LoraWalk does one thing: it carries your voice from one radio to another, without infrastructure, across useful distances, with acceptable latency. Every feature on the roadmap is measured against whether it serves that purpose without compromising what already works.

The best features are often the ones not added. A device that does one thing well is more useful than one that does twelve things adequately. The roadmap is a possibility space, not a promise.

The electrons are already doing their part. The physics is already working. The rest is just careful engineering.
