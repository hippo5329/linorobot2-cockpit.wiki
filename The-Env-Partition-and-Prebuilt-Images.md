# The Env Partition & Prebuilt Images

> **One firmware image per board. Everything about *your* robot lives in a 4 KB flash
> partition you can rewrite without a compiler.**

This is the idea the whole cockpit is built on, and what makes prebuilt firmware worth
shipping.

> **In This Guide:** [The 4 KB Env Flash Partition](#the-env-partition) · [Why Env Partitions Matter](#what-this-buys-you) · [Prebuilt Firmware Images & Fetching](#prebuilt-images) · [Where Config YAML Lives](#where-your-config-lives)

## The problem with compiling a robot's facts in

A firmware image with your Wi-Fi SSID, your pin map and your wheel size compiled into it only
ever works on *your* robot, on *your* LAN. Anyone else — or you, on the next robot — has to
recompile. A "prebuilt" image that still needs a toolchain is no prebuilt image at all.

## The env partition

So nothing about a robot is compiled in. Pins, sensors, transport, baud, the simulated-sensor
flags, the LiDAR sink, the sonar, the motor brake mode, the topic prefix — all of it lives in
a **4 KB `env` partition** in the last sector of flash, in a U-Boot environment layout: a
little-endian CRC32, then `key=value\0key=value\0…\0\0`, zero-padded to 4 KB. The
application image reads it at boot.

| Board | env offset | Notes |
|---|---|---|
| ESP32, ESP32-S3 | `0x3FF000` | the `env` row of `firmware/common/partitions_lino.csv` (4 MB layout), a `spiffs`-subtype partition so it can be written over the air; the firmware finds it by name |
| RP2040 (Pico, Pico W) | `0x1FF000` (XIP `0x101FF000`) | last sector of 2 MB, the sector arduino-pico reserves above the sketch |
| RP2350 (Pico 2, Pico 2 W, XRP) | `0x3FF000` (XIP `0x103FF000`) | last sector of 4 MB; the XRP runs the Pico 2 W firmware, so its env goes to the same place |

```mermaid
flowchart TB
    subgraph flash["Board flash"]
        app["Application image<br/>(base + every diagnostic tool)"]
        env["env partition (4 KB)<br/>pins · sensors · baud · wifi · app · topic_prefix"]
    end
    cfg["your robot's YAML<br/>~/linorobot2-config/"] -->|scripts/mcu_env.py| env
    env -->|read at boot| app
```

The firmware's only compile-time `#if`s are about the **silicon** (RP2040 vs ESP32) — never about a particular robot or ROS 2 distro.

## What this buys you

- **Re-keying a robot is a 4 KB write.** Change a pin or the Wi-Fi and the cockpit writes just
  the env; the application is not rebuilt, restaged or even rewritten. On an RP2 board the
  write still goes through the 1200-baud touch into BOOTSEL (every RP2 flash write does); on
  an ESP32 it costs nothing more than the 4 KB.
- **Reflashing the app never disturbs your keys.** The app slot and the env slot are separate
  regions; only a full-chip erase clears the env.
- **The board says what it runs, and which board it is.** Every boot prints its application,
  distro, build date, git revision and an identity for the board itself:
  ```
  [fw] linorobot2_hardware app=base distro=native built=2026-09-21 git=8a33eb2 uid=C3AF89DC55525350 envcrc=5D1C07A2
  ```
  The cockpit reads that and only reflashes a board that actually differs. `envcrc=` is the CRC
  of the env it booted with (`00000000`: none). An ESP32 or ESP32-S3 adds `envota=1` (it takes its
  env over the air); on the Wi-Fi transport it adds `ip=`, and also sends the line to syslog and
  answers a UDP `lino?` with it. A W RP2 image (a `picow` / `pico2w` profile, or the XRP's) adds
  `radio=`, the answer of its wireless chip; a plain `pico` / `pico2` image compiles no radio code
  and prints none:
  ```
  [fw] linorobot2_hardware app=base distro=native built=2026-10-15 git=fc1026f uid=C3AF89DC55525350 envcrc=5D1C07A2 radio=cyw43439r5:2CCF67000001
  ```

  | `radio=` | means |
  |---|---|
  | `cyw43439r5:<MAC>` | the CYW43 answered: its chip number, revision and factory MAC. A Pico W, Pico 2 W, or an XRP (its radio module) |
  | `none` | the core found no wireless chip: a plain Pico or Pico 2 running a W image |
  | `noanswer(<rc>)` | the core assumed a W and nothing answered (`rc` is the driver's error code): not a W |

  The RP2 family is four variants, and each ships its own profile: the plain `pico` / `pico2`
  images carry no Wi-Fi, syslog or OTA code, and a plain board enumerates as its own silicon; a
  running W board enumerates under its own USB pid (a Pico W `2e8a:f00a`, a Pico 2 W `2e8a:f00f`)
  and the cockpit adopts it as the exact variant. In BOOTSEL, or behind a serial bridge, only the
  silicon is knowable, so a chosen W variant is never downgraded. After every flash the cockpit
  compares a W image's `radio=` with the config's `mcu` and stops the run when they disagree:
  `[NO RADIO]` when the config is a W (`picow`, `pico2w`, `xrp`) and no radio answered (use the
  plain `pico` / `pico2` config: the W's LED and Wi-Fi cannot work), `[IS A W]` when the config is
  plain (`pico`, `pico2`) and a CYW43 answered (use the `w` config: the plain config's LED on pin
  25 would drive the radio's chip select). An ESP32 prints no `radio=`: its radio is on the die,
  and its `uid=` is the radio's MAC.

  The identity key says **what was identified**, and the two are never mixed:

  | key | identifies | boards |
  |---|---|---|
  | `uid=` | the silicon itself | RP2350 (chip info from ROM), ESP32 (48-bit eFuse MAC) |
  | `flashid=` | the external flash chip | RP2040 — it has no id of its own |

  An RP2040's value still names that board, which is what you need to tell two of them
  apart, but it belongs to the flash chip and moves if the flash is replaced. Reporting it
  as `uid` would look right from two directions at once, because a Pico's **USB serial
  number is that same flash id**. The cockpit header shows `chip <id>` or `flash <id>` next
  to the detected MCU — different words, on purpose.
- **A Wi-Fi robot is written over the air.** After its first USB flash, an ESP32 or ESP32-S3 on
  the Wi-Fi transport takes the env block **first**, then the application, over ArduinoOTA, with
  its own OTA password; each write is confirmed by the board's own answer after it reboots (the
  new `envcrc=`, then the new `git=` and the surviving `envcrc=`). A board whose running image
  cannot take an env over the air (no `envota=1` in its banner) is refused before anything is
  written — the one recovery is a single USB flash. See
  [[A Wi-Fi robot leaves the cable|Building-a-Real-Robot#a-wi-fi-robot-leaves-the-cable]].
- **A swiss-army image.** The one image carries the base firmware *and* the tool, a command shell
  with every diagnostic ([[ADC Calibration|ADC-Calibration-ESP32]], sensor and motor tests, the
  drivetrain test, I2C scan). `base` waits a moment at boot for `tool` + Enter and otherwise starts
  Micro-XRCE-DDS, so reaching the tool needs no env write at all; see
  [[The tool|Building-a-Real-Robot#the-tool-test-sensors-and-motors]]. On a board the tool tests real
  parts only. The Sim MCU opens its tool too; there its simulated parts are refused like a board's,
  unless the cockpit runs with `COCKPIT_TOOL_SIM_WALK=1` (the walkthrough mode), where its models
  count as parts. Its env keys:

  | Key | Default | What it does |
  |---|---|---|
  | `app` | `base` | always `base`: the board boots the robot firmware, and the tool is reached by the boot escape alone; any other value prints one line at boot and base starts |
  | `tool_wait` | `3000` on a board, `0` on the Sim MCU | ms `base` waits at boot for `tool`; `0` = no wait (config: `base_controller.tool_wait`) |
  | `term_port` | `2323` on a board, `0` on the Sim MCU | the tool's TCP terminal on a Wi-Fi robot, logged in by `md5(password:nonce)` over the OTA password; `0` = none (config: `telemetry.term_port`) |
  | `tm_pct` `tm_only` `tm_secs` `ta_ms` `ta_pct` | — | the tests' own settings, which `set` changes at the tool's prompt until the next boot |

## Prebuilt images

Each release publishes **one distro-independent flashable archive per board profile** — the RP2
family is four (`pico`, `picow`, `pico2`, `pico2w`), beside `esp32` and `esp32s3`: six profiles,
not six boards × three distros — and Docker images for the ROS 2 stack. The firmware is built
directly on eProsima Micro-XRCE-DDS-Client + Micro-CDR through the in-tree `lino_xrce` library
(`FW_ROS_DISTRO=native`), subscribing to `geometry_msgs/msg/TwistStamped` on `/cmd_vel` across
all distros (with a host-side `twist_to_stamped` bridge on `/cmd_vel_unstamped` for legacy
unstamped publishers). The cockpit fetches the right one for your board:

```bash
python3 scripts/fetch_prebuilt.py pico2            # the profile name is the board name
python3 scripts/fetch_prebuilt.py esp32 --version YYYYMMDD.N
```

Legacy `<board>-<distro>` names (`pico2-jazzy`, `esp32-lyrical`, …) still resolve to the bare
profile. The **Arduino UNO Q**'s STM32U585 has its own single Zephyr binary, `unoq`, built the
same native way. `fetch_prebuilt.py unoq` downloads it like any other, and it is flashed over
SWD from the board's own Linux, with its env block at `0x081FE000`; the 1-Click pipeline flashes
it that way: the env block on every run, the application when the board needs it, and
**Flash MCU** on Hardware Tests goes through `flash_mcu.py --prebuilt unoq` the same way. See
[[Arduino UNO Q|Reference-Design-Arduino-UNO-Q#setup-step-by-step]].

**No reflash or env change to switch distro.** Because the firmware subscribes to
`geometry_msgs/msg/TwistStamped` on `/cmd_vel` on every distro (and `nav2.launch.py` / teleop
publish `TwistStamped` on Jazzy, Lyrical, and Rolling alike), switching between ROS 2 distros
requires neither reflashing the application nor rewriting the 4 KB env partition. The
manifest's `ros_distro` is `native` for every profile. A variant or a copy in
`firmware/prebuilt/` beside the release profile is never picked in its place.

**A LAN mirror.** `COCKPIT_FIRMWARE_MIRROR`, a comma-separated list of base URLs, names local
copies of the release assets laid out as `<base>/<tag>/<asset>`. `fetch_prebuilt.py` tries each
before GitHub; a mirror that is down or lacks the tag costs a few seconds, and the download then
goes to GitHub. The archive is checked against its manifest either way.

Only the current release is kept published: a datestamped release is superseded as soon as the
next one is cut, and the old firmware archives and Docker tags are removed so nothing can quietly
fetch a stale release. The `VERSION` file ending in `-dev` — what a checkout of `main` carries — means
"the newest published release", so you get the current release rather than a 404.

> [!NOTE]
> The pipeline fetches the release firmware fresh on every run when the network allows; the cached
> copy is an offline fallback, not a fast path. This is deliberate — it removes the "flashed last
> week's firmware and was told nothing" failure. **Jazzy**, **Lyrical** and **Rolling** are all
> served by the same native firmware binary for every profile.

> [!WARNING]
> **`flash_mcu.py --prebuilt <profile>` does not fetch.** It flashes whatever is already in
> `firmware/prebuilt/<profile>/`, and in the Docker deployment that directory is a named volume
> (`cockpit-firmware`) that outlives `docker compose up --force-recreate`. Call it directly in a
> script of your own and you can flash an image downloaded several releases ago — on an ESP32
> that can mean a bootloader built for a larger flash than the module has, which boot-loops in
> the ROM before any banner appears. Run `python3 scripts/fetch_prebuilt.py <profile> --force`
> first, or go through the pipeline, which already does.
>
> `flash_mcu` prints the image's provenance immediately before writing:
> `built 2026-09-22T03:53:16Z from commit 420c8bf`. Keep that line — don't pipe the flasher
> through `tail`, because esptool's progress bar is long enough to push it out of view.

## Where your config lives

`~/linorobot2-config/` — one `<robot>_config.yaml` per robot, in a git repository the cockpit
creates and you own. That YAML is the single source of truth: the header, the URDF and the env
block are all generated from it. It is never inside this repo.

---

Next: [[Technical Details|Technical-Details]], or [[Troubleshooting|Troubleshooting]].
