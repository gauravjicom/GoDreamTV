<p align="center">
  <img src="assets/banner.png" alt="GoDream TV" width="720" />
</p>

# GoDream TV

**GoDream TV** is an ad-free, all-in-one Android TV / Google TV launcher that replaces multiple separate TV utilities in a single fast, customizable experience.

> **All-in-One — No Extra Apps Needed:**
> - **No separate M3U / IPTV Player needed** — built-in Media3 Live TV player with HLS, DASH, ClearKey DRM, 7-day EPG, and Catch-Up.
> - **No heavy KSWEB or external web server needed** — built-in lightweight **PHP 8.3.38** server (`cURL`, `OpenSSL`, `HTTP/2`) runs local playlist/EPG scripts right from `/sdcard/htdocs`.
> - **No third-party Key Mapper / Button Mapper app needed** — built-in **Remote & Buttons** remapping (with optional Accessibility key capture) handles Watch Live, Guide, number tuning, and app shortcuts natively.

> **Note:** This repository hosts official **APK releases**, release notes, and documentation. Source code is not hosted publicly.

---

## Main Highlights

### 1. Ad-Free Google TV–Style Home Screen
- Clean, fast D-pad launcher with **Zero Ads** and **Zero Google Mobile Services (GMS) dependency**.
- **Dynamic Art Backdrop** & **Ambient Halo** focus glow tuned per poster and app icon.
- Customizable Home rows, App Spotlights, and **Home Watchlist / Apps** row with long-press Move, App Info, and Remove menu.

### 2. Built-In Live TV Player, Guide & 7-Day EPG
- **No external M3U player required:** Plays HLS, DASH, and ClearKey DRM streams natively via **Media3 ExoPlayer** with audio/video track selection and channel-number zapping.
- **Quick Channel Guide & 7-Day Horizontal EPG** with Catch-Up support, custom channel editing/numbering, and category filters.
- **Auto-Launch Live TV on Startup** with selectable **Default Live TV Channel** (`Last Played`, `First Channel`, or `Manual Selection`).

### 3. Built-In PHP 8.3.38 Background Server
- **No heavy KSWEB or Termux setup required:** Includes an embedded lightweight **PHP 8.3.38 (ARMv7)** server with **cURL**, **OpenSSL**, and **HTTP/2** enabled out of the box.
- Rooted at `/sdcard/htdocs` so your local M3U / EPG PHP scripts start automatically and work directly with the launcher's Live TV engine.

### 4. Native Remote & Button Mapping
- **No extra button-remapping apps required:** Map remote buttons directly to **Watch Live**, **Open Live Guide**, apps, or built-in shortcuts — with an optional **Accessibility Expert Key Capture** mode.

### 5. Deep Glass Visual Customization & Layouts
- Independent **15-step Transparency Sliders (`Solid` to `Clear`)** for **Menus & Settings** and **Live TV & Guide**.
- Multiple glass surface styles: **Normal**, **Glass**, **Liquid Glass**, **Frosted**, and **Smoke**.
- **6 Selectable Menu & Quick Settings Layouts:** *Split Glass*, *Right-Side Drawer*, *Google Style*, *tvOS Style*, *Smart Hub Grid*, and *Bottom Dock*, plus **6 Live TV Panel Styles** (*Light Band*, *Glass Box*, *Accent Rail*, *Underline HUD*, *Floating Capsule*, and *Split Vignette*).
- **Live TV Remote Controls:** Press **OK** to open the Channel List, **Left / Right** for the channel info & controls bar, **Hold OK** for the 7-day Horizontal EPG Grid, and **0–9** for direct channel tuning.

### 6. Built-In TV Utilities
- **D-Pad TV File Browser:** Browse internal storage and USB drives directly on TV for local `.m3u` / `.m3u8` playlists, XMLTV EPG files, and JSON backups.
- **Built-In Wi-Fi & Bluetooth Managers** + Quick Settings Control Center.
- **Full JSON Backup & Restore** for launcher preferences, playlists, EPG sources, and remote mappings.

---

## Download

Get the latest signed release APK from the **[Releases](https://github.com/gauravjicom/GoDreamTV/releases)** page.

- **Application ID:** `com.godreamtv.launcher`
- **Minimum Android:** Android 8.0 Oreo (API 26)
- **Compatibility:** ARM (`armeabi-v7a`, plus `arm64-v8a` devices with 32-bit ARM support; built-in PHP 8.3.38 binary targets `armeabi-v7a`)
- **Target Hardware:** Android TV, Google TV, and AOSP Set-Top Boxes (D-pad remote ready)

---

## Installation on Android TV / Google TV

### Option 1: Downloader App (on TV)
1. Install **Downloader** on your Android TV / Google TV device.
2. Open the **[Releases](https://github.com/gauravjicom/GoDreamTV/releases)** page or enter the direct APK release URL in Downloader.
3. Download and install the APK (allow *Install unknown apps* if prompted).

### Option 2: ADB (from PC)
```bash
adb connect <TV_IP_ADDRESS>:5555
adb install -r GoDreamTV-<version>.apk
```

---

## Open-Source Licenses & Notices

- **PHP 8.3.38:** *This product includes PHP software, freely available from <http://www.php.net/software/>* (PHP License v3.01).
- Built using **OpenSSL** (Apache 2.0), **cURL**, **nghttp2**, and **libxml2** (MIT), alongside **AndroidX**, **Media3 ExoPlayer**, **Coil**, **Kotlinx Serialization**, and **Shizuku** (Apache 2.0).

---

## Privacy & Disclaimer

- **Privacy:** GoDream TV stores all preferences, app order, playlists, EPG sources, and button mappings locally on your device. Zero ads and zero analytics or personal telemetry are collected; optional online feeds, backdrops, and GitHub update checks contact public endpoints only when enabled.
- **Disclaimer:** GoDream TV is an independent custom launcher and media interface. It does not bundle, host, or endorse any copyrighted TV channels or streams; users are solely responsible for all playlists, EPG sources, and installed apps configured within the launcher.

---

**Created by Gaurav Jain**
