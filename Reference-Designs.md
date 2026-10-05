# Reference Designs

Tested starting points for commercial boards and kits, with every pin, motor constant, sensor and Nav2
limit filled in. Each ships as a robot config in `~/linorobot2-config/`. Pick it in the web UI header's
[[Robot selector|Web-UI-Layout#1-application-header]] (or pass `--robot <name>` to the pipeline), and the
cockpit flashes the matching release image and writes the design's wiring into the
[[env block|The-Env-Partition-and-Prebuilt-Images]].

**A reference design is a real robot.** It simulates nothing: every simulation toggle is off,
and it runs in **Real** mode only (the cockpit refuses Sim mode and the Sim MCU for it). You
can pick and edit any design whatever board is plugged in, or with none, but **Flash**,
**🚀 Start 1-Click** and **Bringup** need the design's own board and are refused without it.
To try the stack without hardware, pick a generated robot instead: the Sim MCU robot
(`bare_sim`), or your board's bare robot (`bare_<board>`), which is what simulation is for.

Each design has its own page with a photo, a wiring diagram, a parts list and a step-by-step setup:

| Design | Drivetrain | MCU | Motor driver | IMU | LiDAR | micro-ROS link | Firmware image | Config | On real hardware |
|---|---|---|---|---|---|---|---|---|---|
| [[Waveshare General Driver\|Reference-Design-Waveshare-General-Driver]] | 2WD | [ESP32](Home#supported-microcontrollers) | [TB6612FNG](Pin-Matrix-and-Wiring#motor-driver-schemes), driven two-PWM | [QMI8658](Sensors-and-Maps#supported-sensors) + AK09918 mag | [LD19](Sensors-and-Maps#which-lidar) via `LIDAR_RXD` | USB serial (CP2102N, 1.5 Mbaud) or Wi-Fi | `esp32-<distro>` | `gendrv_config.yaml` | ✅ bench board, serial and Wi-Fi |
| [[Yahboom YB-EET01 V2.0\|Reference-Design-Yahboom-YB-EET01]] | 4WD skid steer | [ESP32-S3](Home#supported-microcontrollers) | [AT8236](Pin-Matrix-and-Wiring#motor-driver-schemes) | [ICM-42670-P](Sensors-and-Maps#supported-sensors) | [MS200](Sensors-and-Maps#which-lidar) (bundled) or LD19 on MCU UART1 | USB serial (CP2102, `console: uart0`) or Wi-Fi | `esp32s3-<distro>` | `yb_eet01_config.yaml` | ✅ bench board, serial and Wi-Fi |
| [[Pico 2 Mecanum\|Reference-Design-Pico-2-Mecanum]] | 4WD mecanum | [Pico 2 (RP2350)](Home#supported-microcontrollers) | 4 × [AT8236](Pin-Matrix-and-Wiring#motor-driver-schemes) | [ICM-20948](Sensors-and-Maps#supported-sensors) (9-axis) | [LD19](Sensors-and-Maps#which-lidar) on the robot computer's USB | USB serial | `pico2-<distro>` | `pico2_mecanum_config.yaml` | ⬜ config builds; the robot has not run it yet |
| [[SparkFun XRP Kit\|Reference-Design-SparkFun-XRP]] | 2WD | [XRP Controller (RP2350B)](Home#supported-microcontrollers) | [DRV8411A](Pin-Matrix-and-Wiring#motor-driver-schemes) | [LSM6DSOX](Sensors-and-Maps#supported-sensors) | [LD19](Sensors-and-Maps#which-lidar) on the robot computer's USB | USB serial | `pico2-<distro>` + XRP env | `xrp_config.yaml` | ⬜ build-verified; kit not yet run |
| [[Arduino UNO Q\|Reference-Design-Arduino-UNO-Q]] (experimental) | 4WD mecanum | [UNO Q's STM32U585](Home#supported-microcontrollers), on Zephyr | 2 × [AT8236](Pin-Matrix-and-Wiring#motor-driver-schemes), two-PWM | Arduino Modulino Movement ([LSM6DSOX](Sensors-and-Maps#supported-sensors)) on Qwiic | [LD19](Sensors-and-Maps#which-lidar) on the MCU (D0), sent as `raw_scan` | The board's internal UART, 4 Mbaud | `unoq-<distro>`, flashed over SWD by the 1-Click | `unoq_config.yaml` | ✅ Nav2/SLAM in simulation mode on the board; ⬜ motors, encoders and a real LD19 not yet run |
| [[Maker's Pet Mini\|Reference-Design-Makers-Pet-Mini]] | 2WD | [ESP32](Home#supported-microcontrollers) | [BDC-30P](Pin-Matrix-and-Wiring#motor-driver-schemes) | none | [LD14P](Sensors-and-Maps#which-lidar) on the MCU, over Wi-Fi | Wi-Fi (`udp4`) | `esp32-<distro>` + kit env | `makerspet_mini_config.yaml` | ⬜ vendor config; kit not yet run |

Between them the designs cover all three drivetrains. Change one with the **Base** tab's drivetrain
field, and **Save robot settings** re-derives the Nav2 limits for it (unless
`kinematics.auto_nav2_limits` is `false`). `<distro>` is `jazzy` or `lyrical`. Every design also runs in
[[simulation mode|Simulation-Mode-and-the-Bare-Module]] on its own board before anything is wired.
For a board that is not listed, start from the [[bare module|Simulation-Mode-and-the-Bare-Module]] of its
MCU and fill in the [[pin matrix|Pin-Matrix-and-Wiring]].

---

## At a glance

| | | |
|---|---|---|
| [<img src="images/robot_mecanum_hardware.jpg" width="260" alt="Pico 2 mecanum robot"/>](Reference-Design-Pico-2-Mecanum)<br>**[[Pico 2 Mecanum\|Reference-Design-Pico-2-Mecanum]]** | [<img src="images/refdesign_unoq_board.jpg" width="260" alt="Arduino UNO Q"/>](Reference-Design-Arduino-UNO-Q)<br>**[[Arduino UNO Q\|Reference-Design-Arduino-UNO-Q]]** | [<img src="images/refdesign_xrp_controller.jpg" width="200" alt="SparkFun XRP Controller"/>](Reference-Design-SparkFun-XRP)<br>**[[SparkFun XRP\|Reference-Design-SparkFun-XRP]]** |
| [<img src="images/refdesign_gendrv_board.jpg" width="220" alt="Waveshare General Driver"/>](Reference-Design-Waveshare-General-Driver)<br>**[[Waveshare General Driver\|Reference-Design-Waveshare-General-Driver]]** | [<img src="images/refdesign_yb_eet01_wiring.svg" width="260" alt="Yahboom YB-EET01 wiring"/>](Reference-Design-Yahboom-YB-EET01)<br>**[[Yahboom YB-EET01\|Reference-Design-Yahboom-YB-EET01]]** | [<img src="images/refdesign_esp32_devkit.jpg" width="200" alt="ESP32 DevKit"/>](Reference-Design-Makers-Pet-Mini)<br>**[[Maker's Pet Mini\|Reference-Design-Makers-Pet-Mini]]** |

<sub>Photo credits are on each design's page. The Yahboom board is shown by its wiring diagram; its maker
publishes no photo under a licence this wiki can use.</sub>

---

## Choosing parts for your own build

- **Motor driver:** a two-PWM driver (AT8236, BTS7960, DRV8411A, BDC-30P) needs two pins per motor
  instead of three. The comparison is in [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring#motor-driver-schemes]].
- **IMU:** a 9-axis IMU with a magnetometer (ICM-20948) holds its heading; a 6-axis one drifts in yaw.
  See [[Sensors & Maps|Sensors-and-Maps#supported-sensors]].
- **Where the LiDAR goes:** on the robot computer's USB keeps the micro-ROS link for the base (Pico 2
  Mecanum, XRP). On the MCU, it saves a cable and a port: sent as `raw_scan` over micro-ROS (UNO Q) or
  over Wi-Fi (Maker's Pet). The Waveshare board can do either.

---

Back to [[Home]] · [[Pin Matrix & Wiring|Pin-Matrix-and-Wiring]] · [[Building a Real Robot|Building-a-Real-Robot]]
