# TimeTrack

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x86%20%2F%20x64%20%2F%20ARM64)-0078D6?style=flat-square&logo=windows&logoColor=white)](https://microsoft.com)
[![Windhawk Mod](https://img.shields.io/badge/Windhawk-Mod-00A4EF?style=flat-square&logo=visual-studio-code&logoColor=white)](https://windhawk.net/mods/timetrack)
[![Language](https://img.shields.io/badge/Language-C%2B%2B23-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)](https://isocpp.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Offline%20%7C%20Local-success?style=flat-square)](#privacy--security-guarantee)

> An ultra-lightweight, native digital wellbeing and active screen time monitor for Windows. Runs in an isolated Windhawk tool process (`windhawk.exe`) with zero telemetry, minimal memory usage, and no external runtime dependencies.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Performance & Architecture](#performance--architecture)
- [Installation Guide](#installation-guide)
- [Configuration Reference](#configuration-reference)
- [Data Storage & Schema](#data-storage--schema)
- [Privacy & Security Guarantee](#privacy--security-guarantee)
- [Compiling from Source](#compiling-from-source)
- [Author & License](#author--license)

---

## Overview

Modern operating systems often obscure productivity data behind cloud sync services or cumbersome background suites. **TimeTrack** takes a minimalist, systems-first approach:

- Runs inside a dedicated `windhawk.exe` tool mod process without injecting into `explorer.exe` or other system processes.
- Operates strictly on your local machine with zero network activity.
- Generates transparent, human-readable JSON logs for personal analytics or integration with external dashboards.

---

## Key Features

### High-Precision Foreground Tracking
Tracks the currently focused window using Win32 APIs. Session duration and focus switch counts are recorded per executable (e.g., `chrome.exe`, `Code.exe`) with case-insensitive deduplication.

### Smart Inactivity, Sleep & Lock Detection
- **Input Inactivity:** Automatically pauses duration accumulation when no mouse or keyboard events are registered within the user-defined threshold (default: 120 seconds).
- **Session Locking (`Win + L`) & Power Events:** Monitors `WM_WTSSESSION_CHANGE`, `WM_POWERBROADCAST`, and `OpenInputDesktop` so locked hours and system sleep intervals are excluded and stats are flushed before suspend.

### Modern Application Resolution (UWP)
Inspects Windows 10/11 Universal Windows Platform (UWP) host containers (`ApplicationFrameHost.exe`) to resolve underlying application binaries (such as `SystemSettings.exe` or `CalculatorApp.exe`) rather than generic container names.

### Native System Tray Integration
- **Custom Vector-Rendered Icon:** Crisp DPI-aware clock badge rendered cleanly in memory with zero external `.ico` dependencies.
- **Real-Time Tooltip:** Hover over the tray icon to view current daily screen time, active application, and idle state.
- **Context Menu:** Right-click to inspect today's top 5 most used applications, open the storage folder in File Explorer, or reset daily statistics via a confirmation submenu.
- **Explorer Restart Resilience:** Listens for `TaskbarCreated` broadcasts to automatically restore the tray icon if Windows Explorer restarts.

### Automatic Daily Rollover & Atomic Persistence
- Automatically detects midnight day transitions and archives the previous day's metrics to `history/YYYY-MM-DD.json`.
- Persists updated metrics to disk via atomic file replacement (`.tmp` to `.json` rename), protecting against data corruption during abrupt shutdowns.

---

## Performance & Architecture

Unlike standalone tracking utilities built on Electron, Python, or the JVM, TimeTrack executes as a lightweight native C++ tool mod inside an isolated `windhawk.exe` process.

| Metric | TimeTrack (C++ Windhawk Tool Mod) | Typical Standalone Tracker |
| :--- | :--- | :--- |
| **RAM Consumption** | **< 4 MB** | 80 MB - 250 MB+ |
| **CPU Utilization** | **~0.0%** (1s tick interval) | 0.5% - 2.0% |
| **Network Requests** | **0 (Strictly Offline)** | Cloud analytics / telemetry |
| **Startup Overhead** | Native Windhawk tool process | Process bootstrap & window render |
| **Dependencies** | None (pure Win32 SDK) | Web runtimes / framework DLLs |

---

## Installation Guide

### Via Windhawk Developer Mode

1. Ensure [Windhawk](https://windhawk.net/) (v1.6.1, v1.7.3, or v2.0+) is installed.
2. Open the Windhawk user interface.
3. Open the menu (**⋮**) in the upper right corner and navigate to **Advanced** > toggle **Developer mode** to ON.
4. In the **Mods** tab, select **Create New Mod**.
5. Set the mod ID to `timetrack`.
6. Replace the boilerplate code with the complete contents of [`timetrack.wh.cpp`](./timetrack.wh.cpp).
7. Click **Compile and run**.
8. The TimeTrack indicator will appear in your system tray immediately.

---

## Configuration Reference

Settings can be adjusted on the fly through the **Settings** tab in Windhawk. Changes are applied live without restarting tracking.

| Setting Name | Key | Type | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Inactivity timeout (seconds)** | `idleThresholdSeconds` | Integer | `120` | Duration in seconds of input inactivity required before screen time tracking pauses (5 to 86400). |
| **Auto-save interval (seconds)** | `saveIntervalSeconds` | Integer | `30` | Frequency in seconds at which updated tracking metrics are flushed to local storage (5 to 3600). |
| **Show system tray icon** | `showTrayIcon` | Boolean | `true` | Toggles the visibility of the TimeTrack icon in the taskbar notification area. |

---

## Data Storage & Schema

All metrics are stored per Windows user inside Windhawk's dedicated mod storage folder (`<ModStoragePath>\<UserSID>\`) with a protected DACL restricting access to the active user, SYSTEM, and Administrators.

```
<WindhawkModStorage>\timetrack\<UserSID>\
├── timetrack_today.json       # Current active day's usage
└── history\
    ├── 2026-10-20.json        # Archived historical records
    ├── 2026-10-21.json
    └── ...
```

### JSON Schema Example

```json
{
  "date": "2026-10-23",
  "totalScreenTimeSeconds": 14520,
  "totalScreenTimeFormatted": "4h 2m 0s",
  "lastUpdated": "2026-10-23 16:30:00",
  "appCount": 3,
  "apps": [
    {
      "exe": "Code.exe",
      "seconds": 8400,
      "formatted": "2h 20m",
      "focusCount": 42
    },
    {
      "exe": "chrome.exe",
      "seconds": 5100,
      "formatted": "1h 25m",
      "focusCount": 65
    },
    {
      "exe": "WindowsTerminal.exe",
      "seconds": 1020,
      "formatted": "17m",
      "focusCount": 19
    }
  ]
}
```

---

## Privacy & Security Guarantee

- **Zero Network Activity:** TimeTrack contains no networking libraries and issues no socket connections, HTTP requests, or external telemetry pings.
- **Local Sovereignty:** All gathered metrics remain exclusively on your computer in standard JSON format.
- **Non-Invasive Process Inspection:** Window inspection utilizes restricted queries (`PROCESS_QUERY_LIMITED_INFORMATION`), reading only module filenames and top-level handles without memory scanning or keystroke recording.

---

## Compiling from Source

To verify or compile the mod locally across x64, x86, and ARM64 using Windhawk's embedded Clang toolchain:

```powershell
python preflight_check.py
```

Or invoke Clang directly for x64:

```powershell
& 'C:\Program Files\Windhawk\Compiler\bin\clang++.exe' `
    -shared -std=c++23 -O2 -target x86_64-w64-mingw32 `
    -DUNICODE -D_UNICODE -DWINVER=0x0A00 -D_WIN32_WINNT=0x0A00 `
    -D_WIN32_IE=0x0A00 -DNTDDI_VERSION=0x0A000008 -D__USE_MINGW_ANSI_STDIO=0 `
    -DWH_MOD '-DWH_MOD_ID=L"timetrack"' '-DWH_MOD_VERSION=L"1.0.0"' `
    -Wall -Wextra -Werror `
    -I 'C:\Program Files\Windhawk\Compiler\include' `
    -include windhawk_api.h timetrack.wh.cpp `
    -o "$env:TEMP\timetrack_x64.dll" `
    -L 'C:\Program Files\Windhawk\Compiler\lib' `
    -L 'C:\Program Files\Windhawk\Engine\1.7.3\64' `
    -Wl,--export-all-symbols -lwindhawk `
    -ladvapi32 -lgdi32 -lole32 -lshell32 -lshlwapi -luser32 -lwtsapi32
```

---

## Author & License

- **Author:** [Dev-StudioCode](https://github.com/Dev-StudioCode)
- **License:** Licensed under the [MIT License](LICENSE). Free for personal and commercial use.
