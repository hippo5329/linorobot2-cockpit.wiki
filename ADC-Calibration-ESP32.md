# ADC Calibration (ESP32)

> **The ESP32's ADC is not linear. Calibrating it turns a battery reading that can be off by a
> few hundred millivolts into a trustworthy voltage — and makes features that depend on it, like
> tracking the speed ceiling against the live pack voltage
> (`base_controller.rpm_track_voltage`, off by default), worth enabling.**

This is an **ESP32-only** feature (the ESP32-S2 also qualifies, though no cockpit board uses
it). The RP2040 / RP2350 (Pico, Pico 2, XRP), the UNO Q's STM32 and the ESP32-S3 have no DAC the
firmware can drive for the calibration sweep, so the cockpit hides the calibration panel on those
boards and shows a note in its place.

> **On a board with no DAC there is no `adc`.** The command is compiled into the image only
> where there is a hardware DAC — the classic ESP32 and the ESP32-S2. On an RP2040, RP2350,
> STM32, ESP32-S3, C3, C6 or H2, typing it in the tool gets
> `[tool] unknown command 'adc' -- 'help' lists them`. An env that names the old
> `app=adc_calibrate` (scripts write it, see below) boots the robot firmware instead and says
> so once, at boot:
>
> ```
> [app] 'adc_calibrate' needs a hardware DAC, which this MCU does not have - the tools run on a real robot only. Starting the robot firmware instead.
> ```

> **On a board with a simulated battery it is refused.** `adc` measures the real battery-sense
> pin, so a config with `use_sim_battery: true` has nothing for it to calibrate. The tool says so
> and drives nothing:
>
> ```
> [tool] 'adc' tests the battery, and this robot's config simulates them -- the tool runs on real parts only. Turn the simulation off on the Sensors tab and press Flash MCU.
> ```
>
> Describe the real battery divider in the config first; a real robot's config simulates
> nothing — see
> [[from the bare board to a real robot|Simulation-Mode-and-the-Bare-Module#from-the-bare-board-to-a-real-robot]].

> **It never drives a motor pin.** The sweep drives the DAC pin (`pins.dac`, 25 unless set) and
> reads the battery pin; if a motor driver uses either, `adc` stops before anything moves:
>
> ```
> [tool] 'adc' would drive the DAC pin, which a motor driver uses -- set dac_pin / battery_pin in the env to free pins
> ```
>
> The classic ESP32's only DAC pins are GPIO 25 and 26. The Waveshare General Driver uses both as
> motor PWMs, so `adc` cannot run on that board.

## What it does

`adc` is one of the [tool](Building-a-Real-Robot#the-tool-test-sensors-and-motors)'s commands, in
the same [firmware image](The-Env-Partition-and-Prebuilt-Images) as the robot firmware — no
separate flash and no env write. It:

1. sweeps the ESP32's **DAC** output pin across its range,
2. reads each level back on the **ADC** pin,
3. fits a lookup table (LUT) mapping raw ADC counts to true millivolts,
4. writes the LUT to its own flash partition (`adclut`), next to the env,
5. prints the measured curve as one `[ADC_JSON]` line.

From then on the battery path linearises every reading through the LUT. The boot banner says so:

```
[adclut] ADC linearisation table loaded
[battery] ADC linearisation table found — using the measured curve for this chip
```

For scripts, an env with `app=adc_calibrate` boots the tool running `adc`, and every power-on
runs it again until the env says `app=base` (see
[[Leaving it|Building-a-Real-Robot#leaving-it]]).

## Wiring for the calibration run

Jumper the **DAC pin to the ADC (battery-sense) pin** while calibrating, so the chip measures
its own known output. The Pin Matrix's wiring chart annotates the DAC sweep pin. Remove the
jumper afterwards and reconnect the battery divider.

## Running it

On the **Hardware Tests** tab (tab 6), enter the tool and press **ADC sweep**, or press **Run
Hardware Calibration** in the ESP32 ADC Calibration Studio card. The tool runs `adc`: it
sweeps, saves the LUT, and streams the `[ADC_JSON]` curve — which the cockpit draws as a chart (raw counts vs measured
millivolts, with R², max deviation and the pins), the same visualisation the upstream config
engine shows. When it finishes, **Back to robot** (or `base` at the prompt) restarts into
the robot firmware.

A real run on an ESP32 (DAC 25 → ADC 33) produced a curve with a mid-scale step, a max
deviation of ~325 counts (~262 mV) and R² ≈ 0.997 — i.e. a battery reading that would have been
a quarter-volt off, corrected.

> [!NOTE]
> The LUT lives in its own `adclut` flash partition, contiguous with the env at the top of
> flash, so reflashing the application never disturbs it — the same design as the env.

---

Next: [[The Env Partition & Prebuilt Firmware|The-Env-Partition-and-Prebuilt-Images]] · [[Troubleshooting|Troubleshooting]].
