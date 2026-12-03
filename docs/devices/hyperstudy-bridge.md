---
sidebar_position: 2
title: HyperStudy Bridge
---

import { BridgeDownload } from '@site/src/components/GitHubDownload';

# HyperStudy Bridge

A unified, high-performance desktop application for bridging HyperStudy web experiments with research hardware devices.

## Overview

HyperStudy Bridge provides a reliable, low-latency communication layer between the HyperStudy web application and various research devices. Built with Tauri and Rust for maximum performance and minimal resource usage, it serves as the central hub for all device integrations.

The Bridge runs locally on your research computer and creates a WebSocket server that the HyperStudy web application connects to, enabling real-time communication with connected hardware.

## Features

- **High Performance**: Sub-millisecond latency for time-critical operations
- **Multi-Device Support**: Simultaneous connection to multiple device types
- **Auto-Reconnection**: Resilient connection management with automatic recovery
- **Real-Time Monitoring**: Live status dashboard for all connected devices
- **Secure**: Local-only connections with sandboxed architecture
- **Cross-Platform**: macOS, Windows, and Linux

## Supported Devices

| Device | Type | Connection | Status |
|--------|------|------------|--------|
| [HyperStudy TTL](/devices/hyperstudy-ttl) | TTL Pulse Generator | USB Serial | Supported |
| Kernel Flow2 | fNIRS | TCP Socket | Supported |
| [Pupil Labs Neon](/devices/pupil-neon) | Eye Tracker | REST API + LSL (mDNS discovery) | Supported |
| [EyeLink 1000 Plus](/devices/eyelink) | Eye Tracker | Ethernet (TCP) | Supported* |
| [FRENZ Brainband](/devices/frenz) | EEG headband | Bluetooth (openfrenz) or Earable SDK, published over LSL | Supported |
| Lab Streaming Layer | Various | LSL Protocol | Supported |

_*Requires the [SR Research EyeLink Developers Kit](/devices/eyelink#installing-the-eyelink-developers-kit) installed on the Bridge machine._

## Installation

Download the latest release for your platform:

<BridgeDownload />

### Updating

Bridges from v0.8.22 check for updates on launch and install them in-app. Older installs must be updated by hand: download the current release and install it over the old one. Version 0.8.27 or later is required for the Neon phone pinning and recording safeguards described below.

### Post-Install Steps

**macOS:**
1. Open the downloaded DMG file and drag HyperStudy Bridge to your Applications folder
2. On first launch, if macOS shows a security warning, right-click the app and select "Open"
3. The app is signed and notarized by Apple for security
4. Grant permissions when prompted:
   - **Serial Port Access**: Required for TTL device communication
   - **Network Access**: Required for device connections

**Windows:**
1. Run the downloaded MSI installer
2. Windows may show a SmartScreen warning on first run — click "More info" then "Run anyway"

**Linux:**
1. Make the AppImage executable: `chmod +x HyperStudy-Bridge-*.AppImage`
2. Run the AppImage directly: `./HyperStudy-Bridge-*.AppImage`

## Configuration

### Bridge Settings

Settings are stored in:
- **macOS**: `~/Library/Application Support/hyperstudy-bridge/`
- **Windows**: `%APPDATA%\hyperstudy-bridge\`
- **Linux**: `~/.config/hyperstudy-bridge/`

Example configuration:

```json
{
  "bridge": {
    "port": 9000,
    "autoConnect": true
  },
  "devices": {
    "ttl": {
      "port": "/dev/tty.usbmodem1234",
      "baudRate": 115200
    },
    "kernel": {
      "ip": "192.168.1.100",
      "port": 6767
    }
  }
}
```

### Device Configuration

Each device type has its own configuration panel in the Bridge GUI:

**TTL Device:**
- Serial port selection (auto-detected by USB VID/PID)
- Baud rate (default: 115200)
- Pulse duration (default: 10ms, range 1–10000ms)
- Connection timeout settings

**Kernel Flow2:**
- IP address of Kernel acquisition computer
- Port (default: 6767)
- Event categories to forward

**Pupil Labs Neon:**
- **Find phones**: lists every Neon Companion phone on the network with its name, hardware id, IP, battery and recording state; **Use this phone** pins the Bridge to that phone's hardware id
- Companion URL (optional): a fixed `ip:port` fallback for networks without multicast; a pinned phone is always resolved by id first
- Gaze data streaming options

See [Pupil Labs Neon](/devices/pupil-neon#connecting-to-the-right-phone) for why pinning matters when more than one phone is on the network.

**EyeLink 1000 Plus:**
- IP address of EyeLink Host PC (default: `100.1.1.1`)
- Sample rate (250, 500, 1000, or 2000 Hz)
- Display width/height for gaze coordinate mapping
- Requires [EyeLink Developers Kit](/devices/eyelink#installing-the-eyelink-developers-kit) installed separately

**LSL Streams:**
- Stream name patterns to discover
- Outlet configuration

## Usage

### Basic Workflow

1. **Launch the Bridge** before starting your experiment
2. **Configure Devices** using the GUI interface
3. **Connect Devices** by clicking "Connect All" or individual device buttons
4. **Verify Status** - all required devices should show green status
5. **Start Experiment** - the Bridge handles all communication automatically

### Device Identity and Safeguards

Since v0.8.27 the Bridge reports *which* hardware is behind each connection and refuses operations that would affect someone else's device:

- **Identity in every status.** Connect, status and send responses — and the status broadcasts every connected client receives — carry the Neon phone's hardware id, name, IP, battery level and recording state. HyperStudy uses this in its pre-flight check.
- **Pinned phones.** A Pupil connection can be pinned to a phone's hardware id; a different phone answering is refused (`wrong_device`) instead of silently used.
- **Recording ownership.** The Bridge refuses to stop or cancel a Neon recording it did not start (`recording_not_owned`) and reports `phone_busy` when asked to start while the phone is already recording. Recording start waits until the phone confirms the recording is active.
- **Independent device queues.** Each device's commands run in arrival order on their own queue, so a slow Kernel connect or a Neon status probe never delays a TTL pulse or another device's markers.
- **Kernel auto-reconnect.** A marker sent to a Kernel Flow2 that lost its connection reconnects it first using the last known configuration, unless an explicit connect is already in progress.
- **Reconnect-safe.** A HyperStudy page that reloads and reconnects cannot be undone by the old connection's late commands; the Bridge app's own Disconnect and Reset buttons follow the same rule and are broadcast to connected clients.

**Error codes** returned in the `code` field of error responses:

| Code | Meaning |
|------|---------|
| `wrong_device` | A phone other than the pinned one answered |
| `device_not_found` | The pinned phone is not on the network |
| `phone_busy` | The phone is already recording |
| `recording_not_owned` | The active recording was not started by this Bridge |
| `communication_error` | The device could not be reached or its status could not be read |

### Finding Your Bridge IP Address

Participants need the Bridge's IP address to connect during experiments:

1. The Bridge displays its IP address and port in the status bar
2. Alternatively, find your IP:
   - **macOS**: Open Terminal and run `ifconfig | grep "inet "`
   - **Windows**: Open Command Prompt and run `ipconfig`
   - **Linux**: Run `ip addr` or `hostname -I`

### WebSocket Protocol

The Bridge exposes a WebSocket server on port 9000 (configurable). Connect using:

```javascript
const ws = new WebSocket('ws://192.168.1.100:9000');
```

**Message Format:**

```javascript
// Send command to device
{
  "type": "command",
  "device": "ttl",
  "action": "send",
  "payload": { "command": "PULSE" }
}

// Receive data from device
{
  "type": "data",
  "device": "kernel",
  "payload": { /* device-specific data */ },
  "timestamp": 1634567890123
}
```

## Architecture

```
┌─────────────────┐     WebSocket      ┌──────────────┐
│   HyperStudy    │◄──────:9000───────►│    Bridge    │
│   Web App       │                     │   Server     │
└─────────────────┘                     └──────┬───────┘
                                               │
                    ┌──────────────┬────────────┼────────────┬──────────────┐
                    │              │            │            │              │
              ┌─────▼─────┐ ┌─────▼────┐ ┌────▼────┐ ┌─────▼─────┐ ┌─────▼─────┐
              │    TTL    │ │  EyeLink │ │ Kernel  │ │  Pupil    │ │    LSL    │
              │  Serial   │ │   FFI    │ │   TCP   │ │    WS     │ │  Streams  │
              └─────┬─────┘ └─────┬────┘ └────┬────┘ └─────┬─────┘ └─────┬─────┘
                    │             │            │            │              │
              ┌─────▼─────┐ ┌────▼─────┐ ┌───▼─────┐ ┌────▼─────┐ ┌─────▼─────┐
              │ TTL Device│ │ EyeLink  │ │  Flow2  │ │   Neon   │ │ LSL-based │
              └───────────┘ │ 1000 Plus│ └─────────┘ └──────────┘ │  Devices  │
                            └──────────┘                          └───────────┘
```

## Performance

| Metric | Target | Typical |
|--------|--------|---------|
| TTL Latency | &lt;1ms | 0.5ms |
| Message Throughput | &gt;1000/sec | 1500/sec |
| Memory Usage | &lt;100MB | 45MB |
| CPU Usage (idle) | &lt;5% | 2% |
| Startup Time | &lt;2sec | 1.2sec |

## Troubleshooting

### Connection Issues

**Cannot connect from HyperStudy:**
- Verify the Bridge is running and shows "Server running on port 9000"
- Check that both devices are on the same network
- Ensure firewall allows connections on port 9000
- Try using the Bridge computer's IP address directly

**Port already in use:**
```bash
# Find process using port 9000
lsof -i :9000

# Kill process if needed (use with caution)
kill -9 <PID>
```

### Device Issues

**Serial port access denied (macOS/Linux):**
```bash
# Add user to dialout group (Linux)
sudo usermod -a -G dialout $USER

# Check port permissions (macOS)
ls -la /dev/tty.*
```

**Device not detected:**
1. Verify device is powered on and connected
2. Check device appears in system (System Information on macOS)
3. Try unplugging and reconnecting the device
4. Restart the Bridge application

**Neon: wrong phone, phone busy, or markers failing:** see the [Pupil Labs Neon troubleshooting](/devices/pupil-neon#troubleshooting) section.

### Logging

View Bridge logs for debugging:
- **macOS**: `~/Library/Logs/hyperstudy-bridge/`
- Check the Bridge GUI's log panel for real-time output

## Development

For developers who want to build from source:

### Prerequisites

- [Rust](https://rustup.rs/) (latest stable)
- [Node.js](https://nodejs.org/) (v18+)
- [Tauri CLI](https://tauri.app/v1/guides/getting-started/prerequisites)

### Building

```bash
# Clone the repository
git clone https://github.com/hyperstudyio/hyperstudy-bridge.git
cd hyperstudy-bridge

# Install dependencies
npm install

# Run in development mode
npm run tauri dev

# Build for production
npm run tauri build
```

## Resources

- **GitHub Repository**: [hyperstudyio/hyperstudy-bridge](https://github.com/hyperstudyio/hyperstudy-bridge)
- **API Documentation**: See repository `/docs/api/` folder
- **Related**: [Kernel Integration Guide](/experimenters/experiment-design/kernel-integration)

---

## Release Notes

<!-- RELEASE_NOTES_START -->

### v0.9.5

**Released:** 2026-12-03

## What's Changed

### New Features
- **FRENZ (openfrenz connection): breathing and oxygen from the pulse sensor.** Two new signals, published as `<band>_BREATHING_openfrenz` and `<band>_OXYGEN_openfrenz`, shown as tiles in the live view and available as blocks in the pipeline editor. **Experimental: uncalibrated and not checked against a reference instrument.** The oxygen percentage in particular should be read for changes within a session, not as a level.

### Technical
- Removed the Stronghold vault migration and its dependencies, which clears two Rust security advisories. Bridge 0.9.1 to 0.9.4 moved saved FRENZ credentials from the old `vault.hold` file to the operating system's credential store. This version no longer reads that file and deletes a leftover one at start-up.

### Upgrading from 0.8 or earlier
If you skip 0.9.1 to 0.9.4, enter the FRENZ band name and product key again under **Configure**.

---


### v0.9.4

**Released:** 2026-12-01

## 🎉 HyperStudy Bridge v0.9.4

^[[1m# Changelog for v0.9.4^[[0m

**Changes since v0.9.3**

## 🐛 Bug Fixes
- move the SDK helper to frenztoolkit 0.3.3 (#129) (4a81c71)
- openfrenz works with HyperStudy end to end; editor and naming fixes; signal-check recipe (#127) (9127d19)
- say "1 value", not "1 values", in the pipeline editor's status (#126) (c05ecc4)

## 🔨 Maintenance
- Bump version to 0.9.4 (89a5643)

## 📊 Statistics
- **Commits**: 4
- **Contributors**: 2
- **Files changed**:  21 files changed, 735 insertions(+), 76 deletions(-)

---

**Full Changelog**: https://github.com/hyperstudyio/hyperstudy-bridge/compare/v0.9.3...v0.9.4

---

## 📦 Installation

### macOS
- **Apple Silicon (M1/M2/M3)**: Download `HyperStudy-Bridge-v0.9.4-aarch64-apple-darwin.dmg`
- **Intel Macs**: Download `HyperStudy-Bridge-v0.9.4-x86_64-apple-darwin.dmg`

Open the DMG and drag HyperStudy Bridge to your Applications folder.

All macOS builds are signed and notarized by Apple.

### Windows
- Download `HyperStudy-Bridge-v0.9.4-x86_64-windows.msi`

> **Note**: Windows may show a SmartScreen warning on first run.
> Click "More info" → "Run anyway" to proceed.

### Linux
- Download `HyperStudy-Bridge-v0.9.4-x86_64-linux.AppImage`

Make executable and run:
\`\`\`bash
chmod +x HyperStudy-Bridge-*.AppImage
./HyperStudy-Bridge-*.AppImage
\`\`\`

---


### v0.9.3

**Released:** 2026-11-26

## What's Changed

### New Features
- **Pipeline editor for openfrenz models** (FRENZ card → Pipelines, with the openfrenz connection). Build pipelines as a graph of streams and blocks; openfrenz checks every change and says what is wrong. Try a pipeline on the band without publishing it, then save, use, export or import it.
- **Settings offer names instead of asking for them.** Channels, statistics and measure pairs are picked from what each block's input actually has; channel mixes are written as formulas, e.g. `(forehead_left + forehead_right) / 2 - comb_left`.
- **From the live view:** open any model's pipeline (✎ Pipeline), or start a new signal (+ New signal). Use starts it on the band at once, published over LSL and drawn live.
- **Edited built-ins.** Built-in models are never changed: editing one makes a copy that runs in its place, on the same stream, and is kept in the configuration. ↺ Revert puts the original back; the copy stays saved until deleted.
- Recipes to start from (theta/alpha ratio, blinks, forehead muscle, heart rate with head angle), Tidy layout (down or across), and a signal quality block.

### Bug Fixes
- The FRENZ card's buttons no longer run off the card, and the card names the openfrenz connection correctly (Bluetooth + LSL).

### Technical
- openfrenz updated: pipelines built from a config in memory, and the `average` block's `prefix` setting.

---


### v0.9.2

**Released:** 2026-11-19

## What's Changed

### New Features
- Neon event markers are moved onto the phone's clock before they are sent. The Companion app files markers on the phone's own clock, which can be off by hundreds of milliseconds (one lab phone ran about 0.5 s fast). Bridge measures the phone with Pupil Labs' Time Echo and corrects each marker, so markers line up with gaze in the phone's recording and in Pupil Cloud (#120).
- Study recordings save every raw clock exchange: this computer's wall clock against its LSL clock, HyperStudy's browser↔server pings, and each Neon phone's Time Echo. HyperStudy uses them to fit clock offset and drift after the session (#119).

### Bug Fixes
- Study recordings start in about 0.1 s instead of about 1.1 s, so participants no longer wait after device setup (#121).
- Neon gaze connects after a fresh Bridge start, the phone finder is easier to read, and connection errors say what to do (#118).
- Upload errors keep their underlying cause (#118).

### Technical
- New `clock_samples` table in study recordings; the recording format version is unchanged, so older HyperStudy versions still accept the files.

---


### v0.9.1

**Released:** 2026-11-17

## 🎉 HyperStudy Bridge v0.9.1

^[[1m# Changelog for v0.9.1^[[0m

**Changes since v0.9.0**

## 📝 Other Changes
- Hyperstudy Device Bridge 0.9.1: credentials in the OS store, FRENZ markers via the study recording, security fixes (#116) (440614b)

## 📊 Statistics
- **Commits**: 1
- **Contributors**: 1
- **Files changed**:  113 files changed, 3774 insertions(+), 16408 deletions(-)

---

**Full Changelog**: https://github.com/hyperstudyio/hyperstudy-bridge/compare/v0.9.0...v0.9.1

---

## 📦 Installation

### macOS
- **Apple Silicon (M1/M2/M3)**: Download `HyperStudy-Bridge-v0.9.1-aarch64-apple-darwin.dmg`
- **Intel Macs**: Download `HyperStudy-Bridge-v0.9.1-x86_64-apple-darwin.dmg`

Open the DMG and drag HyperStudy Bridge to your Applications folder.

All macOS builds are signed and notarized by Apple.

### Windows
- Download `HyperStudy-Bridge-v0.9.1-x86_64-windows.msi`

> **Note**: Windows may show a SmartScreen warning on first run.
> Click "More info" → "Run anyway" to proceed.

### Linux
- Download `HyperStudy-Bridge-v0.9.1-x86_64-linux.AppImage`

Make executable and run:
\`\`\`bash
chmod +x HyperStudy-Bridge-*.AppImage
./HyperStudy-Bridge-*.AppImage
\`\`\`

---


### v0.8.27

**Released:** 2026-09-04

## What's Changed

This release fixes the dropped-marker and cross-talk failures seen in multi-person (hyperscanning) sessions where two Pupil Labs Neon phones share a network.

### New Features
- **Find Neon phones by hardware id.** The device config modal can browse the network for Neon Companion phones and pin a station to one phone's hardware id. A pinned station resolves its phone over mDNS on every connect and refuses to connect to a different phone (`wrong_device`), so two stations can no longer drive the same phone through `neon.local`.
- **Device identity in status.** Connect, status and send responses (and the broadcasts every client receives) carry the phone's hardware id, name, IP, battery and recording state, so HyperStudy can verify which hardware is behind each participant.
- **Kernel auto-reconnect on send.** A marker sent to a Kernel Flow2 that dropped its connection reconnects it first using the last known configuration.

### Bug Fixes
- Recording start now waits for the phone to report the recording active before returning, so markers sent immediately after start are no longer lost.
- The bridge refuses to stop or cancel a recording it did not start (`recording_not_owned`) and reports `phone_busy` when the phone is already recording; both checks fail closed when the phone's status cannot be read (pass `force` to override).
- Markers sent to a recording other than the one the bridge started are flagged (`recording_mismatch`).
- A Neon reporting null hardware fields (glasses unplugged) no longer fails to parse.
- Overlapping WebSocket connections (a HyperStudy page reloading and reconnecting) can no longer overwrite or unregister each other's devices; the bridge app's own Disconnect and Reset follow the same rule and are broadcast to clients.
- LSL: same-named Neon streams from different phones are grouped by host instead of collapsing into one entry; the same stream cannot be opened twice under two labels.

### Technical
- Per-device command queues: each device's commands run in arrival order on their own queue, so a slow device never delays another's markers; queues are bounded and drained safely on disconnect; a panicking handler no longer wedges a device.
- Connect tickets order overlapping connects by start time; stale disconnects are refused.
- CI: unsigned builds on pull requests, cargo-audit and npm audit gates, dependency license review; refreshed npm and cargo lockfiles.
- Stable error codes on device errors (`DeviceError::code()`).

---


### v0.8.26

**Released:** 2026-03-21

## What's Changed

### Bug Fixes
- Fix update check showing both error and success toasts simultaneously when the update check fails

---


### v0.8.25

**Released:** 2026-03-21

## What's Changed

### New Features
- **In-app auto-updates**: The app now checks for updates on launch and can download and install them without leaving the app
- **Native menu bar**: macOS app menu with About, Check for Updates, Edit (Cmd+C/V/X), and Window submenus; Help menu on Windows/Linux
- **Toast notifications**: New toast notification system for update status, download progress, and success/error feedback

### Technical
- Integrated `tauri-plugin-updater` and `tauri-plugin-process` for self-updating and relaunch
- Added updater artifact generation (`.tar.gz`, `.msi.zip`, `.sig`) to all platform build workflows
- Added `latest.json` manifest generation to release pipeline using `jq`
- Fixed `tauri.conf.json` version discrepancy (was 0.8.4, now synced)
- Now tracking `Cargo.lock` for reproducible builds
- Updated release process to include `tauri.conf.json` as third version file

> **Note**: This is the first release with updater support. Future updates will be installable directly from the app. This version must be installed manually.

---


### v0.8.24

**Released:** 2026-02-25

## What's Changed

### Bug Fixes
- Fix EyeLink crash when connecting to unreachable Host PC — adds TCP reachability pre-check and FFI timeout to prevent segfault

---


### v0.8.23

**Released:** 2026-02-25

## What's Changed

### New Features
- **EyeLink 1000 Plus frontend integration** — device configuration UI with IP address, sample rate, and display resolution settings

### Technical
- **Runtime dynamic loading for EyeLink SDK** — replaced build-time linking with `libloading` for runtime SDK detection; one universal binary for all users, EyeLink activates only if the SR Research SDK is present
- **Removed `eyelink` Cargo feature flag** — no more separate builds needed; all 15 `cfg` guards removed
- Added EyeLink to README supported devices table and CLAUDE.md device specs
- Added frontend tests for EyeLink display fields and IP validation

---

### v0.8.22

**Released:** 2026-02-25

## What's Changed

### New Features
- **Configurable TTL pulse duration** — New "Pulse Duration (ms)" setting in the TTL config modal (1–1000ms, default 10ms). The duration is passed through to both Tauri commands and the WebSocket bridge, and can also be overridden per-pulse via `PULSE <ms>` commands.

### Bug Fixes
- Fix Neon connect timeout and add connection progress indicator

### New Device Support
- Add EyeLink 1000 Plus eye tracker integration

---
### v0.8.21

**Released:** 2026-02-17

## What's Changed

### Improvements
- TTL module now sends `PULSE <duration_ms>` format to support configurable pulse duration on firmware v1.4.0+
- Configurable `pulse_duration_ms` setting (default 10ms, range 1–10000ms)
- Serial buffer drain on TTL connect for cleaner handshake

### Documentation
- Updated TTL protocol docs, API documentation, and CLAUDE.md for firmware v1.4.0 compatibility

### Compatibility
- Requires TTL firmware v1.4.0+ (bridge now sends duration parameter with every PULSE command)

---


### v0.8.20

**Released:** 2026-02-15

## What's Changed

### New Features
- **Unified FRENZ Connect button** — Single "Connect" button now orchestrates the full FRENZ flow: starts the Python bridge, waits for streaming state with a progress bar, then connects LSL streams. "Disconnect" tears down both LSL and the bridge process. No more separate "Start Bridge" / "Stop Bridge" buttons.

### Technical
- Backend: `"frenz"` recognized in WebSocket device validation; early-return handlers for Connect, Disconnect, and Status actions route through `FrenzLslManager`
- Frontend: orchestrated multi-step connect with indeterminate progress bar and phase text during bridge startup (30s–3min)

---


### v0.8.19

**Released:** 2026-02-15

## What's Changed

### Improvements
- Forward Neon event response data (recording_id, timestamp) to HyperStudy instead of discarding it
- Normalize device IDs to lowercase to prevent silent lookup failures from case mismatches

### Bug Fixes
- Fix flaky memory leak integration tests by measuring process RSS instead of system-wide memory

### Technical
- Change `Device::send_event` return type to `Result<serde_json::Value, DeviceError>` for richer response data
- Upgrade Neon event logging from debug to info level with recording_id

---


### v0.8.18

**Released:** 2026-02-15

## Bug Fixes

- **Pupil Labs Neon**: Fix "Failed to parse event response" error when sending events without an active recording. The `recording_id` field in the Neon API response is now handled as optional, allowing test events and annotations to succeed regardless of recording state.

---


### v0.8.17

**Released:** 2026-02-15

## What's Changed

### Bug Fixes
- **Fixed Pupil Labs Neon connection failure** — two issues resolved:
  1. Made `PhoneInfo.port` optional (`#[serde(default)]`) since the Neon REST API doesn't include it in the Phone status response
  2. Added mDNS hostname pre-resolution for `.local` addresses — the reqwest/hyper HTTP client can't resolve mDNS names on macOS, so we now resolve via `tokio::net::lookup_host` (which uses the system's mDNSResponder) before making HTTP requests

---


### v0.8.16

**Released:** 2026-02-15

## What's Changed

### Bug Fixes
- Fixed Pupil Labs Neon connection failure caused by missing `port` field in the device's Phone status response. The field is now optional via `#[serde(default)]`, matching the real Neon REST API behavior.

---


### v0.8.15

**Released:** 2026-02-14

**Changes since v0.8.14**

## 🐛 Bug Fixes
- Rewrite Pupil Labs Neon integration to use real REST API (2132975)

## 🔨 Maintenance
- Bump version to 0.8.15 (5b242ab)

## 📊 Statistics
- **Commits**: 2
- **Contributors**: 1
- **Files changed**:  17 files changed, 1116 insertions(+), 1204 deletions(-)

---

**Full Changelog**: https://github.com/hyperstudyio/hyperstudy-bridge/compare/v0.8.14...v0.8.15

---

## 📦 Installation

### macOS
- **Apple Silicon (M1/M2/M3)**: Download `HyperStudy-Bridge-v0.8.15-aarch64-apple-darwin.dmg`
- **Intel Macs**: Download `HyperStudy-Bridge-v0.8.15-x86_64-apple-darwin.dmg`

Open the DMG and drag HyperStudy Bridge to your Applications folder.

All macOS builds are signed and notarized by Apple.

### Windows
- Download `HyperStudy-Bridge-v0.8.15-x86_64-windows.msi`

> **Note**: Windows may show a SmartScreen warning on first run.
> Click "More info" → "Run anyway" to proceed.

### Linux
- Download `HyperStudy-Bridge-v0.8.15-x86_64-linux.AppImage`

Make executable and run:
\`\`\`bash
chmod +x HyperStudy-Bridge-*.AppImage
./HyperStudy-Bridge-*.AppImage
\`\`\`

---


### v0.8.14

**Released:** 2026-02-14

**Changes since v0.8.13**

## ✨ Features
- Add PyApp-based FRENZ Python bridge with process lifecycle management (3b1d2b7)

## 🔨 Maintenance
- Bump version to 0.8.14 (e1d3d41)
- Fix formatting across Rust and frontend code to pass CI checks (4191b2a)

## 📝 Other Changes
- Fix Kernel event delivery reliability with TCP keepalive and send retry (8446bba)

## 📊 Statistics
- **Commits**: 4
- **Contributors**: 1
- **Files changed**:  64 files changed, 7959 insertions(+), 2953 deletions(-)

---

**Full Changelog**: https://github.com/hyperstudyio/hyperstudy-bridge/compare/v0.8.13...v0.8.14

---

## 📦 Installation

### macOS
- **Apple Silicon (M1/M2/M3)**: Download `HyperStudy-Bridge-v0.8.14-aarch64-apple-darwin.dmg`
- **Intel Macs**: Download `HyperStudy-Bridge-v0.8.14-x86_64-apple-darwin.dmg`

Open the DMG and drag HyperStudy Bridge to your Applications folder.

All macOS builds are signed and notarized by Apple.

### Windows
- Download `HyperStudy-Bridge-v0.8.14-x86_64-windows.msi`

> **Note**: Windows may show a SmartScreen warning on first run.
> Click "More info" → "Run anyway" to proceed.

### Linux
- Download `HyperStudy-Bridge-v0.8.14-x86_64-linux.AppImage`

Make executable and run:
\`\`\`bash
chmod +x HyperStudy-Bridge-*.AppImage
./HyperStudy-Bridge-*.AppImage
\`\`\`

---

_Release notes are automatically synced from GitHub releases._
<!-- RELEASE_NOTES_END -->
