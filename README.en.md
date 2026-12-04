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

<h3>Mod-Launcher Installer for OMODA C5 / Chery T19C</h3>

<p>
  <a href="README.md">🇷🇺 Русский</a> &nbsp;|&nbsp; <strong>🇬🇧 English</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/Installer-v1.6.7-00E5FF?style=for-the-badge&logo=android&logoColor=white" alt="Installer v1.6.7" />
  <img src="https://img.shields.io/badge/Launcher-v1.0.153-0EA5E9?style=for-the-badge" alt="Launcher v1.0.153" />
  <img src="https://img.shields.io/badge/Platform-Android%2010%20%2F%20YFVE-1E293B?style=for-the-badge" alt="Android 10 YFVE" />
</p>

<p>
  <a href="https://github.com/alexandr-kuz/omoda-installer-app/releases/latest/download/installer.apk">
    <img src="https://img.shields.io/badge/DOWNLOAD_INSTALLER.APK_(v1.6.7)-00B4D8?style=for-the-badge&logo=download&logoColor=white" alt="Download installer.apk" />
  </a>
</p>

<sub>Application and system mod source code is closed/private. Only signed release builds of the installer APK are distributed here.</sub>

</div>

---

## About the Project

**COMODA Installer** is a companion Android application for deploying and updating the **COMODA** mod-launcher suite on **OMODA C5 / Chery T19C** head units (`SEMIDRIVE X9`, Android 10, YFVE firmware) over Wi-Fi or USB ADB — without full firmware flashing.

Before modifying any system partition files, the installer automatically backs up stock head-unit binaries, verifies **SHA-256** checksums on every component, and supports one-click stock rollback.

---

## Key Launcher Features

| Area | Highlights |
|---|---|
| **3 Desktops** | App icon grid, interactive widgets desktop (Music, Visualizer, Flip Clock, Weather, Car Log, dual App Windows), and a dedicated **Split** screen for 2 side-by-side apps |
| **Music & Navigation** | Built-in Yandex Music widget player with steering-wheel media/mute synchronization, split-screen Yandex Navigator, and coordinated guidance volume bridge |
| **16:9 / 24:9 Video & Dock** | Floating quick-switch dock, draggable floating Back button, and clean fullscreen scaling without overscan clipping |
| **COMODA Keyboard v2.1** | Automotive 11-language keyboard with dark/light themes, numpad mode, and large touch-friendly keys |
| **360° Camera (AVM)** | Multilingual AVM prompt localization, clean directional arrows, and background AVM economy mode |
| **Settings Hub & OTA** | Per-app management (freeze/permissions), RAM Plus, DSP/equalizer presets, GNSS/CAN telemetry, diagnostics, and automatic OTA updates |

---

## Components Deployed by Installer

1. **COMODA Launcher** (`1.0.153`) — custom automotive launcher & widget suite.
2. **COMODA Keyboard** (`2.1`) — automotive IME (enabled automatically).
3. **Wallpaper / Overlay fix** — desktop compatibility overlay.
4. **Settings Mod** — patched OEM head-unit settings with atomic SHA-256 replacement.
5. **AVM Localization & Arrows** — dynamic language pack + directional arrows for 360° camera.
6. **Framework Mod** — deployed last, atomically with checksum verification and automatic rollback guard.

---

## How to Install

1. Download [`installer.apk` (v1.6.7)](https://github.com/alexandr-kuz/omoda-installer-app/releases/latest/download/installer.apk) onto your Android phone and install it.
2. Connect your phone and the car head unit to the same **Wi-Fi** network (e.g., phone hotspot) and ensure **ADB** is enabled on the head unit.
3. Open **COMODA Installer** and tap **Find Device** (or enter the head unit's IP address).
4. Tap **Install**, wait for all steps to complete, and reboot the head unit.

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
- **Release binary:** `installer.apk` (`v1.6.7`, `versionCode 14`, `1,246,812` bytes)
- **SHA-256:** `339c2aec89367acf05d508ebc051941629dedeccab09ec0e7763e3edf0241b93`

> **Disclaimer:** Independent project for **OMODA C5 / Chery T19C (Android 10, YFVE)**. Not affiliated with Chery / OMODA. System modifications carry inherent risk — always keep stock backups via the Installer's backup controls.
