# RobotOS Studio — Download & Install

Official desktop installers and auto-update manifests for **RobotOS Studio**.

## Quick Download

Go to the **[Latest Release](https://github.com/drsanti/robotos-studio-releases/releases/latest)** or use a direct installer link below:

| Platform | Architecture | Installer | Link |
| :--- | :--- | :--- | :--- |
| **Windows** | x64 (64-bit) | NSIS Setup *(recommended)* | [RobotOS.Studio_0.1.0_x64-setup.exe](https://github.com/drsanti/robotos-studio-releases/releases/download/v0.1.0/RobotOS.Studio_0.1.0_x64-setup.exe) |
| **Windows** | x64 (64-bit) | MSI Installer | [RobotOS.Studio_0.1.0_x64_en-US.msi](https://github.com/drsanti/robotos-studio-releases/releases/download/v0.1.0/RobotOS.Studio_0.1.0_x64_en-US.msi) |
| **macOS** | Apple Silicon (`arm64`) | DMG Disk Image | [RobotOS.Studio_0.1.0_aarch64.dmg](https://github.com/drsanti/robotos-studio-releases/releases/download/v0.1.0/RobotOS.Studio_0.1.0_aarch64.dmg) |

---

## How to Install

### Windows (10 / 11, x64)
1. Download **`RobotOS.Studio_0.1.0_x64-setup.exe`** (or `.msi`).
2. Double-click the installer to run it.
   - If **Windows SmartScreen** shows *"Windows protected your PC"*, click **More info** → **Run anyway**.
3. Follow the setup wizard and launch **RobotOS Studio** from the Start Menu or Desktop shortcut.

### macOS (Apple Silicon)
1. Download **`RobotOS.Studio_0.1.0_aarch64.dmg`**.
2. Open the `.dmg` file and drag **RobotOS Studio** into your **Applications** folder.
3. On first launch, if macOS Gatekeeper warns that the app cannot be verified:
   - Right-click **RobotOS Studio** in **Applications** → click **Open** → confirm **Open**, **or** run:
     ```bash
     xattr -dr com.apple.quarantine "/Applications/RobotOS Studio.app"
     ```

---

## Automatic Updates

Once installed, RobotOS Studio checks [`latest.json`](https://github.com/drsanti/robotos-studio-releases/releases/download/v0.1.0/latest.json) automatically and prompts you when a new version is available.

---

## Release Files Explained

You only need the installer for your OS (`-setup.exe`, `.msi`, or `.dmg`). The other files on the Releases page are used by the built-in updater:

- `latest.json` — update manifest read by the app
- `*.sig` — cryptographic update signatures
- `RobotOS.Studio.app.tar.gz` — macOS in-app auto-update archive
