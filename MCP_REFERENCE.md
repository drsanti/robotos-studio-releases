# RobotOS Studio MCP Reference (`51` tools)

**RobotOS Studio** includes a built-in Model Context Protocol (MCP) server (`robotos-host`) so AI clients—such as **Claude Desktop**, **Cursor**, **Antigravity**, and **Codex**—can inspect and control 3D scenes (Quadrotor Drone, 6-DOF Robot Arm) and connected ESP32-S3 hardware boards (`es3c28p`, `ws28p`).

---

## Connection & Setup

- **HTTP / Streamable MCP endpoint**: `http://127.0.0.1:7421/robotos/mcp`
- **Stdio MCP command**: `robotos-host --mcp`
- **Quick CLI setup**:
  ```powershell
  robotos mcp check    # Verify MCP server & client registrations
  robotos mcp add      # Auto-register in Claude / Cursor / Antigravity / Codex
  robotos mcp remove   # Remove registrations
  ```
- **JSON config (HTTP)**:
  ```json
  {
    "mcpServers": {
      "robotos-studio": {
        "url": "http://127.0.0.1:7421/robotos/mcp"
      }
    }
  }
  ```
- **JSON config (Stdio)**:
  ```json
  {
    "mcpServers": {
      "robotos-studio": {
        "command": "robotos-host",
        "args": ["--mcp"]
      }
    }
  }
  ```

> **Multiple boards**: Most `board_*` tools accept an optional `port` argument (e.g. `"COM17"`, `"/dev/cu.usbmodem..."`, or `"ws28p@COM17"`). When `port` is omitted, the active connected board is targeted.

---

## 1. 3D Scene, Safety & Simulation (`14` tools)

### Scene & Safety (`6`)

| Tool | Arguments | Description |
| :--- | :--- | :--- |
| `get_sim_state` | — | Read current 3D scene state, Drone/Arm telemetry, and E-STOP status |
| `scene_list_entities` | — | List active simulation entities and connected hardware providers |
| `scene_set_camera` | `preset` | Select a 3D camera preset (`orbit`, `top`, `side`, `follow`) |
| `scene_set_lighting` | `preset` | Adjust 3D lighting preset (`studio`, `daylight`, `night`) |
| `emergency_stop` | `reason` | Immediately halt all 3D motion, latch E-STOP, and alert `ws28p` TFT/speaker if connected |
| `clear_emergency_stop` | — | Clear the software E-STOP latch after verifying workspace safety |

### 3D Quadrotor Drone (`4`)

| Tool | Arguments | Description |
| :--- | :--- | :--- |
| `drone_takeoff` | `altitude_m` | Arm and take off to a safe altitude (`0.2` .. `5.0` m) |
| `drone_move_to` | `x`, `y`, `z` | Fly to Cartesian coordinates (`x`, `y_forward`, `z_altitude`) within safety bounds |
| `drone_velocity` | `vx`, `vy`, `vz`, `yaw_rate` | Send live velocity (`vx` right/left, `vy` forward/back, `vz` up/down, `yaw_rate` rad/s) |
| `drone_land` | — | Land safely to `z = 0` |

### 6-DOF Robot Arm (`4`)

| Tool | Arguments | Description |
| :--- | :--- | :--- |
| `arm_set_joints` | `gripper`, `j1`, `j2`, `j3`, `j4`, `j5`, `j6` | Move to target joint angles (degrees) + gripper (`0..1`) |
| `arm_move_pose` | `gripper`, `x`, `y`, `z` | Move end-effector to Cartesian pose `(x, y, z)` in meters |
| `arm_grip` | `open_amount` | Control gripper (`0.0` = closed, `1.0` = fully open) |
| `arm_preset_pose` | `pose` | Move to named preset (`home`, `ready`, `pick_approach`, `place`) |

---

## 2. ESP32-S3 Board Connection, Peripherals & TFT (`37` tools)

> Hardware tools are exposed when `robotos-host` has a board connected (or via `board_connect`).

### Board Management & Roles (`4`)

| Tool | Arguments | Description |
| :--- | :--- | :--- |
| `boards_list` | — | List connected boards with `boardId`, `port`, model (`es3c28p`/`ws28p`), firmware, and capabilities |
| `board_connect` | `port`, `baud` | Connect to a USB serial port (e.g. `COM17`, `/dev/cu.usbmodem...`) or `ble:<id>` |
| `board_disconnect` | — | Disconnect the active serial/BLE connection |
| `board_set_role` | `role`, `boardId`, `port` | Assign fleet role (`voice_command`, `imu_controller`, `telemetry`, etc.) |

### TFT Display, Pages & Splash (`7`)

| Tool | Arguments | Description |
| :--- | :--- | :--- |
| `board_tft_status` | `title`, `line1`, `line2`, `color_hex`, `port` | Display a formatted status card on the 320x240 TFT |
| `board_tft_draw` | `ops`, `mode`, `fullscreen`, `port` | Draw custom widgets, shapes, text, or RGB565 image tiles (`fullscreen=true` for 320x240 takeover) |
| `board_tft_clear` | `port` | Clear the TFT screen to black |
| `board_page_list` | `port` | List available TFT dashboard pages and active page |
| `board_page_set` | `page`, `port` | Switch TFT page (`next`, `prev`, name like `MIC`/`IMU`/`NET`, or 0-based index) |
| `board_splash_show` | `durationMs`, `port` | Show ROBOTOS boot splash screen (`durationMs` optional; `0`/omitted stays until hidden) |
| `board_splash_hide` | `port` | Hide boot splash screen and repaint dashboard |

### System Info, Parameters, RTC & Reboot (`7`)

| Tool | Arguments | Description |
| :--- | :--- | :--- |
| `board_sys_info` | `port` | Read MAC, UUID, IP, uptime, firmware, heap, reset reason, backlight, mic gain, speaker volume |
| `board_param_get` | `name`, `port` | Read a runtime parameter (`robot.id`, `disp.bl`, `mic.gain`, `sfx.vol`, `rtc.time`, `ui.page`, etc.) |
| `board_param_set` | `name`, `value`, `port` | Set a runtime parameter (persists NVS-backed keys across reboots) |
| `board_rtc_get` | `port` | Read battery-backed RTC time in UTC ISO-8601 (`ws28p` PCF85063) |
| `board_rtc_set` | `time`, `port` | Set battery-backed RTC time (`YYYY-MM-DDTHH:MM:SSZ`) |
| `board_rtc_sync` | `port` | Sync board RTC to host computer's current UTC clock |
| `board_reboot` | `delayMs`, `port` | Reboot the connected board cleanly |

### Sensors, LED & Audio (`3`)

| Tool | Arguments | Description |
| :--- | :--- | :--- |
| `board_read_imu` | — | Read latest 6-axis IMU sample from `ws28p` |
| `board_led_set` | `r`, `g`, `b`, `color`, `on` | Set onboard RGB LED (`r/g/b` `0..40`, hex `#22c55e`, or `on=false`) |
| `board_speaker_alarm` | `pattern`, `port` | Play audio pattern (`ok`, `warn`, or `estop`) on `ws28p` speaker |

### Wi-Fi & BLE (`7`)

| Tool | Arguments | Description |
| :--- | :--- | :--- |
| `board_wifi_status` | — | Read Wi-Fi state, SSID, RSSI, IP, and Zenoh link status |
| `board_wifi_config` | `ssid`, `password`, `security`, `connect`, `port` | Configure Wi-Fi SSID, password, security (`wpa2`/`wpa3`/`open`), and optional Zenoh peer |
| `board_wifi_ctl` | `enable`, `reconnect`, `port` | Enable/disable Wi-Fi radio (NVS) or trigger immediate reconnect |
| `board_ble_scan` | `timeoutMs` | Scan nearby boards advertising RobotOS BLE NUS |
| `board_ble_connect` | `target` | Connect wirelessly to a BLE board (`ble:<id>` or advertised name) |
| `board_ble_status` | — | Read BLE status (`enabled`, `imu_hz`, RSSI, rx/tx bytes, dropped, transport) |
| `board_ble_config` | `enabled`, `imuHz`, `port` | Enable/disable BLE on next boot or set live BLE IMU rate (`0\|10\|20\|25\|50` Hz) |

### Zenoh Bus, Firmware Flash, Flow Lab & Edge-ML (`9`)

| Tool | Arguments | Description |
| :--- | :--- | :--- |
| `zenoh_bridge_status` | — | Read Zenoh bridge status (`running`, `pid`, `endpoint`, `stats`) |
| `zenoh_bridge_start` | `endpoint` | Start the local Zenoh bridge/router process |
| `zenoh_topics_list` | — | List active Zenoh topics on the RobotOS Host bus |
| `zenoh_publish` | `topic`, `payload` | Publish a JSON payload to a Zenoh topic |
| `board_list_firmwares` | `board` | List bundled and cached RobotOS firmware images |
| `board_flash_firmware` | `board`, `confirm`, `imageDir`, `port` | Flash RobotOS firmware onto a connected board (`confirm=true` required) |
| `graph_status` | — | Read deployed Flow Lab graph hash and status |
| `graph_deploy` | `chain` | Deploy a Flow Lab graph chain to the connected board |
| `board_read_inference` | — | Read latest Edge-ML classification inference event |
