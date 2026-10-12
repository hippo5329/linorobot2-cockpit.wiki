# Building a Real Robot

A step-by-step guide for a first real robot, from an empty bench to SLAM and Nav2. It follows the
order of the [linorobot2_hardware wiki](https://github.com/hippo5329/linorobot2_hardware/wiki)
workflow: test the board before wiring, add one subsystem at a time, test each with its
diagnostic tool, then assemble and drive. The difference is how each step is done: nothing is
compiled. Every board runs a prebuilt firmware image, and your robot's wiring and
settings travel in a 4 KB [env block](The-Env-Partition-and-Prebuilt-Images) that the cockpit
writes from your config.

> **In This Guide:** [0 Parts](#step-0-what-you-need) · [1 Simulation first](#step-1-install-and-run-in-simulation-mode) · [2 Board alone](#step-2-connect-the-board-alone-and-check-micro-ros) · [3 Config](#step-3-create-your-robots-config) · [4 IMU](#step-4-i2c-sensors-imu-and-magnetometer) · [5 Motors](#step-5-motors-and-encoders) · [6 Battery](#step-6-battery-sense) · [7 Chassis](#step-7-assemble-the-chassis-and-measure-it) · [8 LiDAR](#step-8-mount-the-lidar) · [9 First drive](#step-9-first-bringup-and-teleop) · [10 Magnetometer](#step-10-calibrate-the-magnetometer) · [11 SLAM & Nav2](#step-11-slam-and-nav2-on-the-real-robot) · [12 Stuck?](#step-12-when-you-are-stuck)

```mermaid
flowchart LR
    S["Simulation<br/>(bare board)"] --> B["Board alone<br/>micro-ROS"] --> I["IMU<br/>test_sensors"] --> M["Motors<br/>test_motors"] --> V["Battery<br/>adc_calibrate"] --> C["Chassis<br/>test_acc"] --> L["LiDAR<br/>scan"] --> D["Teleop"] --> N["SLAM + Nav2"]
```

The rule behind the order: **simulation is for the bare board only.** Steps 1 and 2 run the
whole robot simulated, so you learn the cockpit and prove the board before you wire anything.
Your robot's own config (step 3) has **every simulation toggle off** from the start and keeps
them off: a real robot never runs in simulation mode.

> [!IMPORTANT]
> **Sim and real cannot mix. The result of a mix is useless.** A real IMU with simulated wheels
> or a simulated LiDAR is not a partly working robot: the simulated wheels drive a pose the real
> IMU never feels, and a simulated LiDAR scans a virtual room the robot is not in, so the
> odometry, the EKF and SLAM are each told about a different robot and nothing the run measures
> or maps means anything. The cockpit refuses such a robot with
> [`[MIXED SIMULATION REFUSED]`](Troubleshooting#mixed-simulation-refused).

While you build, each subsystem is proved by its own test tool (steps 4 to 8), which runs on the
board by itself and needs nothing else wired. The robot firmware, bringup, SLAM and Nav2 wait
until everything is wired and tested (step 9). See
[[From the bare board to a real robot|Simulation-Mode-and-the-Bare-Module#from-the-bare-board-to-a-real-robot]].

---

## Step 0: What you need

Start small: a compact (under 30 cm), light (under 3 kg) 2WD robot teaches everything a bigger
one needs, with cheaper motors and battery.

| Part | Guidance |
|---|---|
| **Microcontroller** | A Raspberry Pi **Pico 2** (USB serial, `/dev/ttyACM*`) for a robot with a robot computer; an **ESP32** if you want Wi-Fi. A [[reference design|Reference-Designs]] board (Waveshare General Driver, Yahboom YB-EET01, SparkFun XRP, Maker's Pet Mini) saves most of the wiring. All supported boards: [[Home|Home#supported-microcontrollers]] |
| **Motor driver** | A two-PWM driver (AT8236, BTS7960, DRV8833, TB6612 driven two-PWM): two GPIOs per motor instead of three. Avoid the L298N. See [[Motor driver schemes|Pin-Matrix-and-Wiring#motor-driver-schemes]] |
| **Motors** | Brushed gear motors **with quadrature hall encoders**, e.g. 12 V, 150–200 RPM. Note the encoder PPR and the gear ratio from the datasheet; you need them in step 7 |
| **IMU** | Optional. A 9-axis IMU with a magnetometer (ICM-20948), or a 6-axis IMU plus a separate magnetometer. A 6-axis part alone drifts in yaw. Without one the robot maps and navigates on its wheels and LiDAR. See [[Supported sensors|Sensors-and-Maps#supported-sensors]] and [[No IMU|Sensors-and-Maps#no-imu]] |
| **LiDAR** | An LD19 is the easy choice. See [[Which LiDAR|Sensors-and-Maps#which-lidar]] |
| **Battery** | A 3S Li-ion pack (12.6 V full) for 12 V motors, plus a resistor divider or an INA219 so the robot can report its voltage. Which pack, and how to wire its rails: [[Choosing a Battery|Choosing-a-Battery]] |
| **Robot computer** | A Raspberry Pi 5 or another arm64 / x86 computer that runs the cockpit on the robot. See [[Raspberry Pi 5|Installation-and-Docker#raspberry-pi-5-and-other-arm64-computers]] |
| **Small parts** | 2 kΩ resistors for the I2C pull-ups, 220–470 µF low-ESR capacitors for the power rails, a 3.3 V regulator for the encoders and drivers' logic |

---

## Step 1: Install and run in simulation mode

**Do:** install the cockpit ([[Installation & Docker|Installation-and-Docker]]), open the web UI,
pick the **Sim MCU** robot (`bare_sim`) in the header's Robot selector, and press
**🚀 Start 1-Click** with no board plugged in. The Sim MCU runs the firmware on the robot
computer and simulates the whole robot. (A reference design is a real robot: with no board it
is refused rather than simulated.) Then open **Map Viewer** and
press **Connect**. The walkthrough is [[Web UI Guide|Web-UI-Guide]].

**Check:** the run ends with a saved map and the robot back at its start.

**If not:** the fault is in the install, not in hardware you have not wired yet. See
[[Troubleshooting|Troubleshooting]]. What simulation mode covers:
[[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module]].

---

## Step 2: Connect the board alone and check micro-ROS

Before any wiring, prove the board, its USB link and micro-ROS work. A board with nothing
attached is a **bare module**: every pin `-1`, every sensor simulated, so nothing can be driven
or damaged.

**Do:**
1. Plug the board into the robot computer by USB. The header names the silicon (`RP2350`,
   `ESP32`, …) and selects that board's default robot, `lino_<mcu>` (a bare module of it).
2. Press **🚀 Start 1-Click**. A bare module runs simulated; the header badge shows **🧪 Simulation**.
   The run flashes the release image if the board needs it, writes the env block, starts the
   agent and bringup, and checks the topic rates.
3. For an ESP32 on Wi-Fi, fill in the **Secrets** tool tab first (Wi-Fi and agent address).

**Check:** the flasher prints `Board reports: … app=base`, and the **Bringup** tab's health check
shows `/odom/unfiltered`, `/imu/data` and `/scan` publishing (near 50, 50 and 10 Hz). The data is
simulated; what you have proved is the board-to-ROS path.

**If not:** `MCU MISMATCH` means the selected robot is for other silicon
([[it won't flash|Troubleshooting#mcu-mismatch--it-wont-flash]]); a failed write:
[[A flash failed|Troubleshooting#a-flash-failed]]; a board that connects but publishes nothing:
[[no topics|Troubleshooting#the-board-connected-but-there-are-no-topics--slam-sees-nothing]].

---

## Step 3: Create your robot's config

**Do:**
1. **Name your robot first:** type its name in the header's **Robot** field (lowercase letters,
   digits, underscore) and press Enter. `<name>_config.yaml` is created from what is on screen,
   and from then on every selection and every action saves to it: there is no Save to press.
   With a board plugged in, the cockpit has already made one for you, `lino_<mcu>` (for example
   `lino_esp32`): rename it, or keep the name.
2. Start from the nearest design. With a reference board, pick it under **Reference Designs** on
   **MCU & Sim** (tab 1): its controller side becomes your robot's, and your chassis stays (a kit
   brings its own; see [[Reference Designs|Reference-Designs]]). Otherwise leave it at **No design**
   and fill in your board's pins.
3. Fill the tabs in order: **Base** (tab 2: drive type, rough dimensions for now), **Drive &
   Motors** (tab 3: motor driver type), **Sensors** (tab 4), **Pin Matrix** (tab 5: every GPIO).
   The tab-by-tab reference is [[Web UI Layout|Web-UI-Layout#4-the-11-workflow-tabs]].
4. Turn **every simulation toggle off** on the **Sensors** tab (tab 4): the simulated IMU,
   magnetometer, wheels, battery, barometer (`use_sim_env`), LiDAR, sonar and depth camera. This config describes the real
   robot, and it stays all real. A robot built from a reference design already has them off, and
   it runs real.
5. Open **🔌 Wiring Table** on the Pin Matrix tab and wire from that chart:
   [[The wiring chart|Pin-Matrix-and-Wiring#the-wiring-chart]].

**Check:** the Pin Matrix's safety inspector shows no errors
([[Per-MCU validation|Pin-Matrix-and-Wiring#per-mcu-validation]]).

**If not:** move the flagged pins. Strapping pins are a warning, input-only pins used as
outputs and pins that do not exist are errors.

---

## Step 4: I2C sensors (IMU and magnetometer)

> [!NOTE]
> **No IMU, no magnetometer?** Set both to **NONE** on the **Sensors** tab, save, and go on to
> step 5. The robot runs on its wheels and LiDAR: [[No IMU|Sensors-and-Maps#no-imu]].

### Wire it

- Connect the IMU's VCC, GND, SDA and SCL to the pins in the wiring chart. Check whether the
  module has its own 3.3 V regulator: with one, feed it 5 V; without one, 3.3 V.
- **Add pull-ups:** 2 kΩ from SDA to 3.3 V and from SCL to 3.3 V. The Pico and ESP32 modules have
  none on the I2C pins, and most breakout boards carry weak 10 kΩ ones. Some controller boards
  fit them already (the SparkFun XRP has 2.2 kΩ on its IMU bus).
- Power the IMU from the microcontroller's supply, not the motor supply; motor noise reaches its
  ADCs.

### Mount it the right way round

The firmware publishes `/imu/data` in the frame `imu_link`, and ROS expects
[REP-103](https://www.ros.org/reps/rep-0103.html) axes: **x forward, y left, z up**. The board's
orientation filter works in ENU
([[the board fuses in ENU|Heading-and-Magnetometer-Calibration#the-board-fuses-the-orientation-in-enu]]).
Mount the IMU flat, with its printed X arrow toward the robot's front and its Y arrow toward the
left. A separate magnetometer goes the same way, as far from the motors, battery and LiDAR as
the chassis allows, on a plastic standoff.

If it cannot be mounted that way, describe the rotation in the config's `geometry.imu` block
(metres and **radians**, base_link to imu_link):

```yaml
geometry:
  imu: {x: 0.0, y: 0.0, z: 0.03, roll: 0.0, pitch: 0.0, yaw: 0.0}
```

The **Base** tab edits only `x`, `y` and `z`; `roll`, `pitch` and `yaw` are set in the YAML
(Config Studio tool tab). They go into the generated URDF as the `base_link → imu_link`
transform. Aligned mounting remains the simpler choice: there is no axis remap in the firmware,
and every check below assumes it.

> [!NOTE]
> `simulation.imu_mount_roll_deg` and `imu_mount_pitch_deg` (on the reference configs) are **not**
> mounting corrections. They tilt the *simulated* IMU so the bench can test the code that copes
> with a tilted part. A real robot ignores them.

### Test it

**Do:**
1. On **Hardware Tests** (tab 6), run **`i2c_detect`**. It needs the robot's I2C bus: SDA and SCL
   on the Pin Matrix, or a reference design that brings them (the UNO Q names its fixed Qwiic bus).
   Without them the button is disabled and the tool is refused, because it would scan a bus nobody
   wired. It prints the pins it scanned
   (`Scanning I2C bus (SDA:…, SCL:…, from the env)...`), one `[0x68] Device ACK received` line
   per address that answered, and an *Identified Hardware Matrix* naming each chip. The
   **⚡ Auto-Detect Sensors** button on the Sensors tab runs the same probe.
2. Run **`test_sensors`**. It scans the bus, prints `[+] IMU initialized successfully.`, then
   once a second a line such as

   ```text
   ACC [m/s^2] X: 0.12 Y:-0.08 Z: 9.79 | GYR [rad/s] X: 0.00 Y: 0.00 Z: 0.00 | MAG [uT] X:21.40 Y:-3.10 Z:-38.20
     BAT:  0.00V | RANGE:  0.00m
   ```

   (an IMU that fuses on-chip, such as the BNO085, shows `RPY [deg]` in place of `MAG`).

The firmware finds the IMU and magnetometer by probing the bus, so the chip names in the config
are only a fallback: [[the bus wins|Sensors-and-Maps#supported-sensors]]. With **AUTO**, nothing
on the bus means no IMU and no magnetometer: the robot runs on its wheels, and nothing is
simulated in their place.

**Check the orientation** with `test_sensors` running:

| Hold the robot (or the board) | Expect |
|---|---|
| Level, still | `ACC Z` ≈ +9.8, `X` and `Y` near 0; `GYR` all 0.00 |
| Front raised 90° (nose up) | `ACC X` ≈ +9.8 |
| Left side raised 90° | `ACC Y` ≈ +9.8 |
| Turned counter-clockwise, seen from above | `GYR Z` positive while it turns |

> [!IMPORTANT]
> **The robot must not move while the IMU calibrates.** Every time the IMU starts (power-on,
> reset, or a flash), the firmware averages the gyro for about 2 seconds to measure its bias.
> During that time, keep the robot (or the board) still and the wheels stopped: don't carry
> it, push it or drive it. If it moves, the firmware takes the motion for the bias and
> subtracts it from every reading for the rest of the run, so the heading drifts. The console
> says so: `[imu] gyro calibration is SUSPECT ... Stand it still and reset.` A good calibration
> prints `[imu] gyro bias ... (spread ..., still)`.

**If not:**
- **Nothing answers on the bus, or no IMU or magnetometer is identified:** that is not an error.
  It means this robot has no IMU and no magnetometer. If you fitted none, set **IMU** and
  **Magnetometer** to **NONE** on the **Sensors** tab and go on to step 5. If you did fit one,
  check SDA/SCL are not swapped, the pull-ups, power and ground.
- An axis has the wrong sign or the wrong axis carries gravity: the part is rotated. Remount it,
  or set `geometry.imu` (above).
- `test_sensors` is refused with `[TOOL REFUSED]`: a simulation toggle is still on in your
  robot's config. Turn them all off (step 3).
- Don't start the robot firmware (`base`) yet. On a real robot it treats a configured IMU that
  does not answer as fatal (the LED flashes **3 times** in a loop; 4 times: the magnetometer), so
  a robot without one must say **NONE** (above). The rest of the robot isn't wired yet either: it
  comes in step 9.

---

## Step 5: Motors and encoders

> [!WARNING]
> **Lift the robot so the wheels spin freely.** `test_motors` drives each motor at a quarter of
> full PWM, so a wrong wire or a reversed motor shows before the wheel is going fast.

### The wheel order

| Motor / encoder | Wheel | Used on |
|---|---|---|
| `motor1` / `encoder1` | front-left (the left wheel on a 2WD) | all |
| `motor2` / `encoder2` | front-right (the right wheel on a 2WD) | all |
| `motor3` / `encoder3` | rear-left | 4WD skid steer, mecanum |
| `motor4` / `encoder4` | rear-right | 4WD skid steer, mecanum |

The firmware commands a **positive RPM on a wheel to move the robot forward**, on every wheel,
and expects a positive encoder reading back. The right-side motors face the other way, so a
right motor wired the same as its left partner usually turns backwards; that is what the
`invert` flags are for ([[Wheel-order convention|Pin-Matrix-and-Wiring#wheel-order-convention]]).
Each encoder must be paired with its own motor: `encoder1` on the wheel `motor1` drives.

### Wire one side at a time

Wire the motor driver and `motor1` with `encoder1` first; when that wheel tests correctly, add
the next. Check your motor's 6-pin encoder header against its datasheet (the pin order differs
between makers). Hall encoders usually run on 3.3 V; one with 5 V outputs needs a level shifter.
Power the motors straight from the battery, not through a regulator.

### Test

**Do:** on **Hardware Tests**, run **`test_motors`** and open **📡 Monitor**. Each motor in turn runs
   forward for 8 seconds at a quarter of full PWM, the others stopped; after all of them, the same
   in reverse. A 2WD base runs motors 1 and 2; a 4WD or mecanum base runs all four. At the
   [tool's prompt](#the-tool) the same run is `motors`, and `motors 100` runs it at full power
   (the rated RPM check below).

**Check:** once a second it prints the four encoder readings, in motor order:

```text
MOTOR2 FWD RPM      0.0     72.8      0.0      0.0
ENC POLL 0/0 265/265 0/0 0/0  levels 11 10 10 01
MOTOR2 FWD RPM      0.0     73.6      0.0      0.0
ENC POLL 0/0 273/273 0/0 0/0  levels 11 01 10 01
MOTOR2 SPEED   0.39 m/s STOP  0.010 m
```

`ENC POLL` reads each encoder's A and B lines directly, every 100 µs, and gives how often each
changed level in that second (motor 1 A/B, motor 2 A/B, ...), then the levels. It does not go
through the encoder counter, so it tells two faults apart: **lines that change while the RPM
stays 0** is the counting; **lines that never change while the wheel turns** is the encoder's
wiring or its supply. Only the running motor's pair should change.

- The wheel that turns is the one named (`MOTOR1` = front-left), and it turns the way that
  would drive the robot **forward** during `FWD`, backward during `REV`.
- Only that motor's column moves, **positive** in `FWD`, negative in `REV`.
- At full power (`tm_pct=100`) the RPM is close to the motor's rated no-load RPM at your battery
  voltage; at the default quarter it is well below it. A reading 2×, 4× or 30× off what the
  tachometer shows means `counts_per_rev` is wrong (step 7).

> [!TIP]
> **Verify the RPM with a laser tachometer.** It is the recommended check. Stick a small
> reflective strip on the wheel, aim the tachometer at it while `test_motors` runs that motor,
> and compare its reading with the `RPM` column. They should agree within a few percent. If
> they don't, `counts_per_rev` is wrong, and every speed and distance the robot reports is off
> by the same factor. The tachometer is also the right way to measure **Rated motor max RPM**
> (step 7): datasheet figures are for a nominal voltage and an unloaded motor, not your pack.
- `SPEED` is that wheel's top linear speed; `STOP` is how far it coasts to a stop.

**One wheel at a time.** At the [tool's prompt](#the-tool), `motor 1 25` spins motor 1 forward at
25 % until you type `stop` (or for 120 s; `motor 1 25 10` for 10 s), printing its RPM and the
`ENC POLL` line once a second, so you can walk round the robot, name the wheel and check its
wiring. A minus power runs it in reverse; `motor all 25` drives all four, each wheel's counted
RPM beside its polled edges. `set tm_pct 50` while it runs changes its power.

**If not:**

| Symptom | Fix |
|---|---|
| The wheel turns backward in `FWD` | set that motor's **invert** (tab 3, `pins.motorN.invert: true`) or swap its two motor leads |
| The wheel turns forward but its RPM is negative | set that **encoder's** invert (`pins.encoderN.invert: true`) or swap its A/B pins |
| A different wheel turns | the motor pins are on the wrong channel: fix the Pin Matrix or the wires |
| The RPM appears in another motor's column | the encoders are swapped between wheels |
| The column stays at 0 | encoder power, ground or pins |
| The wheel turns one way only, or invert changes nothing | a missing ground between the microcontroller and the motor driver |
| `[TOOL REFUSED]` | a simulation toggle is still on in your robot's config (step 3) |

Each change is an env write, not a rebuild: change the setting (it is saved as you go) and run the
tool again.

---

## Step 6: Battery sense

**Do:** wire the divider to an ADC pin (or fit an INA219 on the I2C bus), enter the pin and R1 /
R2 on the **Sensors** tab's Battery section, and save. `test_sensors` now prints a real `BAT:` voltage.

On a **classic ESP32**, calibrate the ADC: jumper the DAC pin to the battery-sense pin and run
**`adc_calibrate`** on the Hardware Tests tab (or **Run Hardware Calibration** in the ESP32 ADC
Calibration Studio). It sweeps the DAC, stores a lookup table in its own flash partition and
prints an `[ADC_JSON]` curve that the cockpit draws. Remove the jumper afterwards. The full
procedure: [[ADC Calibration (ESP32)|ADC-Calibration-ESP32]].

**Check:** `BAT:` agrees with a multimeter on the pack.

**If not:** recheck R1 / R2 and the pin. `adc_calibrate` exists only on boards with a DAC (the
classic ESP32); on others the board starts `base` and says so on serial. It is refused if the config
still simulates the battery (step 3).

---

## Step 7: Assemble the chassis and measure it

Mount everything as it will run. Mount the boards on standoffs, add 220–470 µF capacitors on the
power lines close to the motor drivers, and keep the magnetometer away from the motors and
battery.

**Measure and enter** on the **Base** tab (tab 2), then save:

| Field (config key) | What to measure |
|---|---|
| Wheel diameter (`kinematics.wheel_diameter`) | the tyre's outside diameter, metres |
| Track width (`kinematics.lr_wheels_distance`) | centre to centre of the left and right wheels |
| Wheelbase (`kinematics.fr_wheels_distance`) | centre to centre of the front and rear axles (4WD and mecanum only) |
| Rated motor max RPM (`kinematics.max_rpm`) | the motor's no-load RPM at its operating voltage: measure it with a laser tachometer during `test_motors` |
| Encoder CPR (`kinematics.counts_per_rev`) | counts per **wheel** revolution: encoder PPR × 4 (quadrature) × gear ratio. Or give `encoder_ppr` and `gear_ratio` and the cockpit multiplies |
| Operating / max power voltage | the voltage the RPM is rated at, and what your pack actually delivers (the top speed is scaled by their ratio) |
| Total robot mass, body and sensor placement | weigh the robot; measure the LiDAR and IMU positions from the axle midpoint |
| Angular scale (`kinematics.angular_scale`) | tracks and skid-steer wheels scrub in a turn, so the body turns less than the wheels say. Turn the robot in place, compare the turn with the LiDAR or a mark on the floor, and enter wheels' turn ÷ body's turn (a tracked robot measured 1.24). A 2wd on tracks is a differential base and takes it too; wheels that do not scrub leave it at 1.0 |

Run `test_motors` again: with the right CPR, `SPEED` matches the wheel's real top speed.

### Find the real limits: `test_acc`

`test_motors` measures free-spinning wheels. **`test_acc`** measures the loaded robot on the
floor. **Give it a clear space of a few metres**, put it on the ground with its full load, and run
it from the Hardware Tests tab.

It first identifies each wheel (`IDENT deadzone …`, `IDENT plant …`, `IDENT loop …` lines: the
smallest PWM that turns it, its step response, and whether the PID settles). Every step drives
**all the wheels together, out and then back**, so the robot stays near where it started. Then it
drives forward and back for one second each at full, half and quarter power, and spins
counter-clockwise and clockwise at half that power. The gains, wheel size and drivetrain come
from the env, so the numbers describe this robot, not the image. A robot that would cover too much
floor in a second takes a shorter run: `acc 500` (300-1000 ms, 1000 by default; the env key `ta_ms`) shortens each run
phase and the identification step with it, and the `IDENT gains` line prints the step length
(`step_ms`). Each run prints:

```text
MAX PWM 1023.0 -1023.0
MAX VEL   0.55   0.00 m/s    0.23 rad/s
MIN VEL  -0.54   0.00 m/s   -0.15 rad/s
MAX ACC  10.50   0.00 m/s2    7.68 rad/s2
MIN ACC -10.39   0.00 m/s2  -11.42 rad/s2
IMU ACC   3.45  -4.68 m/s2
time to 0.9x max vel   0.14 sec
distance to stop   0.02 m
```

A spin run prints its distance to stop in `rad`. The spin runs depend on step 5: a wrong invert flag shows up here as a robot that drives instead
of turning. Save the serial output to a file and feed it to the drivetrain report, which turns it
into Nav2 velocity and acceleration limits and PID gains:

```bash
python3 scripts/drivetrain_report.py --params <robot>_config.yaml --from-test-acc test_acc.log --write
```

`--write` writes the derived limits back into the config and records the measurement under
`kinematics.step_response`. A measured robot's Nav2 speed limits follow the speed it actually
reached.

**Stopping it.** On a Wi-Fi robot, send `lino-stop` to the board's ping port (UDP 3233): it halts
the motors at once and answers `lino-stop ok`; the tool is back at its prompt. On the console, `stop`, `s` or an empty line does the same.
The motors are also held off from the first line of the firmware's startup, so a robot never drives
while it boots.

**From the 1-Click.** `--test-acc` runs all of this on the floor for you, between the first map and
the goals: it finds a clear metre all round, runs `test_acc`, drives back to where it started by the
LiDAR, and finishes the run on the derived gains and limits. `test_acc` runs instead of the base
firmware, so no odometry is published while it runs: the 1-Click pauses SLAM's new measurements
meanwhile, and once the robot is back sets the EKF to the pose it had before, so the next goal
starts from where the robot really is. See
[[the six stages|The-One-Click-Pipeline#the-six-stages]]. Without a log, the same report (and the **Base** tab's physics HUD)
estimates the limits from the drivetrain model. `--test-acc` runs only on a Wi-Fi robot or the
Sim MCU, mapping with SLAM (not `--map`); anywhere else the run reports it skipped. `test_acc` is
refused if the config still simulates the wheels (step 3).

---

## Step 8: Mount the LiDAR

**Do:**
1. Mount the LiDAR high enough to see over the chassis, ideally on the centre line, with its
   **zero-angle direction facing forward** (the LiDAR's datasheet marks it). Measure its position
   from the axle midpoint and enter **LiDAR X / Y / Z** on the **Base** tab. If its zero does not
   face forward, enter the turn as **LiDAR Yaw** (radians, counter-clockwise positive). The scan is
   published in the `laser` frame, placed by these numbers.
2. Choose the model on the **Sensors** tab ([[Which LiDAR|Sensors-and-Maps#which-lidar]]). Save.
3. On **LiDAR / Scan** (tab 7), start the standalone laser driver and the live viewer.

**Check:** the viewer draws the scan in the LiDAR's own frame: its zero direction points to the
**right** of the circle and angles increase counter-clockwise, so the robot's left is up. Put a
box in front of the robot: it should appear to the right of the centre. If it appears elsewhere,
the angle between where it is and where it should be is your LiDAR Yaw.

**Mask the robot's own parts.** Posts, a mast or a deck that the LiDAR sees appear at a few
centimetres in every scan and are mapped as a wall that moves with the robot. Remove them with
`lidar.mask`: sectors in degrees in the **robot** frame (0 ahead, counter-clockwise; the mounting
yaw is taken off for you) or boxes in metres. See
[[Masking the robot out of its own scan|Sensors-and-Maps#masking-the-robot-out-of-its-own-scan]].

**If not:** no data at all: the serial port and baud rate on tab 7, and
[[/scan says NO DATA|Troubleshooting#scan-says-no-data-on-a-bare-module]].

---

## Step 9: First bringup and teleop

This is the first time the whole robot runs, so everything must be wired and tested (steps 4 to
8). There is no half-way: a part that isn't there yet can't be stood in for by its simulation.

> [!IMPORTANT]
> **Keep the robot still at every start.** Each power-on, reset and flash calibrates the IMU for
> about 2 seconds (step 4). Don't push or drive the robot until it has finished, or the heading
> drifts for the whole run.

**Do:** check the Sensors tab once more: every simulation toggle is off. The header's badge reads
**🔧 Real**: your pins make it a real robot, and 1-Click and Bringup run it in Real mode. Switch the board back to the robot firmware (pick `base` on the Hardware Tests tab and flash it;
that also writes the env from your saved config). Start the stack on the **Bringup** tab (tab 8), then drive slowly with the virtual gamepad on
**Teleop** (tab 9), with the Map Viewer connected.

**Check:**
- The health check shows `/odom/unfiltered` and `/imu/data` near 50 Hz (a robot without an IMU
  has no `/imu/data`, and its row says so), `/scan` near 10 Hz, and
  the `odom → base_footprint → laser` TF chain complete.
- Push the stick **forward**: the robot drives forward and its pose in the Map Viewer moves the
  same way. Turn **left**: the robot turns counter-clockwise and the drawn pose agrees.
- The scan stays still against the room while the robot turns in place.

`scripts/drive_suite.py --config <robot>_config.yaml` checks the same thing by numbers: eight
manoeuvres, each compared in sign and magnitude with the odometry (see
[[Proving the base actually moves|The-One-Click-Pipeline#proving-the-base-actually-moves]]).

**If not:** a robot that drives backward or spins when told to go straight has a motor or encoder
invert wrong (back to step 5). A scan that rotates while the robot turns in place points to the
LiDAR Yaw or the IMU orientation (steps 8 and 4). A health check with red rows:
[[red rows|Troubleshooting#the-bringup-health-card-shows-red-rows-on-a-robot-that-is-clearly-publishing]].

---

## A Wi-Fi robot leaves the cable

An ESP32 or ESP32-S3 robot on the Wi-Fi transport (`udp4`) is flashed over USB **once**. After that
it is unplugged and mounted, and everything else runs over Wi-Fi: the test tools, bringup, teleop,
SLAM and Nav2. It is found by the name you pick it by, never by a port.

**Before the first flash, enter the Wi-Fi keys** (the **Secrets** tool tab: the network and its
password). That flash is what gives the board its network, so the 1-Click refuses a Wi-Fi robot that
has none (`[NO WI-FI KEYS]`), and nothing is written.

**At the first USB flash** the cockpit:
- gives the robot its own **OTA password** (generated if it has none, kept with your config's secrets,
  never shown) and writes it into the board's env;
- hears the board name itself over the cable (its `uid`) and records which robot it is;
- waits for the board's first boot on Wi-Fi and records its **IP address**.

The **MCU & Sim** tab (tab 1) shows both names of the robot on the network:
- **Network Name** is the robot's mDNS name (`<name>.local`). Blank means the robot's name, made
  DNS-safe (`yb_eet01` → `yb-eet01`).
- **Robot IP Address** is the address detected at that first boot, kept current by the board's
  answers. Leave it to stay automatic, or edit it to pin one.

**Unplugged**, the cockpit asks for the board: first at its IP address, then at `<name>.local`, then
by a broadcast. The board answers with its banner (application, firmware build, `uid`); it also sends
that banner to the cockpit's syslog every minute. **🚀 Start 1-Click**, **Flash**, and switching tools
on **Hardware Tests** then write the board **over the air**, with its OTA password. Each write is
confirmed by the board itself after it reboots, and a board that answers as another `uid` is never
written. A diagnostic tool's output comes back over syslog: **Monitor** on Hardware Tests streams it
live, and a robot that does not answer stops the run with *not on USB and not heard on Wi-Fi*, never
quietly falling back to the simulated MCU.

> [!NOTE]
> An ESP32 on the old partition layout needs **one more USB flash**: it brings the partition layout
> that lets the env be written over the air. Until then it takes a new application over the air but
> refuses an env.

---

## Step 10: Calibrate the magnetometer

Calibrate on the finished robot, with the battery, motors and wiring in their final places:
the hard-iron offset belongs to this chassis. Run the standard
`robot_calibration magnetometer_calibration` (or **⚡ Run Calibration** on the Sensors tab), put
the three numbers into `base_controller.imu_tuning.mag_bias`, save and re-deploy; it is an env
write, not a reflash. The procedure and its traps:
[[Calibrating the magnetometer|Heading-and-Magnetometer-Calibration#calibrating-the-magnetometer]].

**Check:** in a long mapping run the live scan stays aligned with the walls it mapped.

---

## Step 11: SLAM and Nav2 on the real robot

**Do:** on the **Operations** tab (tab 11) press **▶ Start 1-Click Pipeline**. There is no mode
to pick: the robot's config decides it. A bare module runs simulated; a robot built from a design,
or with any pin assigned, runs real. The header badge shows which (**🔧 Real** here).
The real space replaces the simulated world. Start in a small room with a clear floor and stay
next to the robot. Before anything drives it, the run checks the LiDAR's whole circle for
0.40 m of room and inches the robot slowly clear if it is short (`[4.8/6] [CLEARANCE]`). You can also run SLAM and Navigation by hand on **SLAM & Nav** (tab 10) and
save the map there. What each stage checks: [[The six stages|The-One-Click-Pipeline#the-six-stages]].

**Check:** the topic gate passes, SLAM publishes a map, the robot explores and returns, and the
map is saved under `maps/`. To reuse it: [[Navigating on a saved map|Sensors-and-Maps#navigating-on-a-saved-map]].

**If not:** see the Nav2 and SLAM entries in [[Troubleshooting|Troubleshooting]], for example
[[Nav2 fails a goal leg|Troubleshooting#nav2-fails-a-goal-leg-or-the-run-ends-goal-not-reached]]
and [[the scan at an angle to the walls|Troubleshooting#the-map-view-draws-the-live-scan-at-an-angle-to-the-walls-it-just-mapped]].

---

## Step 12: When you are stuck

### The tool

The firmware has one mode. After every boot, `base` waits 3 s (`tool_wait`, in ms; 0 = no wait)
before it starts micro-ROS. Type **`tool`** and Enter on the board's console in that time, or send
`lino-tool` to a Wi-Fi robot's ping port, and the board stays in the **tool**: a command shell on
its console. Each test is a command:

| Command | Run it at | What it does |
|---|---|---|
| `i2c [secs]` | step 4, whenever a chip goes missing | scans the I2C bus and names each chip; with `secs`, again every `secs` until stop |
| `sensors` | step 4, again after each sensor | IMU, magnetometer, battery, range and barometer, once a second, until stop |
| `motor <1-4\|all> <pct> [secs]` | step 5 | one wheel (or all four) at `pct` % power, minus = reverse, until stop (120 s at most unless `secs` says) |
| `motors [pct]` | step 5, again after setting CPR | each motor in turn, forward then reverse, 8 s each (a quarter of full PWM unless `pct`); RPM, the encoder lines polled directly, top speed, stopping distance |
| `adc` | step 6 (classic ESP32 only) | DAC sweep into the battery ADC, stored lookup table |
| `acc [ms]` | step 7, robot on the floor | per-wheel identification, then full / half / quarter power runs (each run phase `ms`, 300-1000) |
| `set <key> <value>` | any time | changes an env value until the next boot (`set <key>` alone clears it); a running command sees it at once |
| `get [key]` | any time | one env value, or all of them |
| `status` | any time | what the board found and what is running |
| `base` | when done | restarts into the robot firmware (also `exit`, `reboot`) |

**Stop** a running command with `stop`, `s` or an empty line; a Wi-Fi robot also takes the
`lino-stop` datagram. The motors go off and the prompt comes back. A command that drives the
wheels is refused when the env simulates them (`motor`, `motors`, `acc`), `adc` when it simulates the
battery, and `i2c` when the env assigns no I2C pins and names no fixed bus.

**The tool uses real parts only.** It scans the bus once at boot and starts only the chips that
answer: never a simulated IMU or magnetometer, and the simulated battery and barometer stay off
whatever the config's simulation toggles say. A part that is not fitted prints `No IMU`,
`No magnetometer`, `IMU ACC none (no IMU)` or `RANGE none`.

**From a shell**, `scripts/lino_tool.py` restarts the board, catches its window and drives it:

```bash
# USB: an interactive terminal (Ctrl-] leaves)
python3 scripts/lino_tool.py --port /dev/ttyACM0 --env pico2

# commands, then back to base; `sleep N` waits, `stop` stops the running command
python3 scripts/lino_tool.py --port /dev/ttyUSB0 --env esp32 --params <robot>_config.yaml \
    -c i2c -c "motor 1 25" -c "sleep 5" -c stop --base

# Wi-Fi: found by its config, as an over-the-air flash finds it
python3 scripts/lino_tool.py --params <robot>_config.yaml -c sensors -c "sleep 3" -c stop --base
```

On USB it restarts an ESP32 through EN and an RP2 through BOOTSEL. On Wi-Fi, `lino-tool` is
guarded like OTA: a board with an OTA password answers with a one-time nonce, and only the
answer `md5(password:nonce)` within 10 s takes it out of micro-ROS. The tool then listens on TCP
`term_port` (2323) and asks for the same password; one terminal at a time
(`nc 192.168.1.20 2323` works too). If the terminal drops while a wheel is turning, the wheels stop.

Leaving the tool needs no env write: `base`, or a power cycle. The old application names
(`app=test_sensors`, `test_motors`, `test_acc`, `i2c_detect`, `adc_calibrate`) still boot the
tool and run their command at once, for scripts that write them; `app=tool` with `tool_run=<command>`
does the same for any command. A `❌ [TOOL REFUSED]` from the flasher means the part that tool
tests is missing or simulated in the config (step 3); nothing is written.
See [`[TOOL REFUSED]`](Troubleshooting#tool-refused).

### Where to look

- Search [[Troubleshooting|Troubleshooting]] for the exact message.
- Every tab, field and button: [[Web UI Layout|Web-UI-Layout]].
- Pins, drivers and the wiring chart: [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]].
- Boards that already work, with their pin tables: [[Reference Designs|Reference-Designs]].
- The LED on a board running `base`: **3 flashes** = IMU not found, **4** = magnetometer not
  found, **2** = micro-ROS could not create its topics.

---

Back to [[Home]] · Next: [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]].
