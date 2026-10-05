# Reference Designs

Tested starting points for commercial boards and kits: every pin, motor constant, sensor and
Nav2 limit filled in. Each ships as a robot config in `~/linorobot2-config/`: pick it in the web UI header's
[[Robot selector|Web-UI-Layout#1-application-header]] (or pass `--robot <name>` to the pipeline), and the cockpit
flashes the matching release image and writes the design's wiring into the
[[env block|The-Env-Partition-and-Prebuilt-Images]].

| Design | Drivetrain | MCU | Motor driver | IMU | LiDAR | micro-ROS link | Firmware image | Config | On real hardware |
|---|---|---|---|---|---|---|---|---|---|
| [Yahboom YB-EET01 V2.0](#yahboom-esp32-s3-yb-eet01-v20) | 4WD skid steer | [ESP32-S3](Home#supported-microcontrollers) | [AT8236](Pin-Matrix-and-Wiring#motor-driver-schemes) | [ICM-42670-P](Sensors-and-Maps#supported-sensors) | [MS200](Sensors-and-Maps#which-lidar) (bundled) or LD19 on MCU UART1 | USB serial (CP2102, `console: uart0`) or Wi-Fi | `esp32s3-<distro>` | `yb_eet01_config.yaml` | ✅ bench board, serial and Wi-Fi |
| [Waveshare General Driver](#waveshare-general-driver-board-esp32) | 2WD | [ESP32](Home#supported-microcontrollers) | [TB6612FNG](Pin-Matrix-and-Wiring#motor-driver-schemes), driven two-PWM | [QMI8658](Sensors-and-Maps#supported-sensors) + AK09918 mag | [LD19](Sensors-and-Maps#which-lidar) via `LIDAR_RXD` | USB serial (CP2102N, 1.5 Mbaud) or Wi-Fi | `esp32-<distro>` | `gendrv_config.yaml` | ✅ bench board, serial and Wi-Fi |
| [Pico 2 Mecanum](#raspberry-pi-pico-2-mecanum-reference-robot-rp2350) | 4WD mecanum | [Pico 2 (RP2350)](Home#supported-microcontrollers) | 4 × [AT8236](Pin-Matrix-and-Wiring#motor-driver-schemes) | [ICM-20948](Sensors-and-Maps#supported-sensors) (9-axis) | [LD19](Sensors-and-Maps#which-lidar) on the robot computer's USB | USB serial | `pico2-<distro>` | `pico2_mecanum_config.yaml` | ⬜ config builds; no robot yet |
| [SparkFun XRP Kit](#sparkfun-xrp-robot-kit-rp2350b) | 2WD | [XRP Controller (RP2350B)](Home#supported-microcontrollers) | [DRV8411A](Pin-Matrix-and-Wiring#motor-driver-schemes) | [LSM6DSOX](Sensors-and-Maps#supported-sensors) | [LD19](Sensors-and-Maps#which-lidar) on the robot computer's USB | USB serial | `pico2-<distro>` + XRP env | `xrp_config.yaml` | ⬜ build-verified; kit not yet run |
| [Arduino UNO Q](#arduino-uno-q-experimental) (experimental) | 2WD | [UNO Q's STM32U585](Home#supported-microcontrollers), on Zephyr | [AT8236](Pin-Matrix-and-Wiring#motor-driver-schemes), two-PWM | Arduino Modulino Movement ([LSM6DSOX](Sensors-and-Maps#supported-sensors)) on Qwiic | [LD19](Sensors-and-Maps#which-lidar) on the MCU (D0), sent as `raw_scan` | The board's internal UART, 4 Mbaud | built for the UNO Q from source (not a release asset) | `unoq_config.yaml` | ✅ Nav2/SLAM in simulation mode on the board; ⬜ motors, encoders and a real LD19 not yet run |
| [Maker's Pet Mini](#makers-pet-mini-robot-kit-esp32) | 2WD | [ESP32](Home#supported-microcontrollers) | [BDC-30P](Pin-Matrix-and-Wiring#motor-driver-schemes) | none | [LD14P](Sensors-and-Maps#which-lidar) on the MCU, over Wi-Fi | Wi-Fi (`udp4`) | `esp32-<distro>` + kit env | `makerspet_mini_config.yaml` | ⬜ vendor config; kit not yet run |

Between them the designs cover all three drivetrains: change one with the **Base** tab's drivetrain field, and
**Save robot settings** re-derives the Nav2 limits for it (unless `kinematics.auto_nav2_limits` is `false`). `<distro>` is `jazzy` or `lyrical`. Every design also runs in
[[simulation mode|Simulation-Mode-and-the-Bare-Module]] on its own board before anything is wired.
For a board that is not listed, start from the [[bare module|Simulation-Mode-and-the-Bare-Module]] of its
MCU and fill in the [[pin matrix|Pin-Matrix-and-Wiring]].

---

## Yahboom ESP32-S3 (YB-EET01 V2.0)

The Yahboom microROS control board (`yb_eet01_config.yaml`) is an integrated mobile robot controller: an ESP32-S3,
four **AT8236** dual-PWM H-bridge channels with encoders, and an on-board IMU. The reference is a **4WD skid steer**
using all four channels: channel *n* drives wheel *n* in the cockpit's
[wheel order](Pin-Matrix-and-Wiring#wheel-order-convention) (1 front-left, 2 front-right, 3 rear-left, 4 rear-right).
For a 2WD chassis, set the drivetrain to `2wd` on the **Base** tab and set the channel 3 and 4 pins back to `-1`.
Its kinematics are the default-chassis placeholders: set the wheel size, track, axle distance, rpm and encoder counts
for the chassis the board is mounted on.

### Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | ESP32-S3 (Xtensa Dual-Core 240 MHz) | Its only USB is a CP2102 bridge on UART0, so the board is `/dev/ttyUSBn` and the config says `console: uart0` |
| **Flash** | 4 MB Quad-SPI | 4 KB runtime `env` partition at top of flash |
| **IMU** | TDK InvenSense ICM-42670-P | Address `0x68` (WHO_AM_I `0x67`), I2C at 400 kHz. Yahboom's docs say QMI8658; the V2.0 board answers as an ICM-42670-P |
| **Motor Drivers** | Onboard **AT8236** Dual H-Bridge | Dual-PWM complementary scheme; enable lines tied HIGH in hardware (`pwm: -1`) |
| **LiDAR Port** | UART1 (`TX: 17, RX: 18`) | The bundled Oradar MS200 (`lidar.model: ms200`, read by the LD driver); an LD19 fits the same header (`ld19`) |
| **Battery Divider** | GPIO 3 (ADC1 Ch 2) | Factory 10 kΩ / 3.3 kΩ divider scaled for 2S Li-Po |

### The Oradar MS200 LiDAR

The board is sold with an Oradar MS200. Its scan packet is the LD19's: a `0x54` header, 12 points of
distance (mm) and intensity, start and end angles in 0.01°, a millisecond timestamp, the same CRC-8,
230400 baud 8N1, clockwise, 4500 points/s at 10 Hz. It is a time-of-flight sensor, so no angle
correction is needed. With `lidar.model: ms200` the LDROBOT driver in the robot image reads it as its
own product type, which handles the three ways it differs from an LD19:

| MS200 behaviour | How the cockpit handles it |
|---|---|
| The second byte keeps only its low five bits fixed (the point count, 12); the top three are reserved | The driver accepts any byte whose low five bits are 12, where an LD19 must send `0x2C` |
| Intensities 0-15 are reserved codes (0 invalid, 2 high reflectivity, 3 low signal), not echoes | Those points are published as no return (NaN); the LD19-tuned near filter is not applied |
| It sends one serial-number frame (`0x55 0xAA ...`) at power-up and when it leaves standby | Skipped: it never matches the `0x54` header |

It starts ranging at power-up; no start command is needed. Its 4-pin 1.5 mm connector is Tx, Rx,
GND, 5 V: the MS200's Tx goes to the board's LiDAR RX (GPIO 18). Its 0° is the arrow on the top
cover and its connector points to 90°; set the LiDAR's mounting yaw on the **Base** tab to match how
it sits on the chassis. Verified against the protocol in the compiled driver; not yet on a real unit.

### Complete Pin Assignment Table

| Function | GPIO | Inversion / Notes |
|---|---|---|
| **Motor 1 (Front-Left) IN A / IN B** | 4 / 5 | `invert: false`. Yahboom's own 2WD firmware inverts channel 1; check every wheel's direction with `test_motors` |
| **Motor 2 (Front-Right) IN A / IN B** | 15 / 16 | |
| **Motor 3 (Rear-Left) / Motor 4 (Rear-Right)** | 9 / 10, 13 / 14 | `-1` for a 2WD chassis |
| **Encoder 1 A / B** | 6 / 7 | Front-left |
| **Encoder 2 A / B** | 47 / 48 | Front-right |
| **Encoder 3 / 4 A / B** | 11 / 12, 1 / 2 | Rear-left, rear-right; `-1` for a 2WD chassis |
| **I2C SDA / SCL** | 40 / 39 | Onboard IMU bus, 400 kHz |
| **Battery Sense (ADC)** | 3 | ADC1 Ch 2; measure the divider before trusting the percentage |
| **Status LED** | 45 | A strapping pin: the pin check's one warning on this board |
| **USB Serial (UART0)** | 43 / 44 | CP2102 bridge (`console: uart0`) |
| **LiDAR Port (UART1)** | 17 / 18 | Dedicated LiDAR header |
| **KEY1 / BOOT / buzzer** | 42 / 0 / 46 | Not used by the base |
| **Servos S1 / S2** | 8 / 21 | Not used by the base |
| **Expansion I2C** | 35 / 36 | PSRAM pins on octal-PSRAM modules; the pin check says so if you use them |

---

## Waveshare General Driver Board (ESP32)

The Waveshare General Driver Board (`gendrv_config.yaml`) carries an ESP32-WROOM-32, a TB6612FNG dual motor
driver, four I2C sensors, a LiDAR header and a CP2102N USB bridge fast enough for **1.5 Mbaud** micro-ROS. It
runs the plain ESP32 release image: what makes it a GenDrv is its pin matrix and LiDAR wiring, written into the
env block. The reference is 2WD; its kinematics are the default-chassis placeholders, so set the wheel size,
track, rpm and encoder counts for your chassis.

### Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | ESP32-WROOM-32 (dual Xtensa LX6, 240 MHz) | Wi-Fi stays on for syslog and OTA |
| **USB Bridge** | Silicon Labs CP2102N, `/dev/ttyUSB0` | micro-ROS at **1.5 Mbaud**: four sensors at 50 Hz need more than the bare DevKit's 921600 |
| **Motor Driver** | Toshiba TB6612FNG | Driven the two-PWM way (`driver_type: BTS7960`); `PWMA` / `PWMB` are held high as the enable |
| **IMU** | QMI8658 (6-axis) | I2C, found by probing the bus |
| **Magnetometer** | AK09918 | Gives the EKF an absolute heading; see [[Heading & Magnetometer Calibration\|Heading-and-Magnetometer-Calibration]] |
| **Current / Barometer** | INA219 / BMP280 | `/battery`, `/pressure`, `/temperature` |
| **LiDAR** | LD19 on the `LIDAR_RXD` header (GPIO 4), 230400 baud | The robot computer reads the LiDAR stream on a second USB-serial port, `/dev/ttyUSB1`, with the LD19 driver |
| **micro-ROS link** | USB serial (`transport: serial`) | Set `transport: udp4` to run the same board over Wi-Fi |

All four sensors are compiled into the image and found by probing the I2C bus; the names in the config are only
the fallback for a board that cannot be read.

### Complete Pin Assignment Table

| Function | GPIO | Notes |
|---|---|---|
| **Motor 1 (Left) PWM / IN A / IN B** | 25 / 21 / 17 | TB6612 `PWMA` held high as the enable; IN A and IN B carry the PWM |
| **Motor 2 (Right) PWM / IN A / IN B** | 26 / 22 / 23 | TB6612 `PWMB` held high as the enable |
| **Encoder 1 A / B** | 34 / 35 | Input-only pins |
| **Encoder 2 A / B** | 16 / 27 | |
| **I2C SDA / SCL** | 32 / 33 | QMI8658, AK09918, INA219, BMP280 |
| **LiDAR RX (`LIDAR_RXD`)** | 4 | `lidar.rx_pin` |
| **Status LED** | 2 | Not connected on this board; a strapping pin, harmless here |

The pinout is the board's copper, from the linorobot2_hardware wiki's Waveshare General Driver page.

### The LiDAR header in simulation mode

In simulation mode the board sends its **simulated** LD19 stream *out* of `LIDAR_RXD`, so whatever reads that pin
on the robot computer (`/dev/ttyUSB1`) gets a scan exactly as a real LD19 would deliver it, through the real
driver. On a board where nothing reads that pin back, there is no `/scan`: set `lidar.comm_mode: topic` and the
simulated scan travels over micro-ROS instead. Topic mode shares the USB link with the control loop: at 1.5 Mbaud
`/odom` and `/imu/data` measured 46–49 Hz instead of 50, and Nav2 still reached every goal. See
[[Simulation Mode & the Bare Module|Simulation-Mode-and-the-Bare-Module#where-the-virtual-room-is-raycast]].

> [!NOTE]
> With `wifi.enabled: true` the firmware ignores `use_dual_core` and says so at boot: the control loop's
> critical section would block the core that runs the Wi-Fi stack. Turn Wi-Fi off to get the second core.

---

## Raspberry Pi Pico 2 Mecanum Reference Robot (RP2350)

Shipped as `pico2_mecanum_config.yaml`, this is the project's 4-wheel omnidirectional reference platform built on the high-performance Raspberry Pi Pico 2 (RP2350).

### Key Architecture & Design Highlights

- **4WD Mecanum Kinematics:** Full holonomic strafing and rotation (`vx, vy, vyaw`).
- **Modern AT8236 Motor Drivers:** Four **AT8236** dual H-bridge motor drivers wired in the two-PWM complementary scheme. All four drivers share GP22 as their master enable line (`pwm: 22`), while direction/PWM lines are mapped to distinct RP2350 hardware PWM slices (GP2/3 slice 1, GP6/7 slice 3, GP8/9 slice 4, GP10/11 slice 5) so no slice is shared.
- **9-Axis IMU with Magnetometer:** I2C0 is isolated on GP20/GP21 for the **ICM-20948** 9-axis IMU (with integrated AK09916 magnetometer), INA219 current monitor, and BMP280 barometer. The internal magnetometer provides absolute ENU heading on `/imu/data`, eliminating heading drift.
- **Dedicated Debug Headers:** GP0/GP1 (UART0) and GP4/GP5 (UART1) are intentionally kept open as hardware debug consoles.
- **Host LiDAR Path:** The LD19 LiDAR connects directly to the robot computer USB (`/dev/ttyUSB0` at 230400 baud), conserving MCU GPIOs and avoiding scan bandwidth contention on the micro-ROS link.
- **Firmware Collision Stop:** Ultrasonic sonar (HC-SR04+) on GP27/GP28 triggers a hardware safety stop in firmware below ROS.

### Complete Pin Assignment Table

| Function | GPIO | Hardware Slice / Notes |
|---|---|---|
| **Motor 1 (Front-Left) IN A / IN B** | 2 / 3 | PWM Slice 1 (AT8236) |
| **Motor 2 (Front-Right) IN A / IN B** | 6 / 7 | PWM Slice 3 (AT8236) |
| **Motor 3 (Rear-Left) IN A / IN B** | 8 / 9 | PWM Slice 4 (AT8236) |
| **Motor 4 (Rear-Right) IN A / IN B** | 10 / 11 | PWM Slice 5 (AT8236) |
| **Motor Driver Master Enable** | 22 | Common enable for all 4 AT8236 bridges (`pwm: 22`) |
| **Encoder 1 (Front-Left) A / B** | 12 / 13 | Quadrature encoder |
| **Encoder 2 (Front-Right) A / B** | 14 / 15 | Quadrature encoder |
| **Encoder 3 (Rear-Left) A / B** | 16 / 17 | Quadrature encoder |
| **Encoder 4 (Rear-Right) A / B** | 18 / 19 | Quadrature encoder |
| **I2C0 SDA / SCL** | 20 / 21 | ICM-20948 (9-axis IMU + AK09916 mag), BMP280, INA219 |
| **Battery ADC (3S Li-Po)** | 26 | ADC0; 30k/7.5k resistor divider (5:1 ratio) |
| **Sonar Trigger / Echo** | 27 / 28 | HC-SR04+ forward obstacle hazard stop |
| **Status LED** | 25 | Active indicator |
| **Debug UART0 (TX / RX)** | 0 / 1 | Reserved for serial debug console |
| **Debug UART1 (TX / RX)** | 4 / 5 | Reserved for auxiliary serial devices |

---

## SparkFun XRP Robot Kit (RP2350B)

Shipped as `xrp_config.yaml`: SparkFun's **XRP Controller** on the XRP kit's 2WD chassis, with
the kit's two encoder gearmotors and its 4×AA pack. It is a complete commercial robot, so it carries the kit's own wheels, motors and weight rather than the
shared default chassis, and its Nav2 speed limits are the ones `drivetrain_report.py` derives for
those motors.

### Firmware: the Pico 2 W image with an XRP env block

The XRP has no image of its own. It runs the RP2350 release, **`pico2-jazzy`** or
**`pico2-lyrical`**, the same image as a Pico 2 and a Pico 2 W. That image numbers all 48 GPIO
of the RP2350B, and the cockpit writes the XRP's own wiring into its env block when it flashes:

| Env key | XRP value | What it does |
|---|---|---|
| `cyw43_pins` | `26,29,28,27` | The RM2 radio's REG_ON, DATA, CLOCK and CS, set before the radio starts |
| `i2c_sda` / `i2c_scl` | 38 / 39 | The IMU's bus: an I2C1 pair, so the firmware runs `Wire` on I2C1 |
| `battery_pin` | 46 | The VIN divider, on ADC6 |

Pick **SparkFun XRP Controller** as the base controller and the cockpit does the rest: it
downloads `pico2-<distro>`, flashes it with picotool, and writes this env.

### Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | RP2350B (dual Cortex-M33, 150 MHz) | 48 GPIOs; 16 MB flash, 8 MB PSRAM |
| **Radio** | Raspberry Pi RM2 (CYW43439) on GP26–29 | Wi-Fi for syslog and OTA; micro-ROS runs over USB serial. Pins from `cyw43_pins` |
| **Motor Drivers** | Onboard TI **DRV8411A** | Two PWM inputs per motor, no enable (`pwm: -1`) |
| **Encoders** | Kit gearmotors | 585 counts per wheel revolution |
| **IMU** | ST **LSM6DSOX** (6-axis) | I2C1; 0x6B with the ADR jumper (JP4) closed as shipped, 0x6A open |
| **Battery Sense** | VIN → 100 kΩ (R22) / 33 kΩ (R23) → GP46 | ADC6; 13.3 V full scale |
| **LiDAR** | LD19 on the robot computer's USB | `/dev/ttyUSB0`, 230400 baud |
| **USB** | SparkFun firmware `1b4f:0046`; Pico 2 W image `2e8a:f00f`; BOOTSEL `2e8a:000f` | Detected by the cockpit as an RP2350 |

### Kinematics & Nav2 Limits

| Setting | Value |
|---|---|
| Base | 2WD differential |
| Wheel diameter / track | 60 mm / 155 mm |
| Motor | 140 rpm at 4.5 V, 0.75 A stall |
| Robot mass | 0.8 kg |
| Path speed (`desired_linear_vel`) | 0.16 m/s |
| Velocity smoother ceiling | 0.19 m/s, 1.32 rad/s |

### Complete Pin Assignment Table

| Function | GPIO | Notes |
|---|---|---|
| **Motor 1 (Left) IN A / IN B** | 35 / 34 | DRV8411A, port **L**; forward drives IN1 (GP34) |
| **Motor 2 (Right) IN A / IN B** | 32 / 33 | DRV8411A, port **R**; forward drives IN2 (GP33) |
| **Encoder 1 (Left) A / B** | 30 / 31 | `invert: true`: the left encoder is mounted mirrored |
| **Encoder 2 (Right) A / B** | 24 / 25 | |
| **Motor 3 (Rear-Left) IN A / IN B** | 21 / 20 | Port **3** (IN1 GP20, IN2 GP21), wired mirrored like port L; `-1` on the 2WD kit |
| **Motor 4 (Rear-Right) IN A / IN B** | 10 / 11 | Port **4** (IN1 GP10, IN2 GP11), like port R; `-1` on the 2WD kit |
| **Encoder 3 (Rear-Left) A / B** | 22 / 23 | `invert: true` if mounted mirrored like the left; `-1` on the 2WD kit |
| **Encoder 4 (Rear-Right) A / B** | 2 / 3 | `-1` on the 2WD kit |
| **Motor current sense (ADC)** | 40 / 43 / 41 / 42 | Ports L / R / 3 / 4; not used by the base |
| **I2C1 SDA / SCL** | 38 / 39 | On-board LSM6DSOX and the Qwiic port J13; the firmware runs `Wire` on I2C1 for this pair |
| **Battery Sense (ADC)** | 46 | 100k / 33k divider |
| **Sonar Trigger / Echo** | 0 / 1 | The kit's HC-SR04 header; also a Nav2 collision-monitor source |
| **Status LED** | 64 | On the RM2 radio |
| **Wi-Fi radio** | 26–29 | Reserved; the pin check rejects them |

The XRP Controller has four motor ports with encoders, and the kit uses two. For a **4WD skid
steer** or **mecanum** chassis on it, set the drivetrain on the **Base** tab and fill in the
motor 3 and 4 rows above. Channel *n* drives wheel *n* in the cockpit's
[wheel order](Pin-Matrix-and-Wiring#wheel-order-convention) (1 front-left, 2 front-right,
3 rear-left, 4 rear-right), so plug the rear-left motor into port 3 and the rear-right into port 4.
Every encoder pair has B = A + 1, which the RP2350's PIO quadrature reader needs. Set the rear
motors' inversion from `test_motors`, not from this table.

> [!NOTE]
> The pin map agrees across SparkFun's KiCad PCB, the pico-sdk board header, MicroPython's
> `SPARKFUN_XRP_CONTROLLER` pins and arduino-pico's `sparkfun_xrp_controller` variant, and XRPLib.
> The motor and encoder directions are confirmed by the drive suite the first time a kit is
> flashed; the 4WD rows have not been run on hardware. The XRP runs the Pico 2 W release
> (`pico2-jazzy`, `pico2-lyrical`) with the env block above.

---

## Arduino UNO Q (experimental)

Shipped as `unoq_config.yaml`. The **Arduino UNO Q** is the whole robot
on one board: its Qualcomm **QRB2210** (4× Cortex-A53, Debian) is the robot computer that runs
the cockpit's Docker stack, and its **STM32U585** is the base controller. The two are wired
together on the board, so micro-ROS needs no cable: the MCU's LPUART1 is Linux's
`/dev/ttyHS1`. An **AT8236** dual H-bridge driver, wired to the UNO header, drives two motors; an **Arduino
Modulino Movement** (LSM6DSOX) on the Qwiic connector is the IMU; the LD19 is wired to the
MCU, which sends its packets to the robot computer as `raw_scan`. It uses the shared default chassis.

### Firmware: the same firmware, on Zephyr

PlatformIO cannot build for the UNO Q's MCU, so the firmware is built with **Zephyr** and
micro-ROS's Zephyr module. It is not a port: `src/main.cpp` and every library are compiled
unchanged against a small Arduino layer (`firmware/zephyr/unoq/fw`), the way the
[Sim MCU](Home#supported-microcontrollers) runs them on a PC. So everything a board does, the
UNO Q does: simulation mode with every simulated sensor, the env block and its keys, the
diagnostic tools, the boot banner (`uid=` is the STM32's 96-bit unique ID).

| | |
|---|---|
| Build | `MICROROS_DISTRO=jazzy\|lyrical firmware/zephyr/unoq/build.sh <workdir>` (Zephyr 4.4, in Zephyr's CI container). One image per distro: micro-ROS is fixed at link time, and the image's distro also sets its `cmd_vel` type (Twist on jazzy, TwistStamped on lyrical) |
| Flash | From the UNO Q's own Linux side, over SWD with the board's OpenOCD (`/opt/openocd`); the env block goes in the last flash page (`0x081FE000`) |
| micro-ROS link | `/dev/ttyHS1` at **4 Mbaud**, the LPUART's hardware FIFOs on, interrupt-driven; at 115200 one odometry message would outlast the 20 ms control period |
| Before the first run | Stop and disable Arduino's `arduino-router` (it owns `/dev/ttyHS1`): `sudo systemctl disable --now arduino-router`. Back up the MCU flash first if you want Arduino's image back |
| Measured on a bare board | `odom/unfiltered`, `imu/data` 50 Hz, simulated LD19 82 Hz; the MCU 12 % busy |
| Nav2 and SLAM on the QRB2210 | Simulation mode, the STM32 as base controller: 8/8 goals behind the obstacle wall and 8/8 drive manoeuvres for 2WD, skid steer and mecanum, on jazzy and lyrical; frontier exploration maps the rooms world (~62 m²) and returns home on both. `/scan` 10 Hz, EKF `/odom` 50 Hz. The board ran 50–80 % busy across its four cores, kept ≥ 380 MB available, and peaked at 69 °C |

### Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **Robot computer** | Qualcomm QRB2210, 4× Cortex-A53 2.0 GHz, 4 GB, 32 GB eMMC | Debian; runs Docker and the cockpit stack |
| **Base controller** | STM32U585, Cortex-M33 160 MHz, 2 MB flash, 786 KB SRAM | 3.3 V I/O, 5 V tolerant except A0/A1 |
| **Motor driver** | AT8236 dual H-bridge | Two PWM inputs per motor, no enable (`driver_type: AT8236`, the two-PWM scheme, as on the Yahboom YB-EET01) |
| **IMU** | Arduino Modulino Movement (ST LSM6DSOX) | Qwiic (the MCU's I2C4), 0x6A |
| **LiDAR** | LD19 on the MCU | TX → D0 (USART1 RX), P5V → 5 V, GND; the MCU forwards whole packets as `raw_scan` over the 4 Mbaud link, ~15 % of it with odometry and IMU |
| **Power** | USB-C 5 V / 3 A, or VIN 7–24 V | The AT8236's motor supply is separate (its own terminal) |

### Pins

Pins in the config are the UNO Q's **Arduino header numbers**: D0–D13 are 0–13, A0–A5 are
14–19, and the on-board RGB LED3 is 20 (red), 21 (green), 22 (blue).

| Function | Header | STM32 | Notes |
|---|---|---|---|
| **Motor 1 (Left) A / B** | D9 / D10 | PB8 / PB9 | AT8236 AIN1 / AIN2; TIM4 CH3 / CH4, 20 kHz |
| **Motor 2 (Right) A / B** | D3 / D6 | PB0 / PB1 | AT8236 BIN1 / BIN2; TIM3 CH3 / CH4 |
| **Encoder 1 A / B** | D2 / D4 | PB3 / PA12 | Pin interrupts, x4 quadrature |
| **Encoder 2 A / B** | D7 / D8 | PB2 / PB4 | |
| **IMU** | Qwiic | PD12 / PD13 | I2C4 |
| **Battery sense** | A0 | PA4 | Through a divider to ≤ 3.3 V: A0 is **not** 5 V tolerant. Unset until fitted |
| **Status LED** | LED3 green (21) | PH11 | Active low |

Wire the AT8236's AIN1, AIN2, BIN1 and BIN2 to D9, D10, D3 and D6, and its GND to the
UNO Q's. Only those four header pins have PWM in this firmware. Check each wheel's direction
with **Test motors** and flip `invert` for a mirrored motor or encoder.

### Other motor drivers and shields

Any driver or UNO-header shield that accepts **3.3 V logic** works, since the firmware takes its
pins from the config. What decides the fit is the input scheme:

| Shield | Driver | Fit |
|---|---|---|
| **AT8236** dual H-bridge | two-PWM | This design |
| **Cytron MDD3A** (module) | 2 × 3 A, 4–16 V, two-PWM | Drop-in: the same scheme and pins |
| **Pololu DRV8835 Dual Motor Driver Shield** | 2 × 1.2 A, 2–11 V | Small motors; IN/IN mode is two-PWM |
| **Pololu Dual TB9051FTG / Dual G2 shields** | 2.6 A to 20 A+ | Larger robots; set their logic level to the board's IOREF |
| **SparkFun Ardumoto (TB6612)** | 2 × 1.2 A, PWM + direction | The PWM + direction scheme (`GENERIC_1_IN`) |
| **Adafruit Motor Shield V2** | 4 × 1.2 A over I2C (PCA9685) | Not supported: no I2C motor driver in the firmware |
| **Arduino Motor Shield Rev3** (L298P) | 2 × 2 A | Not recommended: its current-sense outputs sit on A0/A1, which are not 5 V tolerant |

None of these reads encoders; wire them to free header pins.

## Maker's Pet Mini Robot Kit (ESP32)

Shipped as `makerspet_mini_config.yaml`: the Maker's Pet **120 mm Arduino ROS 2 self-driving
robot build pack**, which is an ESP32 30-pin DevKit on Maker's Pet's **BDC-30P** motor board, two
12 V N20 encoder gearmotors, an **LDROBOT LD14P** LiDAR, and 6×AA or 2S 18650 power. Like the XRP,
it is a complete commercial kit: it uses the kit's own wheels, motors and weight, and its Nav2
limits are the ones `drivetrain_report.py` derives for those motors. Every pin and constant comes
from the vendor's own firmware config (`kaiaai/firmware`, `config_mini_bdc_30p.yaml`).

### Firmware: the ESP32 image with a Maker's Pet env block

The kit has no image of its own. It runs the ESP32 release, **`esp32-jazzy`** or
**`esp32-lyrical`**, and the cockpit writes the kit's wiring into the env block when it flashes.
micro-ROS runs over Wi-Fi (`udp4`), and the ESP32 forwards the LiDAR's bytes over Wi-Fi beside it,
the way the kit itself runs.

The LD14P speaks the LD19 packet format, but it needs two things an LD19 does not, and the cockpit
handles both when `lidar.model` is `ld14p`:

| Need | How the cockpit handles it |
|---|---|
| It does not spin until it receives a start command | The env carries `lidar_tx: 27` and `lidar_init: 54A004000000005E`; the firmware sends those bytes on the LiDAR's RX line once its UART opens (three times, a second apart) |
| It is a triangulation sensor, so each point's angle shifts with its range (about 1.4° at 0.2 m, 4.6° at 0.5 m, 6.2° at 2 m) | The LDROBOT driver in the robot image reads `LDLiDAR_LD14P` with LDROBOT's angle correction and no ToF filter, and sends the start command itself when the LiDAR is on the robot computer's own serial port |

### Key Hardware Specifications

| Component | Specification | Notes |
|---|---|---|
| **MCU** | ESP32 30-pin DevKit (dual Xtensa LX6, 240 MHz) | Wi-Fi micro-ROS transport |
| **Motor Driver** | Maker's Pet **BDC-30P** | IN1/IN2 with PWM on both inputs, no enable (`pwm: -1`) |
| **Motors** | 12 V 200 rpm N20 gearmotors with encoders | Run to 180 rpm; 1035 counts per wheel revolution |
| **LiDAR** | LDROBOT **LD14P** on the MCU | 230400 baud, about 6 Hz; power enable on GPIO32 |
| **IMU** | None | The heading comes from the wheels |
| **Battery Sense** | GPIO33 through a 7:1 divider | 7.2 V empty, 9.9 V full |
| **Base** | 120 mm round, 2WD differential | 0.34 kg |

### Kinematics & Nav2 Limits

| Setting | Value |
|---|---|
| Base | 2WD differential |
| Wheel diameter / track | 43 mm / 105 mm |
| Motor | 180 rpm (12 V N20) |
| Robot mass | 0.34 kg |
| Path speed (`desired_linear_vel`) | 0.12 m/s |
| Velocity smoother ceiling | 0.14 m/s, 1.49 rad/s |

### Complete Pin Assignment Table

| Function | GPIO | Notes |
|---|---|---|
| **Motor 1 (Left) IN1 / IN2** | 26 / 25 | BDC-30P, PWM on both |
| **Motor 2 (Right) IN1 / IN2** | 23 / 22 | BDC-30P, PWM on both |
| **Encoder 1 (Left) A / B** | 39 / 36 | Input-only pins |
| **Encoder 2 (Right) A / B** | 17 / 16 | |
| **LiDAR TX → ESP32** | 35 | `lidar.rx_pin` |
| **ESP32 → LiDAR RX** | 27 | `lidar.tx_pin`, carries the start command |
| **LiDAR power enable** | 32 | Driven high at boot (`gpio_out: 32=1`) |
| **Battery Sense (ADC)** | 33 | 7:1 divider |
| **Status LED** | 2 | The DevKit's own |

> [!NOTE]
> The pin map and constants are the vendor's own config. This design has not yet run on a kit:
> the motor and encoder directions and the LD14P path are confirmed the first time a kit is
> flashed and driven.

---

## Choosing parts for your own build

- **Motor driver:** a two-PWM driver (AT8236, BTS7960, DRV8411A, BDC-30P) needs two pins per motor instead of three.
  The comparison is in [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring#motor-driver-schemes]].
- **IMU:** a 9-axis IMU with a magnetometer (ICM-20948) holds its heading; a 6-axis one drifts in yaw.
  See [[Sensors & Maps|Sensors-and-Maps#supported-sensors]].

---

Back to [[Home]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]].
