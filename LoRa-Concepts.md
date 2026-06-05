# LoRa Concepts

LoRa is a way of making radio waves stubborn. It takes a signal, stretches it across a wide frequency range over a long period of time, and makes it so statistically persistent that receivers can pull it out of noise that would bury any conventional signal. The cost is time. The benefit is range. LoraWalk makes a specific set of choices about where on that trade-off curve to sit.

---

## FSK vs. LoRa (CSS): What LoraWalk Actually Uses

LoRa is a trademarked modulation scheme built on Chirp Spread Spectrum (CSS). The SX1262 chip supports both CSS/LoRa modulation and conventional FSK (Frequency Shift Keying).

LoraWalk uses **FSK at 19.2 kbps**, not CSS/LoRa modulation.

| Property | LoRa CSS | FSK @ 19.2 kbps |
|---|---|---|
| Raw data rate | 0.3 – 37.5 kbps (depends on SF) | 19.2 kbps (fixed) |
| Sensitivity | -137 to -148 dBm | ~-108 dBm |
| Range | Exceptional (10+ km) | Good (1–5 km, condition dependent) |
| Latency per packet | High (SF12 = ~2 seconds/packet) | Low (~22 ms for 52-byte packet) |
| Suitability for voice | Poor — too slow | Excellent |

Voice requires packets to arrive in roughly real time. Codec2 Mode 3200 produces frames every 20 ms. With LoRa at SF12, the air time for a single packet can exceed 2 seconds — you would wait 100 frame-lengths to transmit one second of speech. FSK at 19.2 kbps transmits the same 52-byte packet in about 22 ms, with comfortable headroom.

The SX1262 chip is still the hardware. "LoRa" in the chip name refers to the chipset family, not the modulation in use. LoraWalk uses LoRa-family hardware running FSK modulation. The range is real. The mechanism is FSK.

---

## Chirp Spread Spectrum — The Concept You Are Not Using But Should Understand

CSS works by sweeping the carrier frequency across a defined bandwidth in a chirp — a signal whose frequency increases (up-chirp) or decreases (down-chirp) over time. LoRa encodes data by shifting the phase of these chirps.

The key property of spread spectrum is processing gain: because the signal energy is distributed across a wide bandwidth, the receiver correlates across that entire bandwidth to reconstruct the signal. This means the receiver can detect signals below the thermal noise floor — a capability conventional FSK does not have.

The Spreading Factor (SF7 through SF12) controls how many chips encode a single symbol:
- SF7: 128 chips/symbol — fastest, shortest range
- SF12: 4096 chips/symbol — slowest, longest range, below-noise detection

Each step up in SF roughly doubles air time and adds ~2.5 dB of link budget. It is a beautiful mathematical trade-off, and for LoraWalk's voice application, it is the wrong end of the curve to occupy.

---

## Frequency Bands

| Region | Frequency | Max Power | Notes |
|---|---|---|---|
| United States | 902–928 MHz | 30 dBm EIRP | LoraWalk defaults to 914.6 MHz |
| European Union | 863–870 MHz | 14–27 dBm (varies by sub-band) | Duty cycle limits apply |
| Australia | 915–928 MHz | 30 dBm EIRP | Similar to US |
| Asia (CN470) | 470–510 MHz | 19 dBm | Requires SX1268 hardware |
| Asia/EU 433 | 433.05–434.79 MHz | Varies by country | Requires SX1268 hardware |

EU 868 MHz sub-bands typically impose duty cycle limits of 1% or 10%. Continuous voice transmission in an EU 1%-duty-cycle sub-band is a regulatory violation. Check your local regulations before operating.

---

## The Latency Budget — An Honest Accounting

| Stage | Time | Notes |
|---|---|---|
| Codec2 frame capture | 20 ms | One frame = 160 samples at 8 kHz |
| Buffer accumulation | 80 ms | 4 more frames to fill one packet |
| Radio TX preparation | 1–2 ms | Header prepend, RadioLib overhead |
| Radio air time | ~22 ms | 52 bytes at 19.2 kbps |
| Propagation delay | ~0 ms | Speed of light; negligible at terrestrial range |
| RX interrupt + readData | 2–5 ms | RadioLib RX processing |
| Codec2 decode | 2–5 ms | Per frame, running on Core 1 |
| Speaker buffer drain | 0–20 ms | Varies with buffer fill state |
| **Total (approximate)** | **125–255 ms** | |

150 ms is the number to internalize. It feels like talking to someone on a transatlantic call — which, in terms of signal processing, is exactly what is happening here, compressed into a neighborhood or a field. Human conversation tolerates delays up to about 250 ms before it starts feeling genuinely unnatural. LoraWalk lives comfortably in that range. It is usable. It is honest. It is the physics of the situation.

---

## Link Budget and Practical Range

```
TX Power:         22 dBm
TX Antenna Gain:  +2 dBi  (typical quarter-wave whip)
Free Space Loss:  -93 dB  (1 km at 915 MHz, Friis formula)
RX Sensitivity:   -108 dBm (FSK @ 19.2 kbps)
RX Antenna Gain:  +2 dBi

Link Margin at 1 km = 22 + 2 - 93 - (-108) + 2 = 41 dB
```

41 dB of margin at 1 km is substantial. In practice:

| Environment | Realistic Range |
|---|---|
| Line of sight, open terrain | 2–5 km |
| Suburban, some obstructions | 500 m – 1.5 km |
| Dense urban, no LOS | 200–500 m |
| Hilltop to hilltop | Considerably farther |

Each doubling of distance costs approximately 6 dB of link margin. Objects in the path cost additional dB depending on composition. A single concrete wall typically costs 10–20 dB. The human body holding the radio costs 3–5 dB. Keep the antenna clear of your hand where possible.
