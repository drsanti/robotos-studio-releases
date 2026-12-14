# RobotOS Studio — Download & Install

Official desktop installers, release notes, and auto-update manifests for **RobotOS Studio**.

## Quick Download (`v0.3.0`)

Go to the **[Latest Release (`v0.3.0`)](https://github.com/drsanti/robotos-studio-releases/releases/latest)** or use a direct installer link below:
> **Headless CLI & MCP:** See the **[RobotOS CLI Reference (`CLI_REFERENCE.md`)](CLI_REFERENCE.md)** for `robotos` command-line usage and **[RobotOS Studio MCP Reference (`MCP_REFERENCE.md`)](MCP_REFERENCE.md)** for AI client integration (`51` tools).

| Platform | Architecture | Installer | Link |
| :--- | :--- | :--- | :--- |
| **macOS** | Apple Silicon (`arm64`) | 1-Line Terminal Installer *(recommended)* | See [macOS Install](#macos-apple-silicon) below |
| **macOS** | Apple Silicon (`arm64`) | DMG Disk Image | [RobotOS.Studio_0.3.0_aarch64.dmg](https://github.com/drsanti/robotos-studio-releases/releases/download/v0.3.0/RobotOS.Studio_0.3.0_aarch64.dmg) |
| **Windows** | x64 (64-bit) | NSIS Setup *(recommended)* | [RobotOS.Studio_0.3.0_x64-setup.exe](https://github.com/drsanti/robotos-studio-releases/releases/download/v0.3.0/RobotOS.Studio_0.3.0_x64-setup.exe) |
| **Windows** | x64 (64-bit) | MSI Installer | [RobotOS.Studio_0.3.0_x64_en-US.msi](https://github.com/drsanti/robotos-studio-releases/releases/download/v0.3.0/RobotOS.Studio_0.3.0_x64_en-US.msi) |

---

## What's New in `v0.3.0`

`v0.3.0` introduces **visual live data-flow diagrams** across the entire Studio, **Fleet Mission Control & Zenoh Topic Inspector**, **5 new Flow Lab nodes**, **mutually exclusive 3-way Robotics arbitration**, and a clean **`robotos-*` Rust workspace architecture**.

### Features Added
- **Fleet Mission Control & Live Zenoh Inspector (`Host :7421` → `Fleet Roles & Zenoh Topics…`):**
  - 4-card live KPI strip (`Boards Online`, `Active Topics`, `Total Messages`, `Zenoh Bridge`).
  - Interactive **Live Fleet Topology** SVG showing physical boards (`ES3C28P`, `WS28P`) → `robotos-host :7421 · Zenoh Bus` → `3D Digital Twin`, `MCP & Workshop`, `Flow & SDK`, with animated signal wires and click-to-filter topic selection.
  - 2-column **Hardware Board Cards** with role binding (`Voice & Alert`, `IMU Controller`, `TFT HUD`, `Sensor Node`), one-click **`TFT`** ping, **`Beep`** speaker check, and **`+ Connect` / `Disconnect`**.
  - Live **Zenoh Topic Stream** with JSON formatting and 1-click **Quick Publish Presets** (`Ping Fleet`, `Mission Ready`, `TFT Alert`).
- **Reusable Live Data-Flow Node Graphs (`StudioFlowDiagram`) + Dock/Undock Floating Windows:**
  - Interactive theme-aware node graphs embedded in **Robotics Arbitration Control Flow**, **Edge-ML Live Inference Pipeline**, **MCP AI Control Flow**, and **Firmware Flash Pipeline**.
  - Every diagram includes an **Undock (`Maximize2`)** icon button to pop out into a **draggable, resizable floating window** and a **Dock (`Minimize2`)** button to snap it back.
- **3-Way Mutually Exclusive Robotics Controller UX:**
  - `Manual`, `ESP32-S3 IMU Drive`, and `Python SDK` are now strictly mutually exclusive — only one active controller highlights green at a time, synchronized 1-to-1 with the `CONTROL FLOW` graph.
- **Flow & Automation Lab Expansion:**
  - Added **`TftWidgetSink`**, **`BoardRouter`**, **`ZenohPub`**, **`ZenohSub`**, and **`McpAction`** catalog nodes, plus live board SFX/TFT execution hooks on `BuzzerSink` and `TftTextSink`.
- **Clean `robotos-*` Rust Workspace Architecture:**
  - Split `ml-wire` into **`robotos-wire`** (pure Rust COBS/board protocol, zero C build deps) + **`robotos-ml`** (Goertzel Mel DSP + DS-CNN FFI), and renamed `ml-project` / `ml-flash` / `ml-record` / `studio-host` to **`robotos-*`**.
- **Bundled Firmware `v0.4.1-rc2` (`es3c28p` & `ws28p`):**
  - Pre-packaged offline flashing with transparent `DRAW_TEXT`, `0.27s` offline `BoardInfo` handshake, `DrawCmd mode = 3` full-screen `320×240` takeover + PSRAM snapshot two-way double-tap toggle, and `DRAW_BLIT` RGB565 images.

### Bug Fixes
- Eliminated confusing dual-active green state between `Manual` and `ESP32-S3 IMU Drive`.
- Centered footer status bar with `0px` horizontal padding and fixed tight tab spacing in the Fleet Inspector.
- Fixed `unused_mut` macOS compiler warnings in `robotos-host` and a pre-existing `ProjectLabel` unit test in `robotos-project`.
- Cleaned up frontend UI/error strings from `studio-host` to `robotos-host` while preserving backward-compatible project schemas.

---

## Next Milestones (`v0.4.0` Roadmap)

- **`v0.3.0` Windows (`windows-x86_64`) Installer Merge:** Build and merge Windows NSIS/MSI artifacts into `v0.3.0` `latest.json` alongside `darwin-aarch64`.
- **Wi-Fi Board Link & OTA Firmware Updates:** Wireless ESP32-S3 discovery, streaming, and OTA flashing without USB cables.
- **Signed & Notarized Releases:** Apple Developer ID notarization (macOS) and Windows Authenticode signing.
- **New Hardware Board Profiles:** Motor/servo/arm controller boards and expanded Flow Lab templates.

---

## How to Install

### macOS (Apple Silicon)
**Recommended — 1-line installer** (downloads latest release, installs to `/Applications`, and clears Gatekeeper quarantine):
```bash
curl -fsSL https://raw.githubusercontent.com/drsanti/robotos-studio/main/scripts/install-macos.sh | sh
```

**Manual `.dmg` install:**
1. Download **`RobotOS.Studio_0.3.0_aarch64.dmg`**.
2. Open the `.dmg` file and drag **RobotOS Studio** into your **Applications** folder.
3. On first launch, if macOS Gatekeeper warns that the app cannot be verified, run:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/RobotOS Studio.app"
   ```

### Windows (10 / 11, x64)
1. Download **`RobotOS.Studio_0.3.0_x64-setup.exe`** (or `.msi`).
2. Double-click the installer to run it (if SmartScreen prompts, click **More info** → **Run anyway**).
3. Launch **RobotOS Studio** from the Start Menu or Desktop shortcut.

---

## Automatic Updates

RobotOS Studio checks [`latest.json`](https://github.com/drsanti/robotos-studio-releases/releases/latest/download/latest.json) automatically and prompts you when a new version is available.
