# TimeTrack

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x86%20%2F%20x64%20%2F%20ARM64)-0078D6?style=flat-square&logo=windows&logoColor=white)](https://microsoft.com)
[![Windhawk Mod](https://img.shields.io/badge/Windhawk-Mod-00A4EF?style=flat-square&logo=visual-studio-code&logoColor=white)](https://windhawk.net/mods/timetrack)
[![Language](https://img.shields.io/badge/Language-C%2B%2B23-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)](https://isocpp.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Offline%20%7C%20Local-success?style=flat-square)](#privacy--security-guarantee)

> **Pure Native C++23 & Direct2D** · **No Electron or WebView2** · **Zero `explorer.exe` Injection** · **100% Offline**
>
> Finally see which apps eat your day. A lightweight, private screen time tracker with 5-week trends.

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

TimeTrack is built for Windows users who love minimal, dark, translucent, and glass desktop setups and want instant awareness of their daily screen habits without heavy background software:

- **One-click taskbar dashboard:** Check your day's totals, unlocks, and sliding 5-week trend right where you already work.
- **Pairs with custom setups:** Automatically adapts to dark (`Obsidian & Jade`) or light (`Sage Pearl`) aesthetics with aligned tabular digits.
- **Zero cloud, zero clutter:** Tracks exclusively offline inside an isolated Windhawk tool mod.

---

## Key Features

### Taskbar Flyout Dashboard (Left-Click Tray Icon)
- **Daily Screen Time & Focus Split Ring:** Live ticking screen time display, segmented top-app focus ring (and per-app split segments across the daily goal progress arc when a goal is set), PC unlock counter, and yesterday comparison.
- **Sliding 5-Week Activity Chart:** Rounded 7-bar rolling chart with `<` / `>` buttons, horizontal drag, trackpad swipe, and mouse-wheel sliding across up to 5 weeks (35 rolling days) of active usage, plus dashed average/goal lines, hover totals, and clickable bars for any day's full breakdown.
- **Top Apps Breakdown with Incremental Icon Loading:** Resolves real app icons and readable product names (`WhatsApp`, `Google Chrome`, `Discord`, `File Explorer`) incrementally without blocking startup or history clicks, paired with aligned durations, `<1%` tags, configurable visible rows (5 by default, 1 to 10 in Settings), click-and-drag or mouse-wheel scrolling, and hover open counts.
- **Interactive Top Quick Guide & Controls:** Plays a minimal two-step top overlay on first open, opens your data folder with one click, and provides a safe two-step daily reset on right-click. (To keep TimeTrack always visible on your Windows 11 taskbar, drag its icon out of the overflow menu or enable it under **Settings > Personalization > Taskbar > Other system tray icons**.)
- **Adaptive Obsidian & Light Themes:** Matches Windows 10/11 Dark (`Obsidian & Jade`) or Light (`Sage Pearl`) mode automatically, or overrides via Settings.

### Smart Away & Noise Filtering
- **Input Inactivity:** Pauses counting when no mouse or keyboard activity occurs within the configured threshold (default: 120 seconds).
- **Session Locking (`Win + L`) & Sleep:** Excludes locked hours and sleep intervals, saving stats automatically on lock, sleep, or sign-out.
- **Clean App Tracking:** Resolves UWP apps hosted inside `ApplicationFrameHost.exe` and ignores transient desktop, taskbar, and background shell overlays (`SearchHost`, `ShellExperienceHost`, `RuntimeBroker`) so stats stay accurate.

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
| **Daily screen time goal (minutes)** | `dailyGoalMinutes` | Integer | `0` | Optional daily target in minutes (`0` keeps goals off and shows your top-app focus split; try `240` for 4 hours, up to 1440). |
| **Dashboard appearance** | `themeMode` | Option | `auto` | Visual theme for the taskbar dashboard (`auto`, `dark`, or `light`). |
| **Pause when away (seconds)** | `idleThresholdSeconds` | Integer | `120` | Seconds without mouse or keyboard activity before counting pauses (5 to 86400). |
| **Show taskbar icon** | `showTrayIcon` | Boolean | `true` | Keep the TimeTrack icon visible on your Windows taskbar. |
| **Pin icon to taskbar** | `pinToTaskbar` | Boolean | `true` | Automatically pin TimeTrack onto the Windows 11 taskbar by writing `IsPromoted = 1` under `HKCU\Control Panel\NotifyIconSettings` for its tray GUID when unset (reverted on toggle-off, sign-out, or unload; after a crash, cleaned on next unload or start when off). |
| **Save frequency (seconds)** | `saveIntervalSeconds` | Integer | `30` | How often daily usage stats are saved locally (5 to 3600). |
| **Taskbar icon style** | `iconStyle` | Option | `white` | Logo style shown on your Windows taskbar (`white`, `jade`, or `monochrome`; the dashboard header always keeps Jade Horizon). |
| **Timezone** | `timezone` | Option | `system` | Time zone used for daily rollover, history dates, and saved timestamps (`system` follows Windows; changing it may roll to another calendar day). |
| **Visible top apps** | `topAppsCount` | Integer | `5` | Number of top app rows visible in the dashboard list at once (`1` to `10`; scroll or drag to view all apps). |
| **History chart range** | `historyRange` | Option | `5w` | Show up to 5 weeks (`5w`, 35 rolling days) of active usage history with left/right sliding, or lock the chart to 7 days (`1w`). |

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
    -DWH_MOD '-DWH_MOD_ID=L"timetrack"' '-DWH_MOD_VERSION=L"1.4"' `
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

---

## More Mods by Dev-StudioCode

1. [Safe Audio & Headphone Volume Guard](https://windhawk.net/mods/audio-hardware-volume-preset)
2. [Remove Shortcut Arrow Icons](https://windhawk.net/mods/remove-shortcut-arrows)
3. [Virtual Desktop Wallpaper Switch](https://windhawk.net/mods/virtual-desktop-wallpaper-switch)
4. [Edge No Bleed](https://windhawk.net/mods/edge-no-bleed)
5. [Bluetooth Auto Toggle](https://windhawk.net/mods/bluetooth-auto-toggle)
6. [Bluetooth No Sleep](https://windhawk.net/mods/bluetooth-no-sleep)
7. [Voicemeeter Auto Output Select](https://windhawk.net/mods/voicemeeter-auto-output-select)
8. [ZoneShift - Per-App Timezone Spoofer](https://windhawk.net/mods/zoneshift)
