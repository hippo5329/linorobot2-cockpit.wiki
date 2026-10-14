# Pin Matrix & Wiring

The **Pin Matrix** tab (tab 5 of the web UI) is where you assign GPIOs for motors, encoders, the
I2C bus, the battery divider and sonar — and where the cockpit checks the pinout against what
the chip can actually do.

> **Quick Jump:** [Per-MCU Validation](#per-mcu-validation) · [Wiring Table View](#the-wiring-chart) · [Motor Driver Schemes](#motor-driver-schemes) · [Wheel-Order Convention](#wheel-order-convention) · [Reference Designs](Reference-Designs)


## One optional part worth fitting

It is not required — the cockpit runs without it — and it removes an error that nothing in
the system prints.

### A magnetometer

**Recommended on any robot that maps:** without one the heading drifts, and the drift reaches you
as a map view whose live scan sits at an angle to the walls. Which parts, and why a 9-axis IMU
such as the ICM-20948: [[Supported sensors|Sensors-and-Maps#supported-sensors]]; calibrate it with
[[Heading & Magnetometer Calibration|Heading-and-Magnetometer-Calibration]].


## Power and the encoder pins

The Pin Matrix checks which pins you use, not what you feed them. Three wiring rules it cannot
see: motor power comes straight from the pack, never from a regulator; encoders run on 3.3 V,
because the Pico and the ESP32 are not 5 V tolerant (the Pico 2 only partly); and that 3.3 V comes
from an LDO of the encoders' own, not the board's 3.3 V pin, because the encoder cables carry the
motors' noise. Details:
[[Power the motors and encoders|Building-a-Real-Robot#power-the-motors-and-encoders]].

## Per-MCU validation

Every pin you assign is checked against a per-MCU catalogue (`scripts/pin_catalog.py`) that
knows, for RP2040, RP2350, RP2350B (the SparkFun XRP Controller), ESP32 and ESP32-S3 (the UNO Q's
STM32 has none: its pins are reported `no pin catalogue for mcu 'unoq'; pins unchecked`):

- which pins are **input-only** (an output assigned there is an error),
- which are **strapping** pins (a driver holding one at boot can change the boot mode — a
  warning),
- which pins are **ADC** inputs (the battery divider must land on one),
- which pairs a hardware **I2C** block accepts.

Findings appear right under the matrix, so an impossible pinout says so before you wire it —
`GPIO 23 does not exist on the RP2350 (Pico 2)`, `GPIO 2 is a strapping pin`, `GPIO 5 is not an
ADC input on the ESP32 (WROOM)`.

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
> The chart is generated from the **saved** config, which your edits update as you make them;
> open it once the header's indicator shows *✓ Saved*. The cockpit also writes `<robot>_wiring.md` next to the generated
> URDF at every bringup, so the sheet exists as a file without the browser.

## Motor driver schemes

On the **Drive & Motors** tab (tab 3), the motor-driver type (`driver_type` in the config) sets
how many pins each motor needs — and on a microcontroller, pins are the budget that runs out first.

| `driver_type` | Parts | Pins per motor | How it steers |
|---|---|---|---|
| `AT8236`, `BTS7960`, `DRV8411A`, `BDC30P`, `TB67H450`, `RZ7889`, `AT8833`, `DRV8833`, `MX1508` — **recommended** | AT8236 (Yahboom YB-EET01), BTS7960, DRV8833 (Pimoroni Motor 2040), DRV8411A (SparkFun XRP), Maker's Pet BDC-30P, TB67H450 (NULLLAB Maker-ESP32), RZ7889 (Maker-ESP32 PRO), AT8833 (ESP32-UNO), MX1508 (Cytron Maker Pi RP2040), a TB6612 with PWMA/PWMB held high (Waveshare General Driver, Wheeltec D24A on the Arduino UNO Q) | **2** | IN A and IN B carry the **complementary PWM**: one side drives, the other rests, and swapping them reverses the motor. Every name in this row selects the same firmware scheme |
| `GENERIC_2_IN` | L298N, TB6612 with STBY, VNH5019 | **3** | IN A and IN B are plain direction lines and a third pin carries the PWM |
| `GENERIC_1_IN` | Cytron MD10C / MD30C | 2 | one direction line and one PWM |
| `ESC` | brushless controllers | 1 | a servo-style pulse |

**Prefer the two-PWM scheme: two pins per motor instead of three.** On a 4-wheel robot that is
**8 GPIOs instead of 12**, and the four you save are usually the four you need for the I2C bus,
the LiDAR UART or the sonar pair. On a Pico or an ESP32 DevKit that difference decides whether
a mecanum build fits at all.

### AT8236 vs TB6612 vs L298N

The chip decides the losses; the wiring decides the scheme. A TB6612 runs either way.

| | AT8236 (recommended) | TB6612FNG | L298N (obsolete) |
|---|---|---|---|
| **H-bridge** | low-R<sub>DS(on)</sub> MOSFET | dual DMOS | bipolar transistors |
| **Loss** | ~0.28 Ω total | ~0.50 Ω total | 1.5–2.0 V drop |
| **Heat** | runs cool at 2 A without a heatsink | warm under load | needs a large heatsink |
| **Protection** | cycle-by-cycle current limit, thermal shutdown | thermal shutdown | none: a stalled wheel burns it |
| **Scheme** | two-PWM (`IN1`/`IN2`) | `GENERIC_2_IN` (`PWMA` + `AIN1` + `AIN2`, `STBY` high), or two-PWM with `PWMA`/`PWMB` held high as the enable | `GENERIC_2_IN` (`ENA` + `IN1` + `IN2`) |
| **GPIOs, 4 motors** | 8 (+1 shared enable, if wired) | 12, or 8 (+1) two-PWM | 12 |
| **Used by** | Yahboom YB-EET01, Pico 2 Mecanum | Waveshare General Driver Board, Wheeltec D24A on the Arduino UNO Q (both two-PWM) | legacy hobby kits |

> [!NOTE]
> In the two-PWM scheme the config's **`pwm` pin is not a PWM pin**. If you give one, the
> firmware treats it as the driver's **enable** — a BTS7960 module's R_EN/L_EN, the
> Waveshare TB6612's PWMA/PWMB, or an AT8236 enable pin — and simply holds it HIGH for as long
> as the motor exists. Because it is one level rather than a signal, **several motors may share
> one enable GPIO** (e.g. GP22 on the Pico 2 Mecanum), and the pin checker allows that
> deliberately: a shared enable is one ⚠ row on the wiring chart, not four collisions. Leave it
> at `-1` on a board whose enable is already tied high in hardware (such as the Yahboom YB-EET01).

Whichever you pick, it is an env key (`motor_driver`), so changing driver is a 4 KB write and a
re-wire — not a rebuild.

## Wheel-order convention

Motors number 1 = front-left, 2 = front-right, 3 = rear-left, 4 = rear-right; a 2WD base uses 1 and 2.
A positive command means **forward on every wheel**, and the firmware inverts nothing by itself: a motor
spins the other way only when its own `invert` flag says so (most reference configs ship them `false`; a few, such as the XRP's, set one where the board needs it).
Right-side motors are mounted mirrored, so they often need `invert: true` or swapped leads; check every
wheel with the tool's `motor` and `motors`, as in [[Building a Real Robot|Building-a-Real-Robot]]. The wiring chart and the
config comments carry the numbering so you don't have to remember it.

## Reference boards

Pin tables for the shipped boards, such as the [Yahboom ESP32-S3 (YB-EET01 V2.0)](Reference-Design-Yahboom-YB-EET01), are on [[Reference Designs|Reference-Designs]]. Select one in the header's Robot selector and this matrix shows its pins.

---

Next: wire and calibrate the ESP32 battery ADC — [[ADC Calibration (ESP32)|ADC-Calibration-ESP32]].
