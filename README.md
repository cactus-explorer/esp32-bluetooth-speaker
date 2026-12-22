# ESP32 Bluetooth Speaker

An old radio turned into a Bluetooth speaker. I took the radio apart and reused its shell and original speaker, with an ESP32 and an I2S amplifier inside. The firmware is written in C with ESP-IDF.

## Hardware
- NodeMCU-32S (ESP32)
- MAX98357A I2S DAC and Class D amplifier breakout
- Original speaker and shell from the radio

| ESP32 | MAX98357A | Purpose |
|---|---|---|
| GPIO 26 | BCLK | Bit clock |
| GPIO 25 | LRC | Left/right word select |
| GPIO 33 | DIN | Audio data |
| 5V | VIN | Power |
| GND | GND | Common ground |

The speaker connects to the amplifier's + and - outputs. Neither one should be connected to ground.

## How it works
1. The ESP32 appears as `ESP32_Speaker` and accepts an A2DP connection.
2. The Bluetooth stack decodes the audio to 16-bit stereo PCM and passes it to a callback.
3. The callback applies 2x gain in Q8 fixed point and clamps each sample to the 16-bit range so loud audio clips instead of wrapping around.
4. The samples go out over I2S at 44.1 kHz.

## Build and flash
Requires [PlatformIO](https://platformio.org/).

```bash
pio run -t upload
pio device monitor
```

Then pair your phone with `ESP32_Speaker` and play something.

## Known limitations
- Output is mono, since there is one amplifier and one speaker.
- The sample rate is fixed at 44.1 kHz.
- I2S writes block inside the Bluetooth callback. A ring buffer and a separate FreeRTOS task would fix this.