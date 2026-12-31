# GoDream TV

**GoDream TV** is an ad-free, custom Android TV / Google TV launcher and built-in Live TV player designed for Android TV, Google TV, and set-top boxes.

> **Note:** This repository hosts official **APK releases**, release notes, and documentation. Source code is not hosted publicly.

---

## Download

Get the latest signed release APK from the **[Releases](https://github.com/gauravjicom/GoDreamTV/releases)** page.

- **Application ID:** `com.googletvdream.launcher`
- **Minimum Android:** Android 8.0 Oreo (API 26)
- **Designed for:** Android TV / Google TV D-pad remotes (zero GMS dependency required)

---

## Key Features

- **Ad-Free Home Screen:** Smooth D-pad navigation, Dynamic Art backdrop, Ambient Halo focus glow, customizable Home rows & App Spotlights, and Home Watchlist management.
- **Built-in Live TV & EPG:** Media3 ExoPlayer supporting HLS, DASH, and ClearKey DRM, quick channel guide overlay, 7-day horizontal EPG grid, Catch-Up support, custom channel editing/numbering, and configurable Live TV startup channel (`Last Played`, `First Channel`, or `Manual Selection`).
- **Playlists & Local Storage:** Unified remote URL and local `.m3u` / `.m3u8` / XMLTV support with a built-in D-pad TV File Browser for internal storage, USB drives, and JSON settings backups.
- **Built-in PHP 8.3.38 Server (ARMv7):** Optional background PHP runtime rooted at `/sdcard/htdocs` for local playlist scripts with cURL, OpenSSL, and HTTP/2 support.
- **Appearance & Layouts:** 15-step independent transparency sliders (`Solid` to `Clear`) with **Glass**, **Liquid Glass**, **Frosted**, and **Smoke** styles, plus selectable Settings & Quick Settings layouts (**Split Glass**, **Right-Side Drawer**, **Google TV**, **Apple tvOS**, **Smart Hub Grid**, and **Bottom Dock**) and Live TV panel styles.
- **Remote & System Tools:** Built-in remote key mapper (with optional Accessibility listener), Wi-Fi & Bluetooth device managers, and built-in backup/restore.

---

## Installation on Android TV / Google TV

### Option 1: Downloader App (on TV)
1. Install **Downloader** on your Android TV / Google TV device.
2. Open the **[Releases](https://github.com/gauravjicom/GoDreamTV/releases)** page or enter the direct APK release URL in Downloader.
3. Download and install the APK (enable *Install unknown apps* if prompted).

### Option 2: ADB (from PC)
```bash
adb connect <TV_IP_ADDRESS>:5555
adb install -r GoDreamTV-<version>.apk
```

---

## Privacy & Disclaimer

- **Privacy:** GoDream TV stores all preferences, app order, playlists, EPG sources, and button mappings locally on your device. Zero ads, zero analytics, and zero personal telemetry are collected or transmitted.
- **Disclaimer:** GoDream TV is an independent custom launcher and media interface. It does not bundle, host, or endorse any TV channels or streams; users are solely responsible for all playlists, EPG sources, and installed apps configured in the launcher.

---

**Created by Gaurav Jain**
