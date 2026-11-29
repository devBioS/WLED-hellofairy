# Hello Fairy 2-wire on ESP32-WROOM-32

This WLED fork provides a native RGB output for the 400-pixel Action Hello Fairy curtain. It uses WLED 16.0.1 (`29b389df`), Arduino-ESP32 2.0.18, and ESP-IDF 4.4.8. The target is a classic ESP32-WROOM-32 with 4 MB of flash. A fresh WLED configuration uses GPIO18, RGB, and 400 pixels. Existing settings stored in flash take precedence.

## Build and flash

Download the firmware from the [GitHub release](https://github.com/devBioS/WLED-hellofairy/releases/tag/hellofairy-v16.0.1-1).

- **First USB flash**. Use `firmware.factory.bin` at address `0x0`.
- **Manual WLED OTA update**. Use `firmware.bin` on a classic ESP32 with compatible partitions.
- **Verify the downloads**. Run `sha256sum -c SHA256SUMS` with both images in the same directory.

Disconnect the curtain before flashing. Replace the serial port with the one used by your ESP32. Back up your settings and presets before switching firmware.

```sh
esptool.py --chip esp32 --port /dev/ttyUSB0 write_flash 0x0 firmware.factory.bin
```

To build from source, run the following commands from the WLED repository root.

```sh
npm ci
npm run build
pio run -e esp32dev_hellofairy
pio run -e esp32dev_hellofairy -t factory
```

Both binaries are written to `.pio/build/esp32dev_hellofairy/`. The factory target reads the flash settings from PlatformIO and merges the bootloader at `0x1000`, partition table at `0x8000`, OTA initialization image (`boot_app0.bin`) at `0xe000`, and application at `0x10000`. You can also flash these components with `pio run -e esp32dev_hellofairy -t upload --upload-port /dev/ttyUSB0`.

## Wire the KR-026-R1 controller

1. Disconnect power from the original controller and the ESP32. Desolder the SMD resistor marked `511` to disconnect the original controller's gate drive. Identify which of the two resistor pads leads to the Q1 gate before soldering.
2. Solder a separate **510 Ω series resistor** between **GPIO18** and the **Q1 gate-side pad** left by the removed resistor. This direct 3.3 V connection was tested successfully on a KR-026-R1.
3. Connect ESP32 ground to controller ground. If you desolder the IR receiver, the pads labeled **VCC** and **GND** provide access to the board's **5 V** and ground. Verify the voltage at VCC before using it. To power a development board from this supply, use its designated 5 V input and check that the supply can handle the board's load. For separate USB power, connect the grounds and leave the controller's VCC disconnected from the ESP32.
4. Leave the curtain connected to the original controller at **L+** and **L1−**, with **L2−** unused. The controller's original 12 V supply remains connected to its power input.

```text
ESP32 GPIO18 ── 510 Ω ── Q1 gate-side pad of the removed 511 resistor
ESP32 GND    ─────────── controller GND
```

The firmware outputs the gate signal directly. A HIGH gate corresponds to a LOW drain at L1−. The driver sets the output LOW before starting RMT and after stopping it. The first transmitted cycle contains black RGB data. Check the gate's idle state during reset on your board.

## Configure WLED

- Under **LED Preferences**, select **Hello Fairy 2-wire** (type 36), **RGB**, start index 0, and GPIO18 or another available output-capable pin. The bus accepts exactly 400 pixels with no skipped LEDs.
- Under **2D Configuration**, create one 20 × 20 panel. Set the first pixel to **Top / Right**, orientation to **Vertical**, offsets to 0/0, and leave **Serpentine** and the bus's **Reversed** option off. This gives the front-facing mapping `index = (19 - x) * 20 + y`. No additional LED map is needed for this layout.
- Under **Sync Interfaces → Network DMX input**, select **Art-Net**, **Multi RGB**, DMX start address 1, and real-time LED offset 0. Match the sender's start universe and reboot WLED after changing the port or universe. For a test in physical pixel order, turn off **Use main segment only** and **Respect LED Maps**.

| Universe relative to start | Pixel indices | DMX channels |
| --- | --- | --- |
| 0 | 0–169 | 510 |
| 1 | 170–339 | 510 |
| 2 | 340–399 | 180 |

The following `cfg.json` excerpt shows the relevant fields. Merge them into your existing settings and adjust the start universe as needed.

```json
{
  "hw": {
    "led": {
      "total": 400,
      "ins": [{"type": 36, "pin": [18], "start": 0, "len": 400, "order": 1,
               "rev": false, "skip": 0, "ref": true, "drv": 0, "ledma": 0, "maxpwr": 0}],
      "matrix": {"mpc": 1, "panels": [
        {"b": false, "r": true, "v": true, "s": false, "x": 0, "y": 0, "w": 20, "h": 20}
      ]}
    }
  },
  "if": {
    "live": {"en": true, "port": 6454, "mc": false, "mso": false, "rlm": false,
             "dmx": {"uni": 1, "addr": 1, "mode": 4}}
  }
}
```

WLED processes effects, segments, and real-time inputs through its normal output pipeline. Art-Net, sACN, and DDP all use this same pipeline.

## Signal and memory

The V13 reference begins its standard mode with an uninterrupted captured cycle. The reference project leaves the pixels' cold-start requirements unresolved. The driver repeats the measured V13 cycle with the `00 01` prefix, 400 RGB pixels, another marker and prefix, a repeat block of the first 259 pixels, and the measured guard intervals. It sends RGB bytes MSB first. Unchanged bits keep their captured pulse widths. Changed bits use V13's replacement pulse pairs of 35/28 or 59/66 samples at 12 MHz. Conversion to RMT ticks carries rounding across refills and cycle boundaries.

The legacy RMT driver uses channel 4 with four 64-symbol blocks at 40 MHz (APB/2). The translator feeds up to 128 symbols per refill interrupt within one continuous transaction. The shortest expected sequences give roughly 0.66 ms per half-buffer. The interrupt handler runs from IRAM, with captures and frame slots in internal RAM. NeoPixelBus can still use RMT channels 0–3 and WLED's other supported digital interfaces.

Three change bitmaps hold the active, pending, and in-progress frames. The translator switches frames only at the start of a complete cycle. It can skip intermediate frames when input arrives faster than the output cycle. The bus state, packed capture, and translator scratch space use about 24 KiB of internal RAM in addition to WLED's regular pixel buffers. Brightness is applied before quantization to the tested range of 0–31 per RGB channel. WLED's model-based current estimation is disabled for this bus. The original power supply and output stage must be suitable for the curtain.

## Hardware test procedure

1. With the gate disconnected, measure GPIO18 against GND. Check reset, startup, and bus changes. Expect a signal near 3.3 V when the pin is HIGH.
2. After wiring the resistor, measure the gate and the L1− drain. The frame begins with an approximately 39 µs HIGH marker at the gate and a LOW marker at L1−. A data bit consists of LOW followed by HIGH at the gate. Nominal durations are 2.92 µs LOW and 2.33 µs HIGH for 0, or 4.92 µs LOW and 5.50 µs HIGH for 1. Captured widths vary slightly.
3. Record several complete cycles at 24 MS/s or higher. Decode the `00 01` prefix and the 400- and 259-pixel blocks. Verify that the repeat block matches the first 259 pixels and that transmission continues for static colors and a black image. Watch for duplicated or missing pulses under Wi-Fi load, including while opening the web UI or saving presets.
4. Test individual colors, brightness levels, and the four corners of the matrix. With Art-Net enabled, run `python3 tools/hellofairy/artnet_test_pattern.py <IP> --universe 1`. In physical order, expect 170 red, 170 green, and 60 blue pixels. Check the transitions between indices 169/170 and 339/340.

## Host encoder comparison

Check out the V13 reference beside the WLED fork under `../references/HelloFairy` and run the comparison from the WLED repository root. Use revision `bbe1720ed2b46b9dbe7aae7b5a3e521a809993f4`. [Hello Fairy reference project](https://github.com/hahavideoproductions-dev/Action-Hellofairy-two-wire-led-curtain)

```sh
c++ -std=c++17 -O2 -Wall -Wextra -Werror \
  -I wled00 -I ../references/HelloFairy/firmware/esp32/led_gordijn_signal_lab_v13 \
  tools/hellofairy/protocol_test.cpp -o /tmp/hellofairy-protocol-test
/tmp/hellofairy-protocol-test
```

The test compares all 31,702 captured runs. Black, V13 modes 4–9, and random patterns cover 77 cycles and 2,441,054 pulse durations and RMT tick counts. The test also checks all 65,536 channel value and brightness combinations. The reference code's [MIT license](../wled00/src/hellofairy/LICENSE) accompanies the port.

## Verification

- The unmodified `esp32dev` reference build succeeded. PlatformIO reported 81,512 of 327,680 bytes of static RAM and 1,298,161 of 1,572,864 bytes of application flash.
- The Hello Fairy build, factory target, and standard build with the integration succeeded. The Hello Fairy build used 1,319,625 of 1,572,864 bytes of flash (83.9%) and 81,544 of 327,680 bytes of static RAM (24.9%). The linker output confirmed that the RMT callback and refill path are in IRAM.
- The host encoder comparison passed. A separate host test exercised WLED's `handleDMXData()` with a test double for pixel output and verified that all three Art-Net channel ranges reached the encoder.
- A Chromium test with simulated WLED responses verified type selection, fixed pixel count, color order, GPIO changes, and form validation. The web UI build passed. The upstream web test suite includes time-dependent checks for generated headers.
- Direct GPIO18 drive through 510 Ω worked on the tested KR-026-R1. Oscilloscope tests of reset behavior, polarity, and continuity under Wi-Fi load are still pending.
