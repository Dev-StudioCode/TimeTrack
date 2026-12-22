# TimeTrack

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x86%20%2F%20x64%20%2F%20ARM64)-0078D6?style=flat-square&logo=windows&logoColor=white)](https://microsoft.com)
[![Windhawk Mod](https://img.shields.io/badge/Windhawk-Mod-00A4EF?style=flat-square&logo=visual-studio-code&logoColor=white)](https://windhawk.net/mods/timetrack)
[![Language](https://img.shields.io/badge/Language-C%2B%2B23-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)](https://isocpp.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Offline%20%7C%20Local-success?style=flat-square)](#privacy--security-guarantee)

> A sleek, native digital wellbeing and active screen time dashboard for Windows. Pinned directly to your taskbar notification area, TimeTrack opens a Direct2D Obsidian and Jade flyout with a daily goal progress ring, 7-day trend chart, PC unlock counter, and real-time per-app usage with real app icons.

![TimeTrack Obsidian and Jade Horizon Dashboard](preview.png)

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

Modern operating systems often obscure productivity data behind cloud sync services or heavy background suites. **TimeTrack** takes a native, systems-first approach:

- Runs inside a dedicated `windhawk.exe` tool mod process without injecting into `explorer.exe` or other applications.
- Renders its interactive Obsidian and Jade dashboard purely via Direct2D, DirectWrite, WIC, and DWM with zero Electron/WebView overhead.
- Operates strictly on your local machine with zero network activity and per-user isolated JSON logs.

---

## Key Features

### Taskbar-Pinned Flyout Dashboard (Left-Click Tray Icon)
- **Daily Screen Time & Goal Ring:** Live ticking screen time display, radial progress arc against your configurable daily goal, PC unlock counter, and automatic comparison against yesterday.
- **Last 7 Days Activity Chart:** Rounded bar chart comparing today with the past 6 days, including a dashed goal/average line and hover inspection for exact daily totals.
- **Top Apps Breakdown with Real Icons:** Automatically extracts application icons and friendly product names (such as `WhatsApp`, `Google Chrome`, `Discord`, `File Explorer`) paired with tabular durations, proportional gradient bars, `<1%` indicators, click-and-drag or mouse-wheel scrolling, and hover focus switch counts.
- **Clean Taskbar Integration & Controls:** Automatically pins the custom TimeTrack taskbar icon on first run (`NIF_GUID`), shows a minimal two-step first-run quick guide, opens your data folder from the header or tray menu, and supports two-step daily reset via right-click.
- **Adaptive Obsidian & Light Themes:** Automatically matches Windows 10/11 Dark (`Obsidian & Jade`) or Light (`Sage Pearl`) mode, or overrides via settings.

### Smart Inactivity, Lock & Shell Filtering
- **Input Inactivity:** Pauses duration accumulation when no mouse or keyboard events occur within the configured threshold (default: 120 seconds).
- **Session Locking (`Win + L`) & Power Events:** Monitors `WM_WTSSESSION_CHANGE`, `WM_POWERBROADCAST`, `WM_ENDSESSION`, and `OpenInputDesktop` so locked hours and sleep intervals are excluded and stats flush on lock, sleep, and sign-out/shutdown.
- **Modern App & Noise Filtering:** Resolves UWP apps hosted inside `ApplicationFrameHost.exe`, filters transient Windows shell hosts (`ShellExperienceHost`, `SearchHost`, `RuntimeBroker`), skips generic OS fallback labels, and ignores empty desktop/taskbar surfaces (`Progman`, `WorkerW`, `Shell_TrayWnd`) so stats stay accurate.

### Per-User Atomic Local Storage & Midnight Rollover
- Stores daily stats per Windows user (`<ModStoragePath>\<UserSID>\timetrack_today.json`) with a protected DACL restricting access to the active user, SYSTEM, and Administrators.
- Archives completed days into `history\YYYY-MM-DD.json` at midnight and writes atomically via `.tmp` replacement.

---

## Performance & Architecture

| Metric | TimeTrack (Native Direct2D Tool Mod) | Typical Standalone Tracker |
| :--- | :--- | :--- |
| **RAM Consumption** | **< 6 MB** (D2D target freed on hide) | 80 MB - 250 MB+ |
| **CPU Utilization** | **~0.0%** (1s tick interval) | 0.5% - 2.0% |
| **Network Requests** | **0 (Strictly Offline)** | Cloud analytics / telemetry |
| **Startup Overhead** | Native Windhawk tool process | Process bootstrap & WebView render |
| **Dependencies** | None (pure Win32 / Direct2D SDK) | Web runtimes / framework DLLs |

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
8. Left-click the TimeTrack tray icon to open the dashboard, or right-click for quick actions.

---

## Configuration Reference

| Setting Name | Key | Type | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Inactivity timeout (seconds)** | `idleThresholdSeconds` | Integer | `120` | Duration in seconds of input inactivity required before screen time tracking pauses (5 to 86400). |
| **Auto-save interval (seconds)** | `saveIntervalSeconds` | Integer | `30` | Frequency in seconds at which updated tracking metrics are flushed to local storage (5 to 3600). |
| **Daily screen time goal (minutes)** | `dailyGoalMinutes` | Integer | `0` | Optional target daily screen time in minutes shown in the progress ring and 7-day chart (`0` disables goal limits and shows top-app focus split; up to 1440). |
| **Dashboard theme** | `themeMode` | Option | `auto` | Color theme for the flyout (`auto`, `dark`, or `light`). |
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
  "date": "2026-12-22",
  "totalScreenTimeSeconds": 9522,
  "totalScreenTimeFormatted": "2h 38m 42s",
  "unlockCount": 14,
  "lastUpdated": "2026-12-22 16:30:00",
  "appCount": 3,
  "apps": [
    {
      "exe": "chrome.exe",
      "seconds": 3420,
      "formatted": "57m",
      "focusCount": 28
    },
    {
      "exe": "Discord.exe",
      "seconds": 2520,
      "formatted": "42m",
      "focusCount": 19
    },
    {
      "exe": "msedge.exe",
      "seconds": 1560,
      "formatted": "26m",
      "focusCount": 14
    }
  ]
}
```

---

## Privacy & Security Guarantee

- **Zero Network Activity:** TimeTrack contains no networking libraries and issues no socket connections, HTTP requests, or external telemetry pings.
- **Per-User Isolation:** Data lives inside a SID-isolated directory with a protected DACL inside Windhawk's mod storage.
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
    -ladvapi32 -ld2d1 -ldwmapi -ldwrite -lgdi32 -lole32 `
    -lshell32 -lshlwapi -luser32 -luuid -lversion -lwindowscodecs -lwtsapi32
```

---

## Author & License

- **Author:** [Dev-StudioCode](https://github.com/Dev-StudioCode)
- **License:** Licensed under the [MIT License](LICENSE). Free for personal and commercial use.
