# ADC Calibration (ESP32)

> **The ESP32's ADC is not linear. Calibrating it turns a battery reading that can be off by a
> few hundred millivolts into a trustworthy voltage — and makes features that depend on it, like
> tracking the speed ceiling against the live pack voltage (`rpm_track_voltage`, off by
> default), worth enabling.**

This is an **ESP32-only** feature (the ESP32-S2 also qualifies, though no cockpit board uses
it). The RP2040 / RP2350 (Pico, Pico 2, XRP) and the ESP32-S3 have no on-chip DAC to drive the
calibration sweep, so the cockpit hides the calibration panel on those boards and shows a note
in its place.

> **On a board with no DAC, selecting it is nearly silent.** `adc_calibrate` is compiled
> into the image only where there is a hardware DAC — the classic ESP32 and the ESP32-S2.
> On an RP2040, RP2350, ESP32-S3, C3, C6 or H2 the tool has no `adc` command, so the board
> falls back to the robot firmware and says so once, at boot:
>
> ```
> [app] 'adc_calibrate' needs a hardware DAC, which this MCU does not have - the tools run on a real robot only. Starting the robot firmware instead.
> ```
>
> Nobody is watching the serial port during a 4 KB env write, so what you see is a
> successful write and a board running `base`. The cockpit hides the panel and
> `flash_mcu.py` warns before writing. Either way, **the boot banner's `app=` is the only
> proof a switch took** — a successful write is not.

> **On a board with a simulated battery it is refused.** `adc_calibrate` measures the real
> battery-sense pin, so a config with `use_sim_battery: true` has nothing for it to calibrate:
> `flash_mcu.py` stops with `[TOOL REFUSED]` before writing anything, and a board whose env
> selects it anyway boots `base` and says why on serial. Describe the real battery divider in
> the config first; a real robot's config simulates nothing — see
> [[from the bare board to a real robot|Simulation-Mode-and-the-Bare-Module#from-the-bare-board-to-a-real-robot]].

## What it does

`adc_calibrate` is one of the applications in the [swiss-army firmware
image](The-Env-Partition-and-Prebuilt-Images) — no separate flash. Selected via the `app` env
key, it:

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

## Wiring for the calibration run

Jumper the **DAC pin to the ADC (battery-sense) pin** while calibrating, so the chip measures
its own known output. The Pin Matrix's wiring chart annotates the DAC sweep pin. Remove the
jumper afterwards and reconnect the battery divider.

## Running it

On the **Hardware Tests** tab (tab 6), pick `adc_calibrate` and flash it, or press **Run
Hardware Calibration** in the ESP32 ADC Calibration Studio card. The cockpit
writes `app=adc_calibrate` to the env, the board reboots into the tool, sweeps, saves the LUT,
and streams the `[ADC_JSON]` curve — which the cockpit draws as a chart (raw counts vs measured
millivolts, with R², max deviation and the pins), the same visualisation the upstream config
engine shows. When it finishes, switch back to the base app (another env write).

A real run on an ESP32 (DAC 25 → ADC 33) produced a curve with a mid-scale step, a max
deviation of ~325 counts (~262 mV) and R² ≈ 0.997 — i.e. a battery reading that would have been
a quarter-volt off, corrected.

> [!NOTE]
> The LUT lives in its own `adclut` flash partition, contiguous with the env at the top of
> flash, so reflashing the application never disturbs it — the same design as the env.

---

Next: [[Multi-Robot Namespacing|Multi-Robot-Namespacing]] · [[Troubleshooting|Troubleshooting]].
