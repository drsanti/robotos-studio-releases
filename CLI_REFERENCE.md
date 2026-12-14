# RobotOS CLI Reference (`robotos`)

`robotos` lets you inspect, configure, and control RobotOS ESP32-S3 boards, headless `robotos-host`, MCP integrations, 3D scenes, firmware flashing, Flow Lab graphs, and Zenoh topics directly from the terminal—with or without the RobotOS Studio desktop GUI open.

---

## Quick Start (Headless CLI & Multi-Board)

- **No GUI required**: Any `robotos` command (`board`, `sys`, `wifi`, `ble`, etc.) automatically locates `robotos-host` (sibling binary, `PATH`, or your installed **RobotOS Studio** folder) and starts it headless in the background on `http://127.0.0.1:7421`.
- **Multiple boards**: Pass `--port <PORT_OR_BOARD_ID>` (e.g. `COM5`, `COM17`, `ws28p@COM17`) to any `board`, `sys`, `wifi`, or `ble` command, or switch the active board with `robotos board connect <PORT>`.

```powershell
# 1. Discover which board is on each USB port
robotos board list
robotos board ports

# 2. Connect to a board (or target directly with --port)
robotos board connect COM17
robotos sys --port COM5 info
```

---

## 1. Headless Host (`robotos host`)

Manage the local `robotos-host` background service (`http://127.0.0.1:7421`).

```powershell
robotos host status     # Check if running and show binary path
robotos host start      # Start headless robotos-host in background
robotos host stop       # Stop local robotos-host
```

Global option: `--url <URL>` (overrides `ROBOTOS_HOST_URL`).

---

## 2. Board Discovery, Peripherals & TFT Pages (`robotos board`)

Global options: `--url <URL>`, `--port <PORT>` (e.g. `COM17` or `ws28p@COM17`).

| Command | Description | Example |
| :--- | :--- | :--- |
| `board list [--json]` | List connected boards & probe unconnected USB boards | `robotos board list` |
| `board ports [--json]` | List serial ports with detected board model & firmware | `robotos board ports` |
| `board connect <target> [--baud 921600]` | Connect to serial port (`COM17`) or BLE (`ble:<id>`) | `robotos board connect COM17` |
| `board disconnect` | Disconnect the active board | `robotos board disconnect` |
| `board role <role> [--board-id <id>]` | Assign fleet role (`voice_command`, `imu_controller`, `telemetry`) | `robotos board role imu_controller` |
| `board page list [--json]` | List available TFT pages and active page | `robotos board page list` |
| `board page next` | Switch to the next TFT dashboard page | `robotos board page next` |
| `board page prev` | Switch to the previous TFT dashboard page | `robotos board page prev` |
| `board page set <name_or_index>` | Jump to a TFT page by name (`MIC`, `IMU`, `NET`) or index | `robotos board page set MIC` |
| `board tft <title> [line1] [--line2 ...] [--color #22c55e]` | Draw a status card on the TFT (`HOST` canvas) | `robotos board tft "READY" "System OK"` |
| `board tft-clear` | Clear the TFT screen | `robotos board tft-clear` |
| `board beep [--freq 880] [--duration-ms 180]` | Play a speaker tone | `robotos board beep --freq 1000` |
| `board led [--color #22c55e] [--off]` | Set onboard RGB LED color or turn off | `robotos board led --color #3b82f6` |
| `board imu [--json]` | Read latest 6-axis IMU sample | `robotos board imu --json` |

---

## 3. System Info, Parameters, RTC & Splash (`robotos sys`)

Global options: `--url <URL>`, `--port <PORT>`.

| Command | Description | Example |
| :--- | :--- | :--- |
| `sys info [--json]` | Show MAC, UUID, IP, uptime, firmware, heap, and key parameters | `robotos sys info` |
| `sys param get <name> [--json]` | Read a runtime parameter (`mic.gain`, `disp.bl`, `sfx.vol`, `robot.id`, `rtc.time`, `ui.page`, `ui.pages`, `ui.splash`) | `robotos sys param get mic.gain` |
| `sys param set <name> <value>` | Write a runtime parameter (persists NVS-backed keys across reboots) | `robotos sys param set mic.gain 85` |
| `sys rtc get [--json]` | Read battery-backed RTC time in UTC ISO-8601 (`ws28p`) | `robotos sys rtc get` |
| `sys rtc set <YYYY-MM-DDTHH:MM:SSZ>` | Set battery-backed RTC time in UTC ISO-8601 | `robotos sys rtc set 2026-12-14T08:00:00Z` |
| `sys rtc sync` | Sync board RTC to this computer's current UTC clock | `robotos sys rtc sync` |
| `sys splash show [duration_ms]` | Show boot splash (`duration_ms` optional, e.g. `1500` = 1.5 s; omit to hold until `hide`) | `robotos sys splash show 1500` |
| `sys splash hide` | Hide boot splash and repaint dashboard | `robotos sys splash hide` |
| `sys splash status` | Check whether boot splash is active (`1` or `0`) | `robotos sys splash status` |
| `sys reboot [--delay-ms 250]` | Reboot the board cleanly | `robotos sys reboot` |

---

## 4. Wi-Fi Configuration (`robotos wifi`)

Global options: `--url <URL>`, `--port <PORT>`.

| Command | Description | Example |
| :--- | :--- | :--- |
| `wifi status [--json]` | Show Wi-Fi state, SSID, RSSI, IP, and Zenoh link status | `robotos wifi status` |
| `wifi set <ssid> <password> [--security ...] [--zenoh-peer ...]` | Save Wi-Fi credentials & security (`wpa2`, `wpa3`, `open`, etc.) | `robotos wifi set TERNION 111122134 --security wpa2` |
| `wifi enable [--off]` | Enable or disable Wi-Fi radio (persisted to NVS) | `robotos wifi enable` |
| `wifi reconnect` | Trigger immediate Wi-Fi reconnect using stored credentials | `robotos wifi reconnect` |

---

## 5. Bluetooth Low Energy (`robotos ble`)

Global options: `--url <URL>`, `--port <PORT>`.

| Command | Description | Example |
| :--- | :--- | :--- |
| `ble scan [--json]` | Scan nearby RobotOS boards advertising BLE NUS | `robotos ble scan` |
| `ble connect <target>` | Connect wirelessly via BLE (`ble:<id>` or device name) | `robotos ble connect ble:ws28p` |
| `ble status [--json]` | Show BLE enabled, `imu_hz`, RSSI, rx/tx bytes, dropped | `robotos ble status` |
| `ble enable [--off]` | Enable or disable BLE (persisted to NVS for next boot) | `robotos ble enable` |
| `ble imu-hz <0\|10\|20\|25\|50>` | Set BLE IMU streaming rate in Hz (`0` disables) | `robotos ble imu-hz 25` |

---

## 6. MCP Client Setup (`robotos mcp`)

Manage RobotOS Studio MCP configuration (`http://127.0.0.1:7421/robotos/mcp` or `robotos-host --mcp`) for AI clients (Claude Desktop, Cursor, Antigravity, Codex, etc.).

```powershell
robotos mcp check       # Check MCP server health, tools, and AI client registrations (alias: status)
robotos mcp add         # Register RobotOS Studio MCP in AI client config(s)
robotos mcp remove      # Remove RobotOS Studio MCP from AI client config(s)
```

---

## 7. Firmware Flashing (`robotos flash`)

```powershell
robotos flash list      # List bundled and cached RobotOS firmware packages
robotos flash run       # Flash firmware onto a connected ESP32-S3 board
```

---

## 8. Flow Lab, Edge-ML & Zenoh (`robotos flow`, `live`, `zenoh`)

- **Flow Lab (`robotos flow`)**: `flow status`, `flow palette`, `flow deploy`
- **Live Edge-ML (`robotos live`)**: `live start`, `live stop`, `live infer`
- **Zenoh Bus (`robotos zenoh`)**: `zenoh status`, `zenoh start`, `zenoh stop`, `zenoh topics`, `zenoh pub`

---

## 9. 3D Scene & Simulation (`robotos scene`)

Control RobotOS Studio 3D scenes (`--studio-url <URL>`):
- `scene state`, `scene machines`, `scene target <warehouse|drone|wheeled_car|robot_arm>`, `scene mode <manual|external>`
- `scene camera <orbit|chase|follow|fpv|topdown>`, `scene focus`, `scene asset <id>`
- `scene pause`, `scene resume`, `scene reset`, `scene estop`, `scene clear-stop`
- `scene drone`, `scene drive`, `scene arm`, `scene obstacle`, `scene anim`, `scene part`, `scene lights`, `scene renderer`, `scene env`, `scene cmd`

---

## 10. RobotOS Mesh, Recordings & Project Tooling

- **Mesh discovery & inspection**: `node`, `topic`, `service`, `param`, `lifecycle`, `action`, `presence`, `doctor`, `version`
- **Recordings**: `record`, `play`, `bag`
- **App workflow**: `new`, `build`, `run`, `package`, `bridge`, `ui`, `axes`
