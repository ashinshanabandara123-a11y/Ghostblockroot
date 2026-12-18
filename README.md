# Ghostblock

Root app that blocks phantom ("ghost") touchscreen taps on Android.

![icon](icon.png)

## What it does

Ghost touch = phantom touches on a failing digitizer. Ghostblock takes
exclusive control of the touchscreen at the kernel level, filters out
ghost events, and feeds the surviving touches to Android via a virtual
touchscreen.

No Xposed. No LSPosed. No boot-time hooks. If the app crashes, the kernel
releases the grab and touch works normally.

## Features

- evdev grab + uinput virtual touch device
- per-region pressure + duration filtering (rectangle / circle / ellipse)
- whole-screen max-fingers limit (Off / 1 / 2 / 3 / 4)
- whole-screen global pressure + duration filter
- per-app profiles with automatic switching
- DBSCAN ghost clustering + adaptive region tightening
- home-button ×3 emergency pause
- rotation-safe regions (native panel coordinates)
- auto per-device keylayout (physical .kl copied to virtual device)
- multi-ABI: armeabi-v7a + arm64-v8a
- Android 8.0+ (API 26+), tested up to Android 11

## Requirements

- Root (Magisk / KernelSU / APatch)
- Android 8.0 or newer

## Install

1. Download the latest APK from [Releases](../../releases)
2. Uninstall any previous InputBlockerRoot install
3. Reboot the device
4. Install the APK
5. Open Ghostblock → grant Usage Access → tap Start → grant root once
6. Profiles → default → Region Editor → draw a region over the ghost zone
7. Set pressure threshold (default 0.10) via the Global P slider
8. Save

## How filtering works

- **Pressure** — physical touch screen pressure < `minPressure` → ghost
- **Duration** — touch held longer than `maxDuration` ms → ghost
- **Max fingers** — touches arriving after the first N active ones → ghost
- **Region** — only filter inside the drawn region (with optional holes)
- **Exclude** — excluded region always passes through

Every blocked touch is logged to `blocklog.txt`. DBSCAN clusters the log
and the adaptive optimizer tightens regions automatically every 60 min.

## Credits

Inspired by Laviesss's InputBlocker Magisk/LSPosed module. Ghostblock
reimplements the core filtering logic as a root app with broader
compatibility (32-bit, Android 8+, multi-ABI).
