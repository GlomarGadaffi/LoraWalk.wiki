# LoraWalk

**Just you, a friend, some electrons, and the laws of physics.**

No towers. No SIM cards. No monthly bill. No data centers tracking which frequency you prefer. LoraWalk is a voice communication device built on LoRa radio — a technology that trades raw speed for extraordinary range by spreading signals so thin across time and frequency that they disappear into the noise floor and come out the other side, intact, kilometers away.

You press a button. You talk. Your voice becomes numbers (Codec2, Mode 3200 — 8 bytes per 20ms frame, extraordinarily efficient). Those numbers become radio packets. The packets fly through the air at the speed of light. On the other end, the process reverses. Your friend hears you. The whole round trip takes somewhere between 100 and 250 milliseconds, which is honest and real and usable, the way a transatlantic phone call used to feel before the internet ironed out all the texture.

This is not a product. It is a project. It is beautiful engineering that does one thing without compromise.

---

## What LoraWalk Is

- A push-to-talk voice communicator using the SX1262 LoRa/FSK radio transceiver
- Voice compressed with Codec2 Mode 3200 (3.2 kbps, open-source, royalty-free)
- Point-to-point — two devices, direct radio link, no routing, no infrastructure
- Built on ESP32-S3, assembled with PlatformIO
- MIT licensed, fully open source

## What LoraWalk Is Not

- A replacement for your cell phone (no internet, no contact lists, no group calls)
- A LoRa mesh node (no Meshtastic, no packet relay, no multi-hop)
- Long-range encrypted comms (no encryption currently — treat it like a CB radio)
- A finished product (this is living firmware, not a consumer device)

---

## System Architecture

```
[Microphone] -> [I2S Bus] -> [ESP32-S3 Core 1] -> [Codec2 Encode]
                                                        |
                                               [TX Ring Buffer]
                                                        |
[ESP32-S3 Core 0] -> [SX1262 FSK TX] -> ~~~ Radio ~~~

~~~ Radio ~~~ -> [SX1262 FSK RX] -> [ESP32-S3 Core 0]
                                             |
                                    [RX Ring Buffer]
                                             |
                           [ESP32-S3 Core 1] -> [Codec2 Decode]
                                                      |
                                            [Speaker Ring Buffer]
                                                      |
                                    [MAX98357A Amp] -> [Speaker]
```

Audio tasks live on Core 1. Radio tasks live on Core 0. They communicate through thread-safe ring buffers.

---

## Key Specifications

| Specification | Value |
|---|---|
| Radio IC | SX1262 (or SX1268 for 433/470 MHz) |
| Modulation | FSK @ 19.2 kbps |
| Frequency | 914.6 MHz (US ISM) |
| TX Power | 22 dBm |
| Voice Codec | Codec2 Mode 3200 |
| Codec bit rate | 3.2 kbps |
| Frame size | 8 bytes / 20 ms |
| Packet payload | 40 bytes (5 frames = 100 ms of audio) |
| Packet total | 52 bytes (12-byte header + 40-byte payload) |
| Air time per packet | ~22 ms @ 19.2 kbps |
| Estimated latency | 120-250 ms end-to-end |
| Microcontroller | ESP32-S3 |
| Sample rate | 8 kHz (telephony quality) |
| Audio gain | 5x (configurable, with int32 saturation) |

---

## Navigation

| Page | What You Will Find |
|---|---|
| [Hardware](Hardware) | BOM, board variants, antenna rules, power, enclosures |
| [Getting-Started](Getting-Started) | PlatformIO setup, build, flash, first call |
| [LoRa-Concepts](LoRa-Concepts) | Why LoRa works, frequency bands, latency budget |
| [Configuration](Configuration) | All #define constants, airtime formulas, trade-off tables |
| [Roadmap](Roadmap) | What works, what doesn't, what comes next |

---

## The Philosophy

Radio communication used to require understanding. You had to know your frequencies, your propagation conditions, your antenna theory. Then mobile networks abstracted all of it away into a glass rectangle, and most people forgot that voice is, at its core, a physical phenomenon — pressure waves in air, converted to electrical signals, converted to radio waves, traveling at the speed of light.

LoraWalk puts the physics back in your hands. The antenna is exposed. The frequency is configurable. The latency is real. That is not a bug. That is the point.
