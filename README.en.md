<div align="center">

<p>
  <img src="media/ic_installer.png" alt="COMODA Installer Icon" width="88" />
  &nbsp;&nbsp;&nbsp;
  <img src="media/zz_brand_emblem.svg" alt="COMODA Emblem" width="64" />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/zz_brand_wordmark_dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="media/zz_brand_wordmark_light.svg" />
    <img src="media/zz_brand_wordmark_light.svg" alt="COMODA" height="30" />
  </picture>
  &nbsp;&nbsp;&nbsp;
  <img src="media/ic_installer_round.png" alt="COMODA Installer Round Icon" width="88" />
</p>

<h3>COMODA Mod-Launcher Installer for OMODA C5 / Chery T19C</h3>

<p>
  <a href="README.md">🇷🇺 Русский</a> &nbsp;|&nbsp; <strong>🇬🇧 English</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/Installer-v1.8.3-00E5FF?style=for-the-badge&logo=android&logoColor=white" alt="Installer v1.8.3" />
  <img src="https://img.shields.io/badge/Launcher-v1.0.169-0EA5E9?style=for-the-badge" alt="Launcher v1.0.169" />
  <img src="https://img.shields.io/badge/FW-03.09.00%E2%80%9303.09.10-1E293B?style=for-the-badge" alt="FW 03.09.00-03.09.10" />
  <img src="https://img.shields.io/badge/Languages-11-334155?style=for-the-badge" alt="11 Languages" />
</p>

<p>
  <a href="https://github.com/alexandr-kuz/omoda-installer-app/releases/latest/download/installer.apk">
    <img src="https://img.shields.io/badge/DOWNLOAD_INSTALLER.APK_(v1.8.3)-00B4D8?style=for-the-badge&logo=android&logoColor=white" alt="Download installer.apk v1.8.3" />
  </a>
</p>

<sub>Application and system mod source code is closed/private. Only signed release builds of the installer APK are distributed here.</sub>

</div>

---

## About the Project

**COMODA Installer** is a companion Android application for safely deploying, updating, and rolling back the **COMODA** mod-launcher suite on **OMODA C5 / Chery T19C** head units (`SEMIDRIVE X9`, Android 10, YFVE firmware) over Wi-Fi ADB — without USB firmware flashing.

Before modifying any system files, the installer verifies the vehicle model and exact HU firmware version, keeps clean stock backups, verifies **SHA-256** checksums on every package (with automatic rollback on failure), and lets you export launcher settings to your phone while wiping all mod traces when restoring stock.

---

## What's New

### COMODA Installer `v1.8.3` (`versionCode 19`)
- **Safe Manual HU Reboot:** removed automatic software reboot (`svc power reboot`), which could leave the display backlight off until an MCU power cycle on some T19C units. After installation or stock restore, a prominent dialog instructs you to **manually reboot the HU by holding its power button for 10 seconds**.
- **Resilient Wi-Fi ADB Transport:** added `AdbClient` auto-reconnect, upfront download of all packages (including AVM zips) before touching `/system`, plus retried `pushVerified` and `shellWithRetry` across all supported firmwares `03.09.00–03.09.10`.
- **Fixed In-App Self-Update:** added `SelfUpdateReceiver`, Android 12–16+ compatible `PendingIntent` flags, and `REQUEST_INSTALL_PACKAGES` permission prompting.
- **Cleaner UI & Naming:** localized app name (**COMODA Установщик** in Russian, **COMODA Installer** for all other languages), removed the redundant «Rollback Launcher» button, and updated the built-in Instructions.

### COMODA Launcher `v1.0.169`
- **Cluster Media & Steering Wheel Controls:** `IcmLowService` track metadata on the instrument cluster without pause flickering; `Vol+ / Vol−` during `MUTE` restores saved volume `±1` step and resumes playback, and double-`MUTE` resumes a paused player.
- **NavBox Navigation:** `GNSS + CAN + Wi-Fi LBS` hybrid positioning with anti-spoofing, `180°` u-blox HAL bearing glitch filtering, offline-safe Wi-Fi LBS, `±1m` accuracy formatting, and a draggable HUD button.
- **Yandex Music Widget:** improved track matching and smooth background cover art preloading for offline playback.
- **16:9 / 24:9 Fullscreen & Windows:** preserves SystemUI side docks with shifted floating controls in `16:9`, keeps rounded corners and hides HUD tiles in `24:9`, and eliminates white flashes in mini-window and Split modes.
- **UI & Utilities:** built-in USB **Explorer** for sideloading APKs, **What's New** dialog, `!` help popups on every setting, Custom DoT DNS with pre-verified `TLS:853` rollback guard, and **11-language** coverage.

---

## Supported Firmwares

Only **OMODA C5 / Chery T19C** head units (`SEMIDRIVE X9`, Android 10, YFVE) are allowed; unsupported vehicles are blocked automatically.

| HU Firmware | `framework-res` & `settings` | Integrity Guard |
|---|---|---|
| `03.09.00` | Dedicated `03.09.00` mod & stock pair | SHA-256 verification + auto-rollback |
| `03.09.02` | Dedicated `03.09.02` mod & stock pair | SHA-256 verification + auto-rollback |
| `03.09.06` | Dedicated `03.09.06` mod & stock pair | SHA-256 verification + auto-rollback |
| `03.09.08` | Dedicated `03.09.08` mod & stock pair | SHA-256 verification + auto-rollback |
| `03.09.09` | Compatible `03.09.09 / 03.09.10` pair | SHA-256 verification + auto-rollback |
| `03.09.10` | Dedicated `03.09.10` mod & stock pair | SHA-256 verification + auto-rollback |

---

## Key Launcher Features

| Area | Highlights |
|---|---|
| **3 Desktops** | App icon grid, interactive widgets desktop (Music, Visualizer, Flip Clock, Weather, Car Log, dual App Windows), and dedicated **Split** view |
| **Music, Navigation & Wheel** | Built-in Yandex Music player with offline track/cover caching, `IcmLowService` cluster metadata, smart `MUTE / Vol±`, and split-screen Yandex Navigator |
| **16:9 / 24:9 Fullscreen & Windows** | SystemUI dock preservation (`16:9`) or clean rounded corners (`24:9`), draggable Back control, and flash-free mini-windows |
| **NavBox (GNSS / CAN / Wi-Fi)** | Hybrid `u-blox + CAN + Wi-Fi LBS` engine with spoofing protection, bearing filtering, and floating HUD telemetry |
| **COMODA Keyboard v2.1** | Automotive **11-language** IME with dark/light themes, numpad mode, and large touch targets |
| **360° Camera (AVM)** | System-locale AVM translation, clean directional arrows, and resource economy tweaks |
| **Settings Hub, Explorer & OTA** | USB APK **Explorer**, app freezer, RAM Plus, DSP presets, Custom DNS (`TLS:853`), interactive onboarding, `!` help cards, and OTA updates |

---

## Components Deployed by Installer

1. **COMODA Launcher** (`1.0.169`) — custom automotive launcher & widget suite.
2. **COMODA Keyboard** (`2.1`) — automotive IME (enabled automatically).
3. **WallpaperFix Overlay** — system RRO desktop compatibility overlay.
4. **Settings Mod** — firmware-matched patched OEM settings with atomic SHA-256 replacement.
5. **AVM Localization & Arrows** — dynamic language pack + clean directional arrows for 360° camera.
6. **Framework Mod** — deployed last, atomically with SHA-256 verification on `/data` and `/system`.

---

## How to Install & Roll Back

### Installation
1. Download [`installer.apk` (v1.8.3)](https://github.com/alexandr-kuz/omoda-installer-app/releases/latest/download/installer.apk) onto your Android phone and install it.
2. Connect your phone and the car head unit to the same **Wi-Fi** network (e.g., phone hotspot) and ensure **ADB** + Root are enabled on the head unit.
3. Open **COMODA Installer**, tap **Find Device** (or enter the head unit IP), and optionally run **Check HU**.
4. Tap **Install** — the installer verifies firmware compatibility and deploys all components. When the completion dialog appears, **manually reboot the HU by holding its power button for 10 seconds**.

### Settings Backup & Stock Rollback
- **Save Settings** exports launcher preferences directly to your phone (`.tar.gz`) for easy transfer or restore.
- **Restore Stock** cleanly restores OEM **Launcher**, **Keyboard**, **Settings**, and **Framework** (including legacy `/system` installs), removes all mod traces from the head unit, and optionally backs up your settings to the phone first (then **hold the HU power button for 10 seconds** to reboot).

---

## Screenshots

### Phone Installer App

<div align="center">
  <img src="media/01_installer_phone.jpg" alt="COMODA Installer Android App" width="320" />
</div>

### Head Unit UI (1920×720)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/02_widgets_navi.png" alt="Widgets: Music, Visualizer, Navigator" /><br />
      <sub><b>Widgets Desktop:</b> Music + Audio Visualizer + Navigation</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/03_clock_weather.png" alt="Widgets: Music, Flip Clock, Weather" /><br />
      <sub><b>Widgets:</b> Flip Clock & System-Location Weather</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="media/04_split_windows.png" alt="Dual Mini Windows" /><br />
      <sub><b>Dual Embedded App Windows</b> side by side</sub>
    </td>
    <td align="center">
      <img src="media/08_home_grid.png" alt="Main App Grid" /><br />
      <sub><b>Main Desktop:</b> Quick App Grid & OEM Controls</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="media/05_settings_system.png" alt="System Settings and RAM Plus" /><br />
      <sub><b>System:</b> RAM Plus, Chery Assistant Optimization & OTA</sub>
    </td>
    <td align="center">
      <img src="media/06_settings_sound.png" alt="Sound and DSP Settings" /><br />
      <sub><b>Sound:</b> Boot Volume, Autoplay, DSP Presets & Limiter</sub>
    </td>
  </tr>
</table>

<div align="center">
  <img src="media/07_settings_dev.png" alt="Developer Settings and GNSS/CAN Telemetry" width="760" /><br />
  <sub><b>Developer:</b> GNSS / CAN Telemetry, CPU/RAM Monitor & Diagnostics</sub>
</div>

---

## Licensing & Checksum

- **Trial:** 3-day free trial on the head unit after installation.
- **Full License:** 1000 ₽ lifetime (bound to the head unit's hardware device ID), managed directly in the Installer or in the launcher `ID` tab.
- **Release binary:** `installer.apk` (`v1.8.3`, `versionCode 19`, `1,272,909` bytes)
- **SHA-256:** `ff10921300a659e2b40c1a5e7f3297edb806986f49e4ea1f71506f56a429e116`

> **Disclaimer:** Independent project for **OMODA C5 / Chery T19C (Android 10, YFVE)**. Not affiliated with Chery / OMODA. System modifications carry inherent risk — always keep stock backups via the Installer's backup controls.
