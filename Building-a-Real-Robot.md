# Building a Real Robot

A step-by-step guide for a first real robot, from an empty bench to SLAM and Nav2. It follows the
order of the [linorobot2_hardware wiki](https://github.com/hippo5329/linorobot2_hardware/wiki)
workflow: test the board before wiring, add one subsystem at a time, test each with its
diagnostic tool, then assemble and drive. The difference is how each step is done: nothing is
compiled. Every board runs prebuilt release firmware, and your robot's wiring and
settings travel in a 4 KB [env block](The-Env-Partition-and-Prebuilt-Images) that the cockpit
writes from your config.

> **In This Guide:** [Recommended starter build](#recommended-starter-build-mc200--yahboom-yb-eet01--ld19-wi-fi-robot) · [0 Parts](#step-0-what-you-need) · [1 Simulation first](#step-1-install-and-run-in-simulation-mode) · [2 Board alone](#step-2-connect-the-board-alone-and-check-micro-xrce-dds) · [3 Config](#step-3-create-your-robots-config) · [The tool](#the-tool-test-sensors-and-motors) · [Bring-up checklist](#the-bring-up-checklist) · [4 IMU](#step-4-i2c-sensors-imu-and-magnetometer) · [5 Motors](#step-5-motors-and-encoders) · [6 Battery](#step-6-battery-sense) · [7 Chassis](#step-7-assemble-the-chassis-and-measure-it) · [Mecanum X pattern](#mecanum-x-pattern-wheel-setup) · [8 LiDAR](#step-8-mount-the-lidar) · [9 First drive](#step-9-first-bringup-and-teleop) · [Speeds vs LiDAR](#check-the-speeds-against-the-lidar) · [Real limits (acc)](#find-the-real-limits-acc) · [10 Magnetometer](#step-10-calibrate-the-magnetometer) · [11 SLAM & Nav2](#step-11-slam-and-nav2-on-the-real-robot) · [12 Stuck?](#step-12-when-you-are-stuck)

```mermaid
flowchart LR
    S["Simulation<br/>(bare board)"] --> B["Board alone<br/>Micro-XRCE-DDS"] --> I["IMU<br/>sensors"] --> M["Motors<br/>motor, enc"] --> V["Battery<br/>adc"] --> C["Chassis<br/>acc"] --> L["LiDAR<br/>scan"] --> D["Teleop"] --> K["Speeds vs<br/>LiDAR"] --> N["SLAM + Nav2"]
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

While you build, each subsystem is proved by a command of the [tool](#the-tool-test-sensors-and-motors)
(steps 4 to 7), which runs on the board by itself and needs nothing else wired. The robot firmware, bringup, SLAM and Nav2 wait
until everything is wired and tested (step 9). See
[[From the bare board to a real robot|Simulation-Mode-and-the-Bare-Module#from-the-bare-board-to-a-real-robot]].

---

## Recommended starter build: MC200 + Yahboom YB-EET01 + LD19 Wi-Fi robot

If you want a robot that simply works, build the recommended starter kit: four items, no soldering,
no wiring beyond plugging cables into their ports, and no robot computer on the robot. The
ESP32-S3 board carries Micro-XRCE-DDS over Wi-Fi, so ROS 2 (the agent, SLAM and Nav2) runs on your
desktop or laptop on the same network; the USB cable is only for the first flash.

1. [MC200 4WD Mecanum Wheel Robot Car Chassis Kit](https://www.amazon.com/dp/B09KL37P43) — the
   chassis, four gear motors with encoders, four mecanum wheels, and a 2-cell 18650 battery holder.
2. [Yahboom microROS Control Board (YB-EET01 V2.0, ESP32-S3)](https://www.amazon.com/dp/B0CX3Z337D)
   — all-in-one: four encoder-motor driver channels, an IMU, Wi-Fi, the LiDAR UART and a 5 V
   regulator, onboard.
3. [LDROBOT LD19 LiDAR](https://www.amazon.com/dp/B0B1V8D36H) (or the Oradar MS200 from the
   Yahboom bundle).
4. **Battery:** a 2S or 3S Li-Po pack, **or** two 18650 cells in the MC200's included 2-cell holder
   (works out of the box as 2S 7.4 V; cells not included).

Wiring is one plug per function and follows the board's `M1`–`M4` silkscreen labels: `M1` =
front-left, `M2` = front-right, `M3` = rear-left, `M4` = rear-right. The LiDAR goes into the
board's LiDAR header and the pack into its battery input. The complete bill of materials, package
contents, hardware specifications and wiring table live on the
[[Yahboom YB-EET01 Reference Design|Reference-Design-Yahboom-YB-EET01]] page; the steps below then
take you through testing, measuring and driving the build.

### Mecanum X-pattern wheel setup at a glance

The kit's four wheels must be mounted so their rollers form an **X pattern** when seen from above:
the two wheels on each diagonal (FL+RR and FR+RL) carry the same roller tilt, and the two diagonals
tilt opposite to each other, crossing at the centre of the chassis. The rollers touching the floor
then trace an **O** (a diamond) around the robot. The `\` and `/` below are each wheel's top
rollers seen from above:

```
                --------------- FRONT ---------------

   M1 (FL)                                M2 (FR)
   rollers  \                              rollers  /
  +-------------+                        +-------------+
  |    \  \  \  |                        |   /  /  /   |
  +-------------+                        +-------------+
        \                                          /
         \      the rollers form an X             /
          \     diagonals: FL+RR and FR+RL       /
  +-------------+                        +-------------+
  |    /  /  /   |                        |   \  \  \   |
  +-------------+                        +-------------+
        /                                          \
   rollers  /                            rollers  \
   M3 (RL)                                M4 (RR)

                --------------- BACK ----------------
```

Mecanum wheels are sold in left-hand and right-hand pairs: the two left-hand wheels mount on the
left side (M1 front-left and M3 rear-left), the two right-hand wheels on the right side (M2
front-right and M4 rear-right), so the diagonals match. A left-hand wheel on a right-hand corner
(or vice versa) breaks the X into an O: the robot still drives forward and often strafes, but it
**cannot rotate in place** — the wheels fight each other and the chassis squats and slips.

Full diagram, the wheel spin table, the bench verification and the O-pattern troubleshooting:
[Mecanum X-Pattern Wheel Setup](#mecanum-x-pattern-wheel-setup) below.

---

## Step 0: What you need

Start small: a compact (under 30 cm), light (under 3 kg) 2WD robot teaches everything a bigger
one needs, with cheaper motors and battery.

| Part | Guidance |
|---|---|
| **Microcontroller** | A Raspberry Pi **Pico 2** (USB serial, `/dev/ttyACM*`) for a robot with a robot computer; an **ESP32** if you want Wi-Fi. A [reference design](Reference-Designs) board (Waveshare General Driver, Yahboom YB-EET01, SparkFun XRP, Maker's Pet Mini) saves most of the wiring. All supported boards: [Home](Home#supported-microcontrollers) |
| **Motor driver** | A two-PWM driver (AT8236, BTS7960, DRV8833, TB6612 driven two-PWM): two GPIOs per motor instead of three. Avoid the L298N. See [Motor driver schemes](Pin-Matrix-and-Wiring#motor-driver-schemes) |
| **Motors** | Brushed gear motors **with quadrature hall encoders**, e.g. 12 V, 150–200 RPM. Note the encoder PPR and the gear ratio from the datasheet; you need them in step 7. Size them from the load: total force F = robot mass × target acceleration; per-motor torque = F ÷ number of motors × wheel radius; the RPM you need is top speed ÷ wheel circumference × 60 (a 10 kg robot reaching 0.5 m/s in 0.5 s on 10 cm wheels needs about 12.5 kg·cm at ~100 RPM per motor on 4WD) |
| **IMU** | Optional. A 9-axis IMU with a magnetometer (ICM-20948), or a 6-axis IMU plus a separate magnetometer. A 6-axis part alone drifts in yaw. Without one the robot maps and navigates on its wheels and LiDAR. See [Supported sensors](Sensors-and-Maps#supported-sensors) and [No IMU](Sensors-and-Maps#no-imu) |
| **LiDAR** | An LD19 is the easy choice. See [Which LiDAR](Sensors-and-Maps#which-lidar) |
| **Battery** | A 3S Li-ion pack (12.6 V full) for 12 V motors, plus a resistor divider or an INA219 so the robot can report its voltage. Which pack, and how to wire its rails: [Choosing a Battery](Choosing-a-Battery) |
| **Robot computer** | A Raspberry Pi 5 or another arm64 / x86 computer that runs the cockpit on the robot. See [Raspberry Pi 5](Installation-and-Docker#raspberry-pi-5-and-other-arm64-computers) |
| **Small parts** | 2 kΩ resistors for the I2C pull-ups, 220–470 µF low-ESR capacitors for the power rails, a separate 3.3 V LDO regulator for the encoders (never the microcontroller's or robot computer's 3.3 V pin; see [Power the motors and encoders](#power-the-motors-and-encoders)) |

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

## Step 2: Connect the board alone and check Micro-XRCE-DDS

Before any wiring, prove the board, its USB link and Micro-XRCE-DDS work. A board with nothing
attached is a **bare module**: every pin `-1`, every sensor simulated, so nothing can be driven
or damaged.

**Do:**
1. Plug the board into the robot computer by USB. The header names the silicon (`RP2350`,
   `ESP32`, …) and selects that board's default robot, `lino_<mcu>` (a bare module of it).
2. For an ESP32 on Wi-Fi, fill in the **Secrets** tool tab (Wi-Fi and agent address).
3. Press **🚀 Start 1-Click**. A bare module runs simulated; the header badge shows **🧪 Simulation**.
   The run flashes the release firmware if the board needs it, writes the env block, starts the
   agent and bringup, and checks the topic rates.

**Check:** the flasher prints `Board reports: … app=base`, and the **Bringup** tab's health check
shows `/odom/unfiltered` and `/imu/data` publishing near 50 Hz, and `/scan` near 10 Hz where the
board's simulated LiDAR has a way to the robot computer: a native USB link (Pico, Pico 2, XRP, an
ESP32-S3 on its USB port), a fast UART, or Wi-Fi. A bare ESP32 on its serial cable has none: the
run says `No /scan: …`, checks the topics and the drive only, and runs no SLAM or Nav2. The data is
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
4. Check that **every simulation toggle is off** on the **Sensors** tab (tab 4): the simulated IMU,
   magnetometer, wheels, battery, barometer (`use_sim_env`), LiDAR, sonar and depth camera. The
   first pin you assign does this for you: the robot stops being a bare module, the cockpit turns
   every one of them off and says so in the log. This config describes the real robot, and it
   stays all real. A robot built from a reference design already has them off. To go back to
   simulation, **↩ Back to a bare module** unassigns every pin
   ([Simulation Mode](Simulation-Mode-and-the-Bare-Module#back-to-a-bare-module)).
5. Open **🔌 Wiring Table** on the Pin Matrix tab and wire from that chart:
   [[The wiring chart|Pin-Matrix-and-Wiring#the-wiring-chart]].

**Check:** the Pin Matrix's safety inspector shows no errors
([[Per-MCU validation|Pin-Matrix-and-Wiring#per-mcu-validation]]).

**If not:** move the flagged pins. Strapping pins are a warning, input-only pins used as
outputs and pins that do not exist are errors.

---

## The tool: test sensors and motors

Steps 4 to 7, and `acc` on the floor, each test one part of the robot with the **tool**, a command shell inside the
firmware. There is one firmware: at every boot the robot firmware (`base`) prints

```text
[boot] To open the test tool (sensor and motor tests), type tool and press Enter within 3 s. Otherwise the robot starts normally.
```

and waits those 3 s (`base_controller.tool_wait` in the config, in ms; 0 = no wait) before it
starts Micro-XRCE-DDS. The tool's tests run before the robot firmware checks its IMU, so a board
whose IMU is missing still reaches `i2c` and `sensors`, the tests that say why.

### Getting in

Don't try to catch 3 s by hand: the USB port appears only a moment after the board powers on, and
opening it can reset an ESP32. Let the cockpit do it.

**In the Web UI** (the easiest): open **Hardware Tests** (tab 6) and press **Enter tool**. The
cockpit restarts the board, catches its window, and the tab becomes the tool: buttons for each
test, a wheel picker, live readouts, the terminal, and a **STOP** that stops the motors
([[Hardware Tests|Web-UI-Layout#tab-6-hardware-tests-tab-hw-tests--the-tool-driven-from-the-page]]).
It works the same for a robot on USB and one on Wi-Fi. **Back to robot (base)** leaves.

**From a terminal**, `lino_tool.py` restarts the board, types `tool` in its window and opens a
terminal. Stop the robot stack first (**Bringup ⏹**): its MicroXRCEAgent holds the port. Then,
in the directory with your `docker-compose.yml`:

```bash
docker compose exec -it cockpit python3 /ws/scripts/lino_tool.py \
    --params /config/<robot>_config.yaml --port /dev/ttyACM0
```

- `--params` reads your robot's config: the board type, its serial speed and, for a Wi-Fi robot,
  its address and OTA password. Without it, name the board with `--env` (`esp32`, `esp32s3`,
  `pico`, `pico2`, `picow`, `pico2w`, `xrp`, `unoq`).
- `--port` is the board's serial port (the **MCU & Sim** tab, tab 1).
- You get the `tool>` prompt. Type commands; **Ctrl-]** leaves. Type `base` before you leave, or
  add `--base`, or the board stays in the tool until it is reset.
- Commands without a terminal: one `-c` each, `sleep N` waits between them:
  `... -c i2c -c "motor 1 25" -c "sleep 5" -c stop --base`.
- It restarts an ESP32 through its EN line, an RP2 board through BOOTSEL, and the Arduino UNO Q's
  MCU over SWD: on the UNO Q, run it on the board itself with `--port /dev/ttyHS1 --env unoq`.
- On every exit it sends `stop`: a wheel it started is never left turning.

**By hand**, with **Terminal on this computer's USB** on Hardware Tests (a board plugged into
the computer running the browser): it opens at your robot's serial speed; **Open port…**, reset
the board, and type `tool` and Enter as soon as the `[boot]` line appears.

**A Wi-Fi robot off the cable** ([below](#a-wi-fi-robot-leaves-the-cable)): `lino_tool.py
--params <robot>_config.yaml` with no `--port`. It sends `lino-tool` to the board's ping port; the
board answers with a one-time nonce, and only the answer `md5(password:nonce)` from the same
address within 10 s restarts it into the tool. The tool then listens on TCP 2323
(`telemetry.term_port`) and logs the client in the same way. The OTA password never crosses the
network, so a plain `nc` or `telnet` session cannot log in; `lino_tool.py` can. A board with no
OTA password refuses both (`lino-tool denied (no OTA password: use USB)`): its first USB flash
gives it one, on an ESP32 or ESP32-S3 robot (a serial robot, an RP2 board included, gets none).

### The commands

| Command | Run it at | What it does |
|---|---|---|
| `i2c [secs]` | step 4, whenever a chip goes missing | scans the I2C bus and names each chip; with `secs`, again every `secs` until stop |
| `sensors` | step 4, again after each sensor | IMU, magnetometer, battery, range and barometer, once a second, until stop |
| `enc` | step 5, setting CPR | each encoder's count, motors off: turn a wheel by hand |
| `ramp <wheel> [max]` | step 5, robot lifted | that wheel's power from 0 up by 1 % every 250 ms, forward then reverse: the % that first turns it each way (up to `max`, 40 % by default) |
| `motor <1-4\|all> <pct> [secs]` | step 5, naming each wheel | one wheel (or every wheel the robot has) at `pct` % power, minus = reverse; 120 s, or `secs` (`0` = until stop) |
| `motor` | — | the wheel the env names (`tm_only`), as scripts write it |
| `motors [pct]` | step 5, again after setting CPR | each wheel forward 8 s, then each in reverse, then done; a quarter of full power unless `pct` |
| `adc` | step 6 (classic ESP32 only) | DAC sweep into the battery ADC, stored lookup table |
| `acc [ms] [pct]` | on the floor, after the LiDAR and the speed check | the drivetrain test: every wheel, out and back (run phase `ms`, 300-1000; power capped at `pct`, 10-100) |
| `set <key> <value>` | any time; a test setting even while a command runs | a test setting (`tm_pct`, `tm_only`, `tm_secs`, `ta_ms`, `ta_pct`) until the next boot, `set <key>` clears it; any other key is saved into the board's env ([below](#set-saves-to-the-board)) |
| `get [key]` | any time | one setting, or every env value (passwords and Wi-Fi keys masked) |
| `status` | any time | what the board found, what is running, its wheels, its terminal |
| `base` | when done | restarts into the robot firmware (also `exit`, `reboot`) |

`set tm_pct 40` while `motor` runs changes its power at once. A test setting holds until you
clear it; a command's own argument (`motor 1 30 20`'s 20 s) holds for that command only.

**Short forms:** `m` motor, `mm` motors, `e` enc, `r` ramp, `i` i2c, `sn` sensors, `st` status,
`g` get, `h` help, `b` base; `s`, `x` or Esc stop. `acc` has none: it drives every wheel at up to
full power, so it is always typed in full. The answer quotes the line as you typed it
(`ok: m 1 30 (running)`).

### `set` saves to the board

`set` of any key other than the test settings writes it into the env the board boots from, on the
board itself: no esptool, picotool or OTA. The board reads the block back and checks it, and the
answer gives the env's checksum before and after (`saved, live now, envcrc 33E7B60C -> F39487BF`);
`get` shows the new value.

- **The inverts are live**: `set m1_inv 1` flips motor 1 at once and `set m1_enc_inv 1` its
  encoder (`m1`…`m4` are `motor1`…`motor4`), with no restart. Run `motor 1 25` again and the
  wheel turns the other way. `1` inverts, `0` does not, `-` removes the key.
- **Every other key** (pins, `motor_driver`, `pwm_freq`, …) is built into the drivetrain at boot,
  so the board saves it and restarts into the tool (`saved, restarting, …`); `lino_tool.py` logs
  back in by itself. `set <key> -` removes the key.
- Refused: a password or Wi-Fi key, a key the board's env does not have (a typo would be a key
  nothing reads; the inverts are the exception), and any save while a command runs (`stop` first).
- The cockpit's robot config still has the old value, and the next **Flash MCU** writes it back.
  When the wheel is right, set the same flag on tab 3 (`pins.motorN.invert`,
  `pins.encoderN.invert`) and **Save**.

### Stopping

`stop`, `s`, `x`, **Esc** or an **empty line** stops the running command at once: the motors go off
and the prompt comes back. Esc needs no Enter and drops anything half typed; an arrow key starts
with Esc too, so it stops a drive as well. Keep a finger on Esc. In the Web UI, **■ STOP MOTORS** (or Esc) does it; it
shows whenever a command runs, and closing the last page with the tab open stops a drive too. A Wi-Fi robot also stops on the `lino-stop` datagram,
which needs no password:

```bash
echo -n lino-stop | nc -u -w1 <robot-ip> 3233
docker compose exec cockpit python3 /ws/scripts/lino_tool.py --ip <robot-ip> --stop
```

A drive started on the Wi-Fi terminal stops when the terminal goes quiet for 3 s (2 s during
`acc`, which drives at up to full power), or goes away: `lino_tool.py` sends a keep-alive every
250 ms, so only a lost link stops it. A console that has
sent `lino_tool.py`'s keep-alives gets the same rule; a person typing in a terminal program sends
none, and is never stopped for not typing. The line names the command and says what stopped it,
`stopped: <command> (<reason>)`, for example `stopped: motor 1 40 3 (the terminal went quiet -- motors off)`:

| Reason in the brackets | Meaning |
|---|---|
| `you typed stop` | `stop`, `s`, `x`, Esc or an empty line |
| `lino-stop` | the datagram |
| `the terminal went away` | the Wi-Fi terminal that started the drive closed |
| `the terminal went quiet` | that terminal sent nothing for 3 s (2 s during `acc`) |
| `the console went quiet` | the console that sent keep-alives stopped (its ssh or USB died) |

` -- motors off` is added only after a command that drives. A second command while one runs is
refused with `busy: <command> is running -- 'stop' first`.

### Real parts only, and refusals

The tool runs on a real robot. It scans the bus once at boot and starts only the chips that
answer: never a simulated IMU or magnetometer, and the simulated battery and barometer stay off.
A part that is not fitted reads `none`: `ACC none (no IMU)`, `MAG none (no magnetometer)`,
`BAT: none (no battery sense)`, `RANGE: none`. A board whose env names no I2C bus is not scanned
at all (its default pins may be a motor's). A command that tests a simulated part is refused,
and the tool stays at its prompt:

```text
[tool] 'motor' tests the wheels, and this robot's config simulates them -- the tool runs on real parts only. Turn the simulation off on the Sensors tab and press Flash MCU.
```

`motor`, `motors`, `ramp` and `acc` need real wheels, `adc` a real battery sense and a DAC pin that no motor
driver uses, `i2c` the robot's I2C bus (both pins, or a fixed bus such as the UNO Q's Qwiic).

### Leaving it

`base` (or **Back to robot** in the Web UI) restarts into the robot firmware, and so does a power
cycle or a reset: the board always boots the robot firmware, and the boot escape is the only way
into the tool. Entering it writes nothing to the env, and no env setting boots a test: an `app`
other than `base` prints one line and the robot firmware starts.

```text
[app] 'test_acc' is not an application: this firmware boots base; open the tool with the escape (type tool at boot)
```

An older firmware did boot a test whose name an older script had written into `app`, at every
power-on. **Back to robot** in the Web UI finds such a board by its boot banner and writes
`app=base` (the env only, never a reflash).

Programs read one tagged line a second instead of the text: `[TOOL_JSON] {...}` (the command, the
wheel, power, RPM, encoder edges, battery; for `sensors`, the IMU, magnetometer, battery and
range). `sensors 10` sends that line ten times a second (1 to 20), so readings follow a robot turned
in your hands; the text stays at once a second.

**Every command is answered**, in words, as the first thing the board says about it: `ok` when
it took the command, `fail` and why when it did not; a command that keeps running answers again
when it ends: `done` when it did its work, `fail` and why when it ended without doing it (`acc` on
simulated wheels, a halt on a wheel turning against its encoder), `stopped` and why when you
stopped it.

```text
tool> motor 1 40 3
ok: motor 1 40 3 (running)
MOTOR 1 FWD  RPM    45.2  BAT 11.90 V  ENC A/B  m1 412/412  m2 0/0  m3 0/0  m4 0/0
done: motor 1 40 3
tool> motor 3 40
fail: motor 3 40 -- this robot has 2 wheels: motor 1 or 2, or all
tool> sensors 10
ok: sensors 10 (running)
tool> stop
ok: stop (stopping)
stopped: sensors 10 (you typed stop)
tool> acc 500 30
ok: acc 500 30 (running)
fail: acc 500 30 -- the wheels are simulated (sim_wheel=1): nothing to measure
```

`status`, `get` and `help` answer `ok` after their output. The Web UI shows each answer in its
terminal and its status line, and `lino_tool.py` prints it and exits 3 when the board refused a
command. **No answer in 2 s** is said too: on firmware that answers, it means the link is in
trouble, and a drive command that went unanswered is stopped.

---

## The bring-up checklist

A real robot is brought up one checked step at a time, and the cockpit keeps the record. The
steps are the ones below (steps 4 to 8 and the floor checks), in this order, and each one asks
only about parts your robot really has: no magnetometer, no magnetometer check.

| # | Step | Where | Web UI: Hardware Tests, **Real-robot bring-up** | Command line | Passes when |
|---|---|---|---|---|---|
| 1 | Sensors | robot in your hands | **① Hold still**, then **② Turn and shake**: a live table (accelerometer, gyro, magnetometer, roll/pitch/yaw, each axis's span) and a 10 s plot | `robot_bringup.py sensors` | gravity reads 8.8 to 10.8 m/s² at rest, and every real IMU and magnetometer changes as the robot moves |
| 2 | Battery | a multimeter on the pack | **Read the board**, type the meter's reading, **Compare**; an ADC divider gets a new R1 (**Save**) | `robot_bringup.py battery --measured 11.62` | an ADC divider within 2 % of the meter; a current monitor within 1 V (behind an input diode it reads about 0.6 V low); and the reading lies inside the config's `pins.battery` `min_v`..`max_v` (a range for fewer cells than the pack fails) |
| 3 | Motors | wheels lifted | per wheel **Spin forward**, then say which way it turned; the invert flags it needs are offered (**Save**), or set them yourself with the boxes | `robot_bringup.py motors` | every wheel turns forward on a forward command and its encoder counts up |
| 4 | Wheel speed | wheels lifted, a laser tachometer | per wheel **Run** at full power, type the tachometer's RPM (the wheel keeps running until you have), **Compute**: `counts_per_rev` and `max_rpm` (**Save**); or count turns by hand | `robot_bringup.py rpm` / `cpr-turns` | the encoder's RPM agrees with the tachometer within 2 %; a new `max_rpm` is the measurement itself, not a failure; every wheel asked about is measured (a wheel that does not turn fails the step) |
| 5 | LiDAR | the LiDAR on battery power; nothing moves | **Check the LiDAR** (starts bringup, and the agent, if they are not running, and stops what it started afterwards) | `robot_bringup.py lidar` | the scan keeps 80 % of the model's rate in its worst 5 s (the motion guard's floor), with returns in 75 % of the circle |
| 6 | Speeds | on the floor, the robot's radius + 0.45 m clear | **Speed check** | `robot_bringup.py speed` | the LiDAR's speeds agree with the wheels' within 5 %, none of them is negative, and the gyro's turn rate agrees with the LiDAR's within 10 % (each move is stopped by the LiDAR) |
| 7 | `test_acc` | on the floor, 1.0 m clear (more for a fast robot); Wi-Fi (the tool's terminal) or serial (on the board's port, the agent paused) | **Run test_acc** (tick the box to keep the gains) | `robot_bringup.py acc [--write]` | `test_acc` finished and the robot is back where it started, by the LiDAR |

**The Speeds step passes within 5 %**, while `speed_check.py`'s own verdicts call a ratio "fine"
only within 3 %: between the two the step passes and the check still prints the change that would
match. Apply it if you want the closer figure.

**Each step closes the tool session it opened.** A step that reads the board through the tool
(the battery's **Read the board**, the motors, the wheel speeds, the sensors) opens it and lets it
go once its verdict is in, on success or on error, so the board is back on Micro-XRCE-DDS for the next
step and the 1-Click; a step abandoned half-way lets the tool go after three idle minutes. A tool
session you opened yourself (**Enter tool**) is never closed by a step.

**The LiDAR check starts the robot itself.** It needs the running stack (a LiDAR whose scan comes
through the board has no other way), and nothing moves in it, so with bringup stopped it starts
bringup the way the 1-Click does (behind the same config and board checks as the Bringup button),
waits for the robot to publish, runs, and stops what it started, bringup and an agent it had to
start, when the run ends or fails. A bringup that was already running is left up. When it cannot
start (auto-bringup off in Settings) the step says so, with a button to the Bringup tab. The
**Speed check** and `test_acc` drive the robot, so they never start bringup themselves: they say
what to start. None of these runs while the tool holds the board.

**`test_acc` runs in the tool.** The step enters it by the boot escape, as **Enter tool** does
(on Wi-Fi with `lino-tool` and the tool's terminal, so the board needs its OTA password), sends
`acc`, reads the results on that link, and always leaves with `stop` and `base`.

**Saving a calibration** writes the value into your robot's config (the file before it is kept in
`state/bringup/`) and then the board's env (4 KB, no reflash): the tool closes for the write, and
you run the step again to confirm. Nothing on the command line is written until you answer yes.

**The 1-Click waits for steps 1 to 5.** On a robot with real wheels the 1-Click refuses to move it
until they have passed (`[BRINGUP REQUIRED]`, with the missing steps); a pass whose values have
changed since (a new `counts_per_rev`, a different LiDAR) counts as not done. Steps 6 and 7 are
then the 1-Click's own business too: **Measure the drivetrain first (test_acc)** in its options,
and the goal for your room in **Goal X / Goal Y**. **Run without a complete bring-up** (or
`--skip-bringup-check`) overrides the hold, at your own risk.

**Try it with no board.** A cockpit started with `COCKPIT_TOOL_SIM_WALK=1` runs the Sim MCU's
tool in its walkthrough mode: its wheel model turns and counts, its IMU and magnetometer read a
robot standing still, so every panel and every tool command can be tried before a board is
wired (the Sensors step fails there, honestly: nobody can turn a Sim MCU). On the command line the
same is `lino_tool.py --sim --walk --params <config> -c "motor 1 40 3"` and `robot_bringup.py
--sim --walk motors`. It exists on the Sim MCU only; a real board's tool always uses real parts.

`python3 scripts/robot_bringup.py status` prints the checklist (run it in the cockpit container:
`docker compose exec -it cockpit python3 /ws/scripts/robot_bringup.py status`); a step done in the
Web UI shows there, and the other way round. `robot_bringup.py mark <step> skip` records a step you
decided to skip, with your reason in `--summary`.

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
1. In the [tool](#the-tool-test-sensors-and-motors), run **`i2c`** (on **Hardware Tests**,
   **Scan I2C**). It needs the robot's I2C bus: SDA and SCL on the Pin Matrix, or a reference
   design that brings them (the UNO Q names its fixed Qwiic bus). Without them it is refused, because
   it would scan a bus nobody wired. It prints the pins it scanned
   (`Scanning I2C bus (SDA:…, SCL:…, from the env)...`), one `[0x68] Device ACK received` line
   per address that answered, and an *Identified Hardware Matrix* naming each chip. The
   **Scan I2C bus** card on the Sensors tab runs the same probe.
2. Run **`sensors`** (**Sensors** on Hardware Tests). It shows what the boot scan found
   (`[+] IMU initialized successfully.`, again every 5 s), then once a second a line such as

   ```text
   ACC [m/s^2] X: 0.12 Y:-0.08 Z: 9.79 | GYR [rad/s] X: 0.00 Y: 0.00 Z: 0.00 | MAG [uT] X:21.40 Y:-3.10 Z:-38.20
     BAT:  0.00V | RANGE:  0.00m
   ```

   (a chip that fuses on its own, a BNO085 with **Magnetometer** `NONE`, shows `RPY [deg]` in
   place of `MAG`; its yaw is the chip's game rotation vector. With `mag: BNO085` it shows `MAG`
   like any other: the board's AHRS does that fusing, and it does not run in the tool). With no IMU the line says `ACC none (no IMU)`, and with no battery sense
   `BAT: none (no battery sense)`: zeros would read as a broken part.

The firmware finds the IMU and magnetometer by probing the bus, so the chip names in the config
are only a fallback: [[the bus wins|Sensors-and-Maps#supported-sensors]]. With **AUTO**, nothing
on the bus means no IMU and no magnetometer: the robot runs on its wheels, and nothing is
simulated in their place.

**Check the orientation** with `sensors` running:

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
- Don't run the robot (Bringup) yet. On a real robot the robot firmware treats a configured IMU
  that does not answer as fatal (the LED flashes **3 times** in a loop; 4 times: the
  magnetometer), so a robot without one must say **NONE** (above). Typing `tool` at boot is fine:
  the window comes before that check. The rest of the robot isn't wired yet either: it comes in
  step 9.

---

## Step 5: Motors and encoders

> [!WARNING]
> **Lift the robot so the wheels spin freely.** `motors` drives each motor at a quarter of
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

### Power the motors and encoders

Three rules, each of which has cost a board:

- **Never feed motor power from a regulator.** The motor driver's supply comes straight from the
  pack (through the switch and a fuse), not through a buck converter or an LDO. A motor starting,
  stalling or reversing draws more current than a regulator gives, and its spikes reset or damage
  everything else on that rail.
- **Feed the encoders 3.3 V, not 5 V.** A Hall encoder's outputs swing to its own supply, and most
  boards here are not 5 V tolerant: the Pico, the Pico 2 and the ESP32 take no more than 3.3 V on
  any pin. An encoder that needs 5 V needs a level shifter on each output. Some boards do take
  5 V on their pins (the UNO Q's STM32 on its digital pins, though never on A0/A1, and not on
  A2–A5 while they are analog inputs; the old 5 V Arduinos), but 3.3 V encoders work on every
  board, so wire them that way anyway.
- **Give the encoders a 3.3 V LDO of their own,** fed from the 5 V logic rail, with its ground
  joined to the board's. Not the microcontroller's 3.3 V pin and not the robot computer's: the
  encoder cables run beside the motor wires and carry their noise straight back into whatever
  supplies them.

### Wire one side at a time

Wire the motor driver and `motor1` with `encoder1` first; when that wheel tests correctly, add
the next. Check your motor's 6-pin encoder header against its datasheet (the pin order differs
between makers). Power the encoders and motors as in
[[Power the motors and encoders|Building-a-Real-Robot#power-the-motors-and-encoders]].

> [!TIP]
> **Test every motor and its encoder before you mount it.** Connect each motor and its encoder to
> the board on the bench and run the [tool](#the-tool-test-sensors-and-motors): `motor 1 25`, then
> `motor 1 -25`. In `ENC A/B`, **both A and B must change**; under `enc`, the count must go up one
> way and down the other. A dead channel B in a motor or its cable has been found only after a
> 4-wheel mecanum robot was assembled. Swapping a motor is easy on the bench and hard once it is
> mounted.

### Test

Lift the robot so its wheels turn freely.

**Name each wheel first.** In the [tool](#the-tool-test-sensors-and-motors), `motor 1 25` spins
motor 1 forward at 25 % for 120 s (`motor 1 25 10`: 10 s; `0`: until stop); an empty line stops
it. A minus power runs it in reverse. Once a second it prints

```text
MOTOR 1 FWD  RPM    45.2  BAT 11.90 V  ENC A/B  m1 412/412  m2 0/0  m3 0/0  m4 0/0
```

- The wheel that turns is the one named (`MOTOR 1` = front-left), and it turns the way that would
  drive the robot **forward** under a plus power.
- `RPM` is positive under a plus power, negative under a minus one. About ±1 with the wheel still
  is noise.
- `BAT` is the pack under load: a pack that sags far is a thin lead or a tired pack.
- `ENC A/B` is how often each encoder line changed level in that second, every wheel's: **only the
  running wheel's pair moves**, and A and B about equal. A pair moving in another wheel's column is
  swapped encoders; one line at 0 is a dead channel (half the count).
- Nothing turns and the lines stay `0/0`: the wheel may need more than 25 %; try `set tm_pct 40`
  before rewiring.

`motor 3` on a 2WD is refused (`[tool] this robot has 2 wheels: motor 1 or 2, or all`); `motor all
25` drives every wheel the robot has, each wheel's RPM in one line.

**Then the whole drivetrain:** `motors` (**All motors** on **Hardware Tests**). Each motor in
turn runs forward for 8 seconds at a quarter of full PWM, the others
stopped; then each in reverse; then it is done. A 2WD base runs motors 1 and 2; a 4WD or mecanum
base runs all four. `motors 100` runs it at full power (the rated RPM check below).

**Check:** once a second it prints the four encoder readings, in motor order:

```text
MOTOR2 FWD RPM      0.0     72.8      0.0      0.0
ENC POLL 0/0 265/265 0/0 0/0  levels 11 10 10 01
MOTOR2 FWD RPM      0.0     73.6      0.0      0.0
ENC POLL 0/0 273/273 0/0 0/0  levels 11 01 10 01
MOTOR2 SPEED   0.39 m/s STOP  0.010 m
```

`ENC POLL` reads each encoder's A and B lines directly, every 100 µs, and gives how often each
changed level in that second (motor 1 A/B, motor 2 A/B, ...), then the levels (`--` for a line
that is not wired). It does not go
through the encoder counter, so it tells two faults apart: **lines that change while the RPM
stays 0** is the counting; **lines that never change while the wheel turns** is the encoder's
wiring or its supply. Only the running motor's pair should change.

- The wheel that turns is the one named (`MOTOR1` = front-left), and it turns the way that
  would drive the robot **forward** during `FWD`, backward during `REV`. Only that motor's column
  moves, **positive** in `FWD`, negative in `REV`.
- `DIR WRONG (motor or encoder inverted)` on a `motor` line: the wheel counts against the power
  it was given. Turn the wheel by hand under `enc`: if forward counts up, the motor is inverted
  (`pins.motorN.invert`); if it counts down, the encoder is. Try the fix live with
  `set mN_inv 1` or `set mN_enc_inv 1` ([`set` saves to the board](#set-saves-to-the-board)).
- `ENC POLL` samples each line about every 100 µs plus the reads in between, so it undercounts
  past roughly 4000 changes a second per line: measure at the default 25 %, not at 100 %.
- **The deadzone, per wheel:** `ramp 1` with the robot lifted raises wheel 1's power a percent at
  a time and prints `RAMP motor 1 FWD: turns at 9 %` and the same in reverse. A wheel that needs
  much more than the others has a tight gearbox or a weak driver channel.
- `SPEED` is that wheel's top linear speed; `STOP` is how far it coasts to a stop. `nan` in a
  `SPEED … STOP` line: that wheel never turned.
- At full power (`tm_pct=100`) the RPM is close to the motor's rated no-load RPM at your battery
  voltage; at the default quarter it is well below it. A reading 2×, 4× or 30× off what the
  tachometer shows means `counts_per_rev` is wrong (step 7).

> [!TIP]
> **Verify the RPM with a laser tachometer.** It is the recommended check. Stick a small
> reflective strip on the wheel, aim the tachometer at it while `motor` runs that wheel,
> and compare its reading with the `RPM` column. They should agree within a few percent. If
> they don't, `counts_per_rev` is wrong, and every speed and distance the robot reports is off
> by the same factor. The tachometer is also the right way to measure **Rated motor max RPM**
> (step 7): datasheet figures are for a nominal voltage and an unloaded motor, not your pack.

**Counts per revolution with `enc`.** `enc` keeps the motors off and prints each encoder's count
once a second (`ENC  m1 1234 (+120)  m2 0 (+0) …`). Turn the wheel **forward** by hand: its count
must rise (it falls: set that encoder's invert). Mark the wheel, turn it exactly ten times, and the
count's change divided by ten is the wheel's `counts_per_rev`. With a laser tachometer instead:
`counts_per_rev` = (A + B edges per second in `ENC A/B`) × 60 ÷ the wheel's RPM; measure it at
25 %, not full power (the polling undercounts above a few thousand edges a second).

> [!NOTE]
> **The count your board reports depends on its encoder hardware.** The ESP32 / ESP32-S3's PCNT
> counts half-quadrature (`attachHalfQuad`, 2 edges per cycle), while the Pico / Pico 2's PIO and
> the UNO Q's STM32 count full-quadrature (4 edges per cycle), so the same motor reports **half**
> the counts per revolution on an ESP32 / ESP32-S3 — the MC200's motor is ~887 on a Pico or a
> UNO Q and ~444 on an ESP32-S3 (120 rpm MC200 motor batches: ~473). The `enc` count above is
> what your board reports, so it needs no correction; only the datasheet formula (step 7) does.

**If not:**

| Symptom | Fix |
|---|---|
| The wheel turns backward in `FWD` | set that motor's **invert** (tab 3, `pins.motorN.invert: true`; in the tool `set mN_inv 1`, live) or swap its two motor leads |
| The wheel turns forward but its RPM is negative | set that **encoder's** invert (`pins.encoderN.invert: true`; in the tool `set mN_enc_inv 1`, live) or swap its A/B pins |
| A different wheel turns | the motor pins are on the wrong channel: fix the Pin Matrix or the wires |
| The RPM appears in another motor's column | the encoders are swapped between wheels |
| The column stays at 0 | encoder power, ground or pins |
| The wheel turns one way only, or invert changes nothing | a missing ground between the microcontroller and the motor driver |
| `[tool] 'motor' tests the wheels, and this robot's config simulates them …` | a simulation toggle is still on in your robot's config (step 3) |

Each change is an env write, not a rebuild: change the setting (it is saved as you go), press
**Flash MCU** (it writes the env with the image), and enter the tool again. The board reboots into `base` after an env
write; on a Wi-Fi robot that is the over-the-air write, then `lino_tool.py` again.

---

## Step 6: Battery sense

**Do:** wire the divider to an ADC pin (or fit an INA219 on the I2C bus). On the **Sensors** tab's
Battery section pick the **Battery Monitoring Mode** (ADC divider or INA219) and, for a divider,
enter R1 and R2; set the **Battery ADC Pin** on **Pin Matrix**; save. `sensors` now prints a real `BAT:` voltage.
Which pack, and how to wire it: [[Choosing a Battery|Choosing-a-Battery]].

On a **classic ESP32**, calibrate the ADC: jumper the DAC pin to the battery-sense pin and run
**`adc`** in the tool (**ADC sweep** on Hardware Tests, or **Run Hardware Calibration** in the ESP32 ADC
Calibration Studio). It sweeps the DAC, stores a lookup table in its own flash partition and
prints an `[ADC_JSON]` curve that the cockpit draws. Remove the jumper afterwards. The full
procedure: [[ADC Calibration (ESP32)|ADC-Calibration-ESP32]].

**Check:** `BAT:` agrees with a multimeter on the pack.

**If not:** recheck R1 / R2 and the pin. `adc` exists only on boards with a DAC (the classic
ESP32); on another board the panel shows no **ADC sweep** and says why, and `adc` typed is an
unknown command. It is
refused if the config still simulates the battery (step 3), or if the DAC or battery pin is a motor
driver's pin.

---

## Step 7: Assemble the chassis and measure it

Mount everything as it will run. Mount the boards on standoffs, add 220–470 µF capacitors on the
power lines close to the motor drivers, and keep the magnetometer away from the motors and
battery.

**Measure and enter** on the **Base** tab (tab 2), then save (the angular scale has no field
there: set it in **Config Studio**):

| Field (config key) | What to measure |
|---|---|
| Wheel diameter (`kinematics.wheel_diameter`) | the tyre's outside diameter, metres |
| Track width (`kinematics.lr_wheels_distance`) | centre to centre of the left and right wheels |
| Wheelbase (`kinematics.fr_wheels_distance`) | centre to centre of the front and rear axles (4WD and mecanum only) |
| Rated motor max RPM (`kinematics.max_rpm`) | the motor's no-load RPM at its operating voltage: measure it with a laser tachometer while `motor` runs that wheel |
| Encoder CPR (`kinematics.counts_per_rev`) | counts per **wheel** revolution: encoder PPR × 4 (quadrature) × gear ratio — × 2 instead of × 4 on the ESP32 / ESP32-S3, whose PCNT counts half-quadrature (step 5). Or give `encoder_ppr` and `gear_ratio` and the cockpit multiplies |
| Operating / max power voltage | the voltage the RPM is rated at, and what your pack actually delivers (the top speed is scaled by their ratio) |
| Total robot mass, body and sensor placement | weigh the robot; measure the LiDAR and IMU positions from the axle midpoint |
| Angular scale (`kinematics.angular_scale`) | tracks and skid-steer wheels scrub in a turn, so the body turns less than the wheels say. Turn the robot in place, compare the turn with the LiDAR or a mark on the floor, and enter wheels' turn ÷ body's turn (a tracked robot measured 1.24). A 2wd on tracks is a differential base and takes it too; wheels that do not scrub leave it at 1.0 |

Run `motors` again: with the right CPR, `SPEED` matches the wheel's real top speed.

The loaded robot's real limits are measured on the floor last, after the LiDAR (step 8) and the
speed check: [Find the real limits](#find-the-real-limits-acc).

On a **mecanum** base, the four wheels' orientation is part of the assembly: mount them so their
top rollers form the X pattern before anything else — see
[Mecanum X-Pattern Wheel Setup](#mecanum-x-pattern-wheel-setup) below.

---

## Mecanum X-Pattern Wheel Setup

Mecanum wheels carry free-spinning rollers mounted at 45 degrees to the wheel axis. The four
wheels must be mounted so their **top rollers form an X pattern** when seen from above: the two
wheels on each diagonal (FL+RR and FR+RL) carry the same roller tilt, and the two diagonals tilt
opposite to each other, crossing at the centre of the chassis. This is the pattern the linorobot2
mecanum kinematics assume, with the [wheel order](#the-wheel-order) of step 5: **MOTOR1 = front-left
(FL), MOTOR2 = front-right (FR), MOTOR3 = rear-left (RL), MOTOR4 = rear-right (RR)**.

The `\` and `/` below are each wheel's top rollers seen from above: FL and RR tilt `\`,
FR and RL tilt `/`.

```
                  --------------- FRONT ---------------

   MOTOR1 (FL)                              MOTOR2 (FR)
   rollers  \                               rollers  /
  +--------------+                        +--------------+
  |    \  \  \   |                        |   /  /  /    |
  +--------------+                        +--------------+
          \                                        /
           \                                      /
            \     the top rollers form an X      /
             \    diagonals: FL+RR and FR+RL     /
  +--------------+                        +--------------+
  |    /  /  /   |                        |   \  \  \    |
  +--------------+                        +--------------+
          /                                        \
         /                                          \
   rollers  /                              rollers  \
   MOTOR3 (RL)                             MOTOR4 (RR)

                  --------------- BACK ---------------
```

Mecanum wheels are sold in left-hand and right-hand pairs. In the MC200 kit the pair for the left
side mounts on FL and RL, and the pair for the right side on FR and RR. If a wheel's rollers tilt
the wrong way for its corner, the pattern is broken even though every wheel "looks right" on its
own.

### Wheel spin table

Expected wheel directions for each motion, from the linorobot2 mecanum kinematics
(`kinematics.cpp`). `+` = the wheel spins forward, `-` = backward, as seen with the motor mounted
for forward drive:

| Motion | MOTOR1 (FL) | MOTOR2 (FR) | MOTOR3 (RL) | MOTOR4 (RR) |
|---|---|---|---|---|
| forward | + | + | + | + |
| backward | - | - | - | - |
| strafe left | - | + | + | - |
| strafe right | + | - | - | + |
| rotate CCW (left) | - | + | - | + |
| rotate CW (right) | + | - | + | - |

Note the diagonal symmetry: for a rotation the two wheels of each diagonal spin the same way, and
the two diagonals spin opposite to each other. That is exactly why the rollers must form an X:
each wheel's rollers can only slip sideways along their own tilt, and the X tilt is what lets all
four wheel forces add up into a pure rotation.

### Verify the pattern on the bench

1. **Elevate the robot** so the wheels spin freely, and run the
   [tool](#the-tool-test-sensors-and-motors): `motor 1 25`, then `motor 2 25`, `motor 3 25`,
   `motor 4 25` (or **Spin forward** per wheel in the bring-up checklist, step 3). Each wheel must
   turn the way that would drive the robot **forward** under a plus power — the same convention
   step 5 tests; a wheel that turns backward gets its invert flag, not a re-mount
   ([below](#troubleshooting-the-o-pattern-mistake-rotation-fails)).
2. **On the floor**, with space around it, drive with the [Teleop](#step-9-first-bringup-and-teleop)
   gamepad: forward, strafe left, then rotate CCW, and compare each wheel against the spin table.
   A mecanum base that will not rotate in place — the chassis squats, rocks or lifts while the
   wheels slip — has the wrong pattern, not the wrong wiring.
3. The [speed check](#check-the-speeds-against-the-lidar) adds strafe steps on a mecanum base
   (`kinematics.base_type: mecanum`); a low STRAFE verdict is roller slip or a broken X pattern.

### Troubleshooting: the O-pattern mistake (rotation fails)

The most common mecanum mounting mistake is the **O pattern**: all four wheels mounted so their
rollers circle the same way when seen from above, instead of forming an X. It happens when a
left-hand wheel is mounted on a right-hand corner (or vice versa), so two diagonal wheels end up
tilted the wrong way.

Symptoms of the O pattern:

- The robot drives forward and backward, and often strafes, but **fails to rotate in place**: the
  wheels fight each other, the chassis squats, rocks or lifts, and the wheels slip instead of
  spinning.
- Rotation commands produce no yaw, or an erratic lurch, while straight-line motion looks normal.

Fix:

1. Look from above and check each wheel's top-roller tilt against the X-pattern diagram above.
   FL must match RR, and FR must match RL.
2. Re-mount the wrongly tilted wheel(s): swap in the correct left-hand/right-hand wheel for that
   corner (or flip the wheel to its mirrored mount if your wheels allow it) so the rollers form an
   X again.
3. Re-test forward, strafe left and rotate CCW against the spin table.

If the rollers physically form a correct X but a motion goes the wrong way (eg the robot strafes
right when you command left, or rotates CW when you command CCW), the mounting is not the problem:
check the per-wheel `pins.motorN.invert` and `pins.encoderN.invert` flags on tab 3 (in the tool,
live: `set mN_inv 1` / `set mN_enc_inv 1`) and re-run `motor` with the robot elevated
([step 5, If not](#step-5-motors-and-encoders)). Do not re-mount correctly placed wheels to fix a
sign problem.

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
**🔧 Real**: your pins make it a real robot, and 1-Click and Bringup run it in Real mode. Leave the tool (**Back to robot** on Hardware Tests) and write the env from your saved config
(**Flash MCU** on Hardware Tests, Firmware image). Start the stack on the **Bringup** tab (tab 8), then drive slowly with the virtual gamepad on
**Teleop** (tab 9), with the Map Viewer connected.

**Check:**
- The health check shows `/odom/unfiltered` and `/imu/data` near 50 Hz (a robot without an IMU
  has no `/imu/data`, and its row says so), `/scan` near 10 Hz, and
  the `odom → base_link → laser` TF chain complete.
- Push the stick **forward**: the robot drives forward and its pose in the Map Viewer moves the
  same way. Turn **left**: the robot turns counter-clockwise and the drawn pose agrees.
- The scan stays still against the room while the robot turns in place.

`drive_suite.py` checks the same thing by numbers: eight manoeuvres, each compared in sign and
magnitude with the odometry. On a real robot pass `--real` (there is no simulated room to steer
around), and on a **Lyrical** stack the message type, which subscribes `TwistStamped` only:

```bash
docker compose exec -it cockpit python3 /ws/scripts/drive_suite.py \
    --config /config/<robot>_config.yaml --real geometry_msgs/msg/TwistStamped
```

Give it a few metres of clear floor (see
[[Proving the base actually moves|The-One-Click-Pipeline#proving-the-base-actually-moves]]).

**If not:** a robot that drives backward or spins when told to go straight has a motor or encoder
invert wrong (back to step 5). A scan that rotates while the robot turns in place points to the
LiDAR Yaw or the IMU orientation (steps 8 and 4). A health check with red rows:
[[red rows|Troubleshooting#the-bringup-health-card-shows-red-rows-on-a-robot-that-is-clearly-publishing]].

---

## Check the speeds against the LiDAR

Do this once the robot drives under teleop (step 9) and before any Nav2 goal (step 11), and again
after you change a wheel, a track, a tyre, a motor, a driver or the kinematics in the config.

**Why.** Odometry is the wheels' account: it counts what they turned, not what the floor gave
back. A tyre a millimetre smaller than the config says, a track that scrubs sideways in a turn, a
mecanum roller that slips: the wheels report the same speed either way, so odometry is wrong and
nothing says so. Nav2 then overshoots its goals, or reaches the spot and never finishes the final
turn. The room does not slip. `speed_check.py` drives a few short, mirrored steps and compares three
accounts of each: what was **commanded**, what the **wheels** said (`odom/unfiltered`) and what the
**LiDAR** saw, by matching every scan against the room.

**Do:**
1. Put the robot on the floor with **its radius + 0.45 m clear all round** (it refuses to move otherwise) and
   its full load on.
2. Start the robot on the **Bringup** tab (tab 8) alone: no SLAM, no Nav2. Leave the **Teleop**
   gamepad alone; anything else publishing `/cmd_vel` makes it refuse.
3. In the directory with your `docker-compose.yml`:

```bash
docker compose exec -it cockpit python3 /ws/scripts/speed_check.py \
    --params /config/<robot>_config.yaml
```

**What moves** (about 30 s, never more than ~0.4 m from where it starts, and back): forward then
back at 0.10 and 0.20 m/s, a spin left then right at 0.5 and 1.0 rad/s, and on a mecanum base
(`kinematics.base_type: mecanum`) left then right at 0.10 and 0.20 m/s. Each step lasts 2 s and is
followed by its mirror image. The wheels stop on every exit; if the program dies, the firmware's
`cmd_vel` timeout stops them. `--strafe` / `--no-strafe` override the sideways steps, `--need`
the clearance.

**It reports as it goes**: when it waits for data, as each step starts, and how far the scan
matching afterwards has got (every 50 scans; a minute on a small robot computer). The
**Speed check** on Hardware Tests streams the same lines into the console while it runs.

**Read it.** One row per step, then one verdict per motion:

```text
step               cmd     odom    LiDAR    gyro   LiDAR/odom  LiDAR/cmd  battery V (min)
lin +0.20 m/s    +0.200  +0.201  +0.186     nan    0.925      0.930    11.21 (11.05)
ang +1.00 rad/s  +1.000  +0.998  +0.840  +0.846    0.842      0.840    11.20 (10.98)
...
LINEAR  LiDAR/odom 0.925: the wheels over-read the floor by 7.5% -- set kinematics.wheel_diameter 0.1000 -> 0.0925
ANGULAR LiDAR/odom 0.842 (0.910 once wheel_diameter is right): the body turns 91% of what the wheels say -- set kinematics.angular_scale 1.000 -> 1.099
```

- **odom vs cmd** says whether the speed loop follows the command; **LiDAR vs odom** says whether
  the wheels tell the truth. The verdicts use LiDAR/odom.
- **Within 3 %** (0.97 to 1.03) is fine: change nothing. That is about what the LiDAR resolves in
  2 s. The bring-up checklist's Speeds step is looser: it passes within 5 %.
- **LINEAR** sets `kinematics.wheel_diameter`. It also scales every turn and strafe odometry
  reports, so the other two verdicts are judged after it ("once wheel_diameter is right").
- **ANGULAR** on a 2wd, 4wd or skid-steer base sets `kinematics.angular_scale` (tracks and
  four-wheel skid bases scrub in a turn; a tracked TS100 needed about 1.24). **A mecanum base has
  no angular scale:** it turns on (`lr_wheels_distance` + `fr_wheels_distance`) / 2, so measure
  those two again; what a tape measure does not explain is roller slip.
- **STRAFE** (mecanum) has no config key: sideways odometry comes from the wheel diameter alone.
  A low ratio is roller slip: check the rollers turn freely and the wheels are mounted in the
  right [X pattern](#mecanum-x-pattern-wheel-setup).
- **GYRO** appears only when the IMU's turn rate disagrees with the room: the IMU, not the wheels.

Change the config, write the env (**Flash MCU** on Hardware Tests: an env write, not a rebuild) and
run it again until every verdict says fine.

---

## Find the real limits: `acc`

Run this last of the floor checks, in the checklist's order: the LiDAR (step 8), then the
[speed check](#check-the-speeds-against-the-lidar), then `acc`. `motors` measures free-spinning
wheels. **`acc`** measures the loaded robot on the floor. **Give it 1.0 m clear all round**, more
for a fast robot (its radius plus one full-power second at top speed): the checklist's `test_acc`
step and the 1-Click work that out, check it by the LiDAR and refuse with less. The
firmware's own line below says 2 m; give it that where you can. Put it on the ground with its full
load, and run `acc` in the
[tool](#the-tool-test-sensors-and-motors) (**Accel profile** on Hardware Tests). On a Wi-Fi
robot, test `lino_tool.py --params …` on the bench while it is still on the cable, then unplug.

It says what it will do and waits 3 s, so you can stop it before anything moves:

```text
acc: every wheel at up to 100 % power for about 84 s, out and back -- keep 2 m clear. 'stop' (or an empty line) stops it. Starting in 3 s.
```

`acc 1000 50` caps every step and run at 50 % power: a first floor run on a fast robot. Typed,
`acc` defaults to 100 %; the **Accel profile** button sends its **power cap %** field, 50 unless
you change it. It takes
about 35 s plus 48 run phases (12 runs of 4: out, coast, back, coast): 84 s at 1000 ms, 55 s at
`acc 400`. A mecanum base adds a strafe run of 4 more phases, 52 in all: 88 s at 1000 ms.

It first identifies each wheel (`IDENT deadzone …`, `IDENT plant …`, `IDENT loop …` lines: the
smallest PWM that turns it, its step response, and whether the PID settles). A wheel that turns
against its encoder stops it before the closed loop (`IDENT plant wheel=2 SIGN WRONG: driven
forward, its encoder reads -45.0 rpm`), and a wheel that runs flat out the wrong way in the closed
loop stops it too (`IDENT loop wheel=2 RUNAWAY`): fix that wheel's invert (step 5) and run it again. Every step drives
**all the wheels together, out and then back**, so the robot stays near where it started. Then it
drives forward and back for one second each at full, half and quarter power, and spins
counter-clockwise and clockwise at half that power. The gains, wheel size and drivetrain come
from the env, so the numbers describe this robot, not the image. A robot that would cover too much
floor in a second takes a shorter run: `acc 500` (300-1000 ms, 1000 by default; `set ta_ms 500`
does the same) shortens each run phase and the identification step with it, and the `IDENT gains` line prints the step length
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
of turning. `IMU ACC` is the IMU chip's own X axis: on a rotated mount (`geometry.imu` set rather
than the board remounted) it is the wrong axis. On a mecanum base `acc` adds a strafe run at half power, left
then right, printed after the straight runs as `MAX PWM strafe` and its own `MAX VEL` block: its
`y` column is the robot's sideways speed. Save the serial output to a file and feed it to the
drivetrain report, which turns it
into Nav2 velocity and acceleration limits and PID gains:

```bash
docker compose exec -it cockpit python3 /ws/scripts/drivetrain_report.py \
    --params /config/<robot>_config.yaml --from-test-acc /config/test_acc.log --write
```

(save the log in the config directory, which the container sees as `/config`).

`--write` writes the derived limits back into the config and records the measurement under
`kinematics.step_response`. The values are edited where they stand, so the file's comments stay. A measured robot's Nav2 speed limits follow the speed it actually
reached.

**Stopping it.** An empty line in the terminal stops it at once; keep a finger on Enter. A Wi-Fi
robot also stops on `lino-stop` ([Stopping](#stopping)): `echo -n lino-stop | nc -u -w1 <robot-ip>
3233`. Either way the motors go off and the tool is back at its prompt.
The motors are also held off from the first line of the firmware's startup, so a robot never drives
while it boots.

**From the 1-Click.** `--test-acc` runs all of this on the floor for you, between the first map and
the goals: it finds a clear metre all round, runs `test_acc`, drives back to where it started by the
LiDAR, and finishes the run on the derived gains and limits. The tool runs instead of the base
firmware, so no odometry is published while it runs: the 1-Click pauses SLAM's new measurements
meanwhile, and once the robot is back sets the EKF to the pose it had before, so the next goal
starts from where the robot really is. See
[[the six stages|The-One-Click-Pipeline#the-six-stages]]. Without a log, the same report (and the **Base** tab's physics HUD)
estimates the limits from the drivetrain model. `--test-acc` runs on a Wi-Fi or a serial robot
and on the Sim MCU, mapping with SLAM (not `--map`); anywhere else the run reports it skipped. `test_acc` is
refused if the config still simulates the wheels (step 3).

---

## A Wi-Fi robot leaves the cable

Only an ESP32 or ESP32-S3 robot carries Micro-XRCE-DDS over Wi-Fi (`transport: udp4`), and such a robot
is flashed over USB **once**. After that it is unplugged and mounted, and everything else runs over
Wi-Fi: the [tool](#the-tool-test-sensors-and-motors) (`lino_tool.py --params`), bringup, teleop, SLAM
and Nav2. It is found by the name you pick it by, never by a port. An RP2 board — a Pico W or
Pico 2 W included — keeps its Micro-XRCE-DDS on USB serial: its radio rides an SPI/PIO link that cannot
carry the 50 Hz loop, so `udp4` is ESP32-only, and the W boards' Wi-Fi carries syslog and OTA, not
the transport.

**Before the first flash, enter the Wi-Fi keys** (the **Secrets** tool tab: the network and its
password). That flash is what gives the board its network, so the 1-Click refuses a Wi-Fi robot that
has none (`[NO WI-FI KEYS]`), and nothing is written.

**At the first USB flash** the cockpit:
- gives the robot its own **OTA password** (generated if it has none, kept with your config's secrets,
  never shown) and writes it into the board's env. The same password guards the tool's network
  entry;
- hears the board name itself over the cable (its `uid`) and records which robot it is;
- waits for the board's first boot on Wi-Fi and records its **IP address**.

The **MCU & Sim** tab (tab 1) shows both names of the robot on the network:
- **Network Name** is the robot's mDNS name (`<name>.local`). Blank means the robot's name, made
  DNS-safe (`yb_eet01` → `yb-eet01`).
- **Robot IP Address** is the address detected at that first boot, kept current by the board's
  answers. Leave it to stay automatic, or edit it to pin one.

**Unplugged**, the cockpit asks for the board: first at its IP address, then at `<name>.local`, then
by a broadcast. The board answers with its banner (application, firmware build, `uid`); it also sends
that banner to the cockpit's syslog every minute. **🚀 Start 1-Click** and **Flash MCU** on **Hardware
Tests** then write the board **over the air**, with its OTA password, and **Enter tool** reaches its
tool over Wi-Fi. A full flash writes the **env block first**, then the application: the order is
deliberate, because a release firmware carries no Wi-Fi credentials, and an application written first
would reboot a board with a blank env straight off the network. A board whose running firmware cannot
take an env over the air (no `envota=1` in its banner) is **refused before anything is written** —
the one recovery is a single USB flash — and `--app-only` is the explicit opt-out, warned. Each
write is confirmed by the board itself after it reboots (the new `envcrc=`, then the new `git=` and
the surviving `envcrc=`), and a board that answers as another `uid` is never written. If the OTA
password changed since the board's last flash, `LINO_OTA_PASSWORD_OLD` carries the one the running
board still accepts, for the env write only; the application write after the reboot uses the new
env's password. The tool's output comes to the Hardware Tests terminal over its Wi-Fi link (and to
syslog as well), and a robot that does not answer stops the run with *not on USB and not heard on
Wi-Fi*, never quietly falling back to the simulated MCU.

> [!NOTE]
> An ESP32 on the old partition layout needs **one more USB flash**: it brings the partition layout
> that lets the env be written over the air. Until then a full flash refuses to write anything to
> it (`--app-only` still takes a new application over the air, warned).

---

## Step 10: Calibrate the magnetometer

Calibrate on the finished robot, with the battery, motors and wiring in their final places:
the hard-iron offset belongs to this chassis. Run the standard
`robot_calibration magnetometer_calibration`, put the three numbers into
`base_controller.imu_tuning.mag_bias` (Config Studio), save and re-deploy; it is an env write, not a
reflash. **⚡ Run Calibration** on the Sensors tab runs the bare node, without the relay or (on
Lyrical) `rotation_manual` that its two traps need, so follow the procedure by hand:
[[Calibrating the magnetometer|Heading-and-Magnetometer-Calibration#calibrating-the-magnetometer]].

**Check:** in a long mapping run the live scan stays aligned with the walls it mapped.

---

## Step 11: SLAM and Nav2 on the real robot

**Do:** on the **Operations** tab (tab 11) press **▶ Start 1-Click Pipeline**. There is no mode
to pick: the robot's config decides it, on the command line too. A bare module runs simulated; a robot built from a design,
or with any pin assigned, runs real. The header badge shows which (**🔧 Real** here).
The real space replaces the simulated world. Start in a small room with a clear floor and stay
next to the robot. Before anything drives it, the run checks the LiDAR's whole circle for
0.40 m of room (more for a robot of radius over 0.25 m) and inches the robot slowly clear if it is short (`[4.8/6] [CLEARANCE]`). You can also run SLAM and Navigation by hand on **SLAM & Nav** (tab 10) and
save the map there. What each stage checks: [[The six stages|The-One-Click-Pipeline#the-six-stages]].

**Check:** the topic gate passes, SLAM publishes a map, the robot explores and returns, and the
map is saved under `maps/`. To reuse it: [[Navigating on a saved map|Sensors-and-Maps#navigating-on-a-saved-map]].

**If not:** see the Nav2 and SLAM entries in [[Troubleshooting|Troubleshooting]], for example
[[Nav2 fails a goal leg|Troubleshooting#nav2-fails-a-goal-leg-or-the-run-ends-goal-not-reached]]
and [[the scan at an angle to the walls|Troubleshooting#the-map-view-draws-the-live-scan-at-an-angle-to-the-walls-it-just-mapped]].

---

## Step 12: When you are stuck

### The tool

Every test is a command of the [tool](#the-tool-test-sensors-and-motors): how to get in, the
commands, stopping, and leaving it.

### Where to look

- Search [[Troubleshooting|Troubleshooting]] for the exact message.
- Every tab, field and button: [[Web UI Layout|Web-UI-Layout]].
- Pins, drivers and the wiring chart: [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]].
- Boards that already work, with their pin tables: [[Reference Designs|Reference-Designs]].
- The LED on a board running `base`: **3 flashes** = IMU not found, **4** = magnetometer not
  found, **2** = Micro-XRCE-DDS could not create its topics.

---

Back to [[Home]] · Next: [[Choosing a Battery|Choosing-a-Battery]], then [[Reference Designs|Reference-Designs]] and [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]].
