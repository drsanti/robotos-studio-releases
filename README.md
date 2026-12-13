# RobotOS Studio — Download & Install

Official desktop installers, release notes, and auto-update manifests for **RobotOS Studio**.

## Quick Download (`v0.2.0`)

Go to the **[Latest Release (`v0.2.0`)](https://github.com/drsanti/robotos-studio-releases/releases/latest)** or use a direct installer link below:

| Platform | Architecture | Installer | Link |
| :--- | :--- | :--- | :--- |
| **macOS** | Apple Silicon (`arm64`) | 1-Line Terminal Installer *(recommended)* | See [macOS Install](#macos-apple-silicon) below |
| **macOS** | Apple Silicon (`arm64`) | DMG Disk Image | [RobotOS.Studio_0.2.0_aarch64.dmg](https://github.com/drsanti/robotos-studio-releases/releases/download/v0.2.0/RobotOS.Studio_0.2.0_aarch64.dmg) |
| **Windows** | x64 (64-bit) | NSIS Setup *(recommended)* | [RobotOS.Studio_0.2.0_x64-setup.exe](https://github.com/drsanti/robotos-studio-releases/releases/download/v0.2.0/RobotOS.Studio_0.2.0_x64-setup.exe) |
| **Windows** | x64 (64-bit) | MSI Installer | [RobotOS.Studio_0.2.0_x64_en-US.msi](https://github.com/drsanti/robotos-studio-releases/releases/download/v0.2.0/RobotOS.Studio_0.2.0_x64_en-US.msi) |

---

## What's New in `v0.2.0`

`v0.2.0` is a major milestone delivering end-to-end offline hardware readiness, multi-board USB sessions, host-driven TFT widgets & RGB565 image blitting, AI MCP screen drawing, and a refreshed Robotics & Digital Twin UI.

### Features Added
- **Unified Sidecar Architecture (`robotos-host` + `robotos`):** Renamed and consolidated the bundled daemon (`robotos-host` on `:7421`) and CLI (`robotos`) with automatic startup inside RobotOS Studio.
- **Bundled Firmware `v0.4.1-rc2` (`es3c28p` & `ws28p`):** Pre-packaged, SHA-256 verified firmware for both Mic+LED (`es3c28p`) and IMU+TFT (`ws28p`) ESP32-S3 boards for one-click offline flashing.
- **Multi-Board USB Sessions:** Connect and manage multiple ESP32-S3 boards simultaneously from the `Host :7421` status chip menu, with automatic board discovery showing human-readable board names (`ES3C28P (Mic + LED)`, `WS28P (IMU + TFT)`).
- **Official Python SDK (`robotos-studio-sdk`):** Installable Python client (`BoardClient`, `SimClient`, `TftCanvas`, `TouchButton`, `TouchEvent`, `MicEvent`) with live sensor-driven TFT widgets and `DRAW_BLIT` RGB565 image/buffer rendering.
- **MCP AI Screen Drawing:** Built-in MCP tools (`boards_list`, `board_tft_draw`, `board_tft_clear`, `board_tft_status`) supporting both safe-body (`canvasLocal`) and full-screen `320×240` (`fullscreen`) TFT rendering.
- **Native 60 FPS `droneTarget` Autopilot:** Smooth waypoint flight and IMU tilt-to-fly arbitration in the 3D Robotics & Digital Twin workspace.
- **Optional Zenoh Bridge Supervisor:** Toggleable Zenoh bridge directly from the `Host :7421` menu for distributed robotics messaging.
- **Robotics & Status Bar UI Refresh:**
  - Floating top-center frosted pill dock (`E-STOP`, `Focus`, `Follow`) in the Robotics viewport.
  - Consistent Lucide prefix icons on all Arbitration & Controls buttons and compact `Back Home` labeling.
  - Tightened left/right overlay panel top spacing and a symmetrically centered footer status bar with zero horizontal padding.

### Bug Fixes
- **Eliminated Duplicate `HOST` Tabs on TFT:** Fixed `ml-wire` `encode_ui_list()` to send `UI_OP_LIST (0x03)` instead of `UI_OP_CREATE (0x01)`.
- **Offline Board Handshake (`0.27s`):** Firmware now emits `BoardInfo (0x28)` immediately on every `TimeSync`, fixing offline USB detection when boards are not connected to Wi-Fi.
- **Full-Screen Host Takeover & Two-Way Double-Tap Toggle:** Added `DrawCmd mode = 3` (`320×240` full-screen takeover) backed by a 153 KB PSRAM framebuffer snapshot so double-tapping the touchscreen cleanly switches back and forth between Firmware UI and Host UI.
- **Transparent TFT Text & Silent Physical Buttons:** Fixed `DRAW_TEXT` background transparency (`bg == color` sentinel) and disabled unintended page-switching/click sounds on physical button short presses while keeping `KeyEvent (0x2C)` over USB and power long-press intact.
- **Reliable `DRAW_BLIT` Serial Framing:** Sized RGB565 tile blits (`16×16` per `DrawCmd`) to stay safely within the ~1 KiB COBS serial frame limit.
- **Localhost CORS Allowlist:** Allowed local web/workshop clients cleanly on `robotos-host :7421`.

---

## Next Milestones (Roadmap)

- **`v0.2.0` Windows (`windows-x86_64`) Installer:** Build and merge the Windows NSIS/MSI release artifacts into `v0.2.0` `latest.json` alongside `darwin-aarch64`.
- **Signed & Notarized Releases:** Apple Developer ID notarization (macOS) and Authenticode signing (Windows) to eliminate Gatekeeper / SmartScreen prompts.
- **Multi-Robot Zenoh Fleet Orchestration:** Live multi-agent telemetry, topic graph visualization, and coordinated swarm control across physical boards and 3D twins.
- **Wi-Fi OTA Firmware Updates:** Wireless firmware flashing and version diagnostics alongside USB `espflash`.
- **Expanded Board & Flow Graph Ecosystem:** Additional ESP32-S3 / actuator board profiles, Flow & Automation nodes, and workshop lab templates.

---

## How to Install

### macOS (Apple Silicon)
**Recommended — 1-line installer** (downloads `v0.2.0`, installs to `/Applications`, and clears the Gatekeeper quarantine flag):
```bash
curl -fsSL https://raw.githubusercontent.com/drsanti/robotos-studio/main/scripts/install-macos.sh | sh
```

**Manual `.dmg` install:**
1. Download **`RobotOS.Studio_0.2.0_aarch64.dmg`**.
2. Open the `.dmg` file and drag **RobotOS Studio** into your **Applications** folder.
3. On first launch, if macOS Gatekeeper warns that the app cannot be verified, run:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/RobotOS Studio.app"
   ```

### Windows (10 / 11, x64)
1. Download **`RobotOS.Studio_0.2.0_x64-setup.exe`** (or `.msi`).
2. Double-click the installer to run it.
   - If **Windows SmartScreen** shows *"Windows protected your PC"*, click **More info** → **Run anyway**.
3. Follow the setup wizard and launch **RobotOS Studio** from the Start Menu or Desktop shortcut.

---

## Automatic Updates

Once installed, RobotOS Studio checks [`latest.json`](https://github.com/drsanti/robotos-studio-releases/releases/latest/download/latest.json) automatically and prompts you when a new version is available.

---

## Release Files Explained

You only need the installer for your OS (`-setup.exe`, `.msi`, or `.dmg`). The other files on the Releases page are used by the built-in updater:

- `latest.json` — cross-platform update manifest read by the app
- `*.sig` — cryptographic update signatures
- `RobotOS.Studio.app.tar.gz` — macOS in-app auto-update archive
