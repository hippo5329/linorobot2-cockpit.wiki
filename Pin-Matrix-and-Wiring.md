# Pin Matrix & Wiring

The **Pin Matrix** tab (workflow step 4) is where you assign GPIOs for motors, encoders, the
I2C bus, the battery divider and sonar — and where the cockpit checks the pinout against what
the chip can actually do.

## Per-MCU validation

Every pin you assign is checked against a per-MCU catalogue (`scripts/pin_catalog.py`) that
knows, for RP2040, RP2350, ESP32 and ESP32-S3:

- which pins are **input-only** (an output assigned there is an error),
- which are **strapping** pins (a driver holding one at boot can change the boot mode — a
  warning),
- which pins are **ADC** inputs (the battery divider must land on one),
- which pairs a hardware **I2C** block accepts.

Findings appear right under the matrix, so an impossible pinout says so before you wire it —
`GPIO 23/24 don't exist on a Pico 2`, `GPIO 2 is a strapping pin`, `not an ADC input on this
MCU`.

## The wiring chart

Press **🔌 Wiring Table** in the Pin Matrix header for the sheet you actually want at the
bench: **function → GPIO** (where each wire goes) and **GPIO → function** (what's already on
each pin). Copy it as Markdown or download it.

![The wiring chart in the Pin Matrix](images/pin_matrix_wiring_table.jpg)

- A **shared pin** — for example one bridge-enable GPIO driving four motors in the two-PWM
  scheme — is shown as a single ⚠ row, not four collisions.
- The **battery divider** ratio, the **DAC sweep** pin (ESP32 calibration only), sonar's 5 V
  echo-divider note and the like are annotated.
- Motor **inversion** is noted on the direction pins, not the PWM.
- The pin-catalogue findings are printed on the same sheet, so an impossible pinout is visible
  where the chart is read.

> [!TIP]
> The chart is generated from the **saved** config. Press **Save robot settings** after
> editing pins, then open it. The cockpit also writes `<robot>_wiring.md` next to the generated
> URDF at every bringup, so the sheet exists as a file without the browser.

## Motor driver schemes

On the **Drive & Motors** tab, the motor-driver type sets how many pins each motor needs:

| Driver | Pins per motor | Notes |
|---|---|---|
| **GENERIC_2_IN** (L298N, TB6612 with STBY, VNH5019) | 3 — PWM enable + IN A + IN B | Recommended for beginners |
| **BTS7960 / DRV8833** | 2 — dual PWM (RPWM + LPWM), no enable pin | |

## Wheel-order convention

Motors number 1 = front-left, 2 = front-right, 3 = rear-left, 4 = rear-right; the right side is
inverted. The wiring chart and the config comments carry this so you don't have to remember it.

---

Next: wire and calibrate the ESP32 battery ADC — [[ADC Calibration (ESP32)|ADC-Calibration-ESP32]].
