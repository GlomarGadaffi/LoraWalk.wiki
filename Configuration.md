# Configuration

LoraWalk is configured through `#define` constants at the top of the main source file. There is no runtime configuration menu, no EEPROM settings, no OTA parameter update. You change a constant, recompile, and reflash. This is appropriate for a device where configuration mistakes can cause regulatory violations or hardware damage.

---

## Radio Configuration

```cpp
#define FSK_FREQ        914.6   // MHz — carrier frequency
#define FSK_BITRATE     19.2    // kbps — symbol rate
#define FSK_FREQ_DEV    10.0    // kHz — frequency deviation
#define FSK_RX_BW       39.0   // kHz — receiver filter bandwidth
#define FSK_PWR         22      // dBm — transmit power
#define FSK_PREAMBLE    16      // bits — preamble length
```

| Constant | Valid Range | Effect |
|---|---|---|
| `FSK_FREQ` | Depends on jurisdiction | Carrier frequency. Must match on both units exactly. |
| `FSK_BITRATE` | 0.6 – 300 kbps (SX1262 spec) | Higher = faster packets, shorter range, less sensitivity |
| `FSK_FREQ_DEV` | 0.6 – 200 kHz | Frequency deviation. See Carson's Rule below. |
| `FSK_RX_BW` | 4.8 – 467 kHz (discrete steps) | Receiver filter. Must exceed 2 × (dev + freq error). |
| `FSK_PWR` | -3 – 22 dBm | Transmit power. 22 dBm is the SX1262 maximum. |
| `FSK_PREAMBLE` | 8 – 65535 bits | Longer improves detection reliability, adds latency. |

**Carson's Rule for occupied FSK bandwidth:**
```
BW ≈ 2 × (FSK_FREQ_DEV + FSK_BITRATE / 2)
   = 2 × (10.0 + 9.6)
   = 39.2 kHz
```

This is why `FSK_RX_BW` is set to 39.0 kHz. It matches the occupied bandwidth with minimal margin. Tighter bandwidth cuts noise but increases sensitivity to frequency drift; wider bandwidth is more tolerant but noisier. Adjust `FSK_FREQ_DEV` and `FSK_RX_BW` together when changing `FSK_BITRATE`.

---

## Audio Configuration

```cpp
#define IIS_SAMPLE_RATE 8000    // Hz — audio sample rate (do not change)
#define IIS_DATA_BIT    16      // bits per sample (do not change)
#define AUDIO_GAIN      5       // integer multiplier for speaker output
```

| Constant | Valid Range | Effect |
|---|---|---|
| `IIS_SAMPLE_RATE` | Fixed at 8000 | Codec2 requires 8 kHz. Changing this breaks the codec. |
| `IIS_DATA_BIT` | Fixed at 16 | I2S word length. Changing this breaks audio I/O. |
| `AUDIO_GAIN` | 1 – ~32 | Speaker amplification multiplier. Values above 8 risk clipping. |

`AUDIO_GAIN` uses saturating `int32_t` arithmetic to prevent silent wrap-around distortion. The calculation is `(int32_t)sample * AUDIO_GAIN`, clamped to the int16_t range before output. Values of 3–5 are a good starting point; adjust based on your speaker and enclosure volume.

---

## Packet Configuration

```cpp
#define PACKET_HEADER_SIZE  12  // bytes — "MAC:" + 8-byte EFuse MAC
#define PACKET_PAYLOAD_SIZE 40  // bytes — 5 Codec2 frames × 8 bytes/frame
#define DEBOUNCE_MS         200 // milliseconds — PTT button debounce window
```

| Constant | Valid Range | Effect |
|---|---|---|
| `PACKET_HEADER_SIZE` | Fixed at 12 | Header format is defined by the protocol. Do not change. |
| `PACKET_PAYLOAD_SIZE` | Must be a multiple of 8 | Controls frames per packet and buffer latency. |
| `DEBOUNCE_MS` | 50 – 500 ms | Lower = more responsive PTT. Higher = more reliable click filtering. |

**Payload sizing formula:**
```
Frames per packet  = PACKET_PAYLOAD_SIZE / 8       (default: 40/8 = 5)
Audio per packet   = Frames × 20 ms                (default: 100 ms)
Air time per pkt   = (PACKET_HEADER_SIZE + PACKET_PAYLOAD_SIZE) × 8 / (FSK_BITRATE × 1000)
                   = 52 × 8 / 19200 ≈ 21.7 ms
```

---

## Configuration Trade-Off Table

| Scenario | Bitrate | Payload | Air Time | Audio/Packet | Latency (approx.) |
|---|---|---|---|---|---|
| Default (recommended) | 19.2 kbps | 40 bytes | 22 ms | 100 ms | ~142 ms |
| Lower latency | 38.4 kbps | 24 bytes | 8 ms | 60 ms | ~98 ms |
| Extended range | 9.6 kbps | 40 bytes | 42 ms | 100 ms | ~162 ms |
| Maximum range | 4.8 kbps | 40 bytes | 82 ms | 100 ms | ~202 ms |

Lower bitrate increases sensitivity and range but requires proportionally adjusted `FSK_FREQ_DEV` and `FSK_RX_BW`. Higher bitrate reduces latency but shrinks the link budget.

---

## Sync Word, CRC, and Whitening

```cpp
uint8_t syncWord[] = {0x2D, 0xD4};
radio.setSyncWord(syncWord, 2);
radio.setCRC(2);            // 2-byte CCITT-16 CRC
radio.setWhitening(true);   // Spectrum flattening
```

The sync word `0x2D 0xD4` is the conventional LoRa FSK sync pattern. If operating in a shared environment with other FSK devices using the same pattern, change this to a unique value — both ends must match. CRC rejection happens in hardware; corrupted packets never reach the ring buffer. Whitening scrambles the bitstream to prevent long runs of identical bits that would create spectral spurs.

---

## Buffer Sizes

```cpp
static RingBuffer<uint8_t, 256> Radio_Tx_Ring;    // ~6 packets of encoded audio
static RingBuffer<uint8_t, 200> Radio_Rx_Ring;    // ~5 packets, ~500 ms ceiling
static RingBuffer<int16_t, 3200> Speaker_Ring;    // ~200 ms of stereo decoded audio
```

These are template parameters — compile-time constants. Increase `Radio_Rx_Ring` if you experience audio dropouts at longer range (packets arriving in bursts). Increase `Speaker_Ring` if audio stutters during decode. Both consume heap RAM; the ESP32-S3 has 512 KB SRAM, so headroom is generous but finite.
