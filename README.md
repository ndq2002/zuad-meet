<div align="center">

# ZUAD Meet

**Enterprise Meeting Room Scheduling Platform · PoE Door Displays · Cloud SaaS & Air-Gapped Self-Hosted**

[English](README.md) · [简体中文](README.zh-CN.md) · [Deployment Guide](docs/DEPLOYMENT.md)

[![Website](https://img.shields.io/badge/Website-meet.uad360.com-0071E3?style=flat-square)](https://meet.uad360.com)
[![Cloud Console](https://img.shields.io/badge/Cloud%20SaaS-cloud.uad360.com-18A957?style=flat-square)](https://cloud.uad360.com)
[![App Store](https://img.shields.io/badge/iPad%20%2F%20iOS-App%20Store-1D1D1F?style=flat-square&logo=apple&logoColor=white)](https://apps.apple.com/app/id6843904162)
[![Releases](https://img.shields.io/github/v/release/ndq2002/zuad-meet?style=flat-square&color=0071E3&label=Latest%20Release)](https://github.com/ndq2002/zuad-meet/releases/latest)
[![Free Tier](https://img.shields.io/badge/1st%20Room-Free%20Forever-18A957?style=flat-square)](https://cloud.uad360.com/register)

<br />

<img src="assets/hero-family.jpg" alt="ZUAD Meet Hardware & Software Family" width="100%" />

</div>

---

> **About this repository:** Official **global release hub & documentation** for **ZUAD Meet** (Self-Hosted Server packages & native Door Display clients). Every binary is SHA-256 verified and built from our hardened Rust + TypeScript release pipeline.  
> **1st meeting room is free forever** on both Cloud SaaS and Self-Hosted — deploy and test in under 3 minutes.

---

## Why ZUAD Meet?

| | Capability | Details |
|---|---|---|
| **Instant Room Clarity** | 3-state ambient LED & real-time wall displays | Green (Available) · Amber (Starting Soon) · Red (Occupied) with on-screen quick book, check-in, extend & early release |
| **Native Rust Core** | Ultra-lightweight & reliable | Server consumes `< 30 MB` RAM at idle; native GTK4 / iPadOS / Android / Windows door clients run 24/7 without browser bloat |
| **Cloud or Air-Gapped** | Identical engine, your choice of hosting | Use [ZUAD Cloud](https://cloud.uad360.com) (`$9/room/mo`, 1st room free) or self-host via Docker / Windows over LAN HTTP with perpetual `.lic` licenses |
| **6-Digit Pairing** | Zero-config screen onboarding | Enter a 6-digit code on any iPad, PoE Android display, or Linux/Windows touchscreen — live in 10 seconds |
| **Bi-Directional Calendars** | Native enterprise sync | Microsoft 365 / Outlook, Exchange, Google Workspace, Feishu, DingTalk, WeCom & CalDAV |
| **AI & Low-Power Ecosystem** | Beyond basic room booking | 12.2″ tri-color E-Ink wireless doorplates, real-time AI voice transcription & meeting minutes, room IoT sensor auto-release |

---

## Live Door Display Experience

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/door-available.webp" alt="Available Room — Executive Theme" width="100%" /><br />
      <sub><b>Available · Instant 1-Tap Booking</b> (16:10 Native Interface)</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/door-occupied.webp" alt="Occupied Room — Obsidian Theme" width="100%" /><br />
      <sub><b>In Meeting · Live Countdown &amp; Check-In</b> (10 Built-In Skins)</sub>
    </td>
  </tr>
</table>
</div>

---

## Dedicated PoE Door Display Hardware

Industrial-grade 10.1″ PoE wall displays engineered for 24/7 commercial lobbies and glass conference rooms — or start immediately with your own iPad / Android tablet.

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/hw-e32.jpg" alt="ZUAD E32" width="100%" /><br />
      <b>ZUAD E32</b><br />
      <sub>Essential 10.1″ Room Panel · PoE / Wi-Fi</sub><br />
      <sub>Huddle rooms &amp; rapid rollouts</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/hw-core.webp" alt="ZUAD Core H101A16A" width="100%" /><br />
      <b>ZUAD Core (H101A16A)</b><br />
      <sub>10.1″ RK3568 · 3-Side RGB LED · NFC + PoE</sub><br />
      <sub>Flagship enterprise meeting rooms</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/hw-air.webp" alt="ZUAD Air H101A07A" width="100%" /><br />
      <b>ZUAD Air (H101A07A)</b><br />
      <sub>Ultra-Slim 9.5mm CNC Aluminum · Glass-Mount</sub><br />
      <sub>Executive boardrooms &amp; architectural spaces</sub>
    </td>
  </tr>
</table>
</div>

👉 Full specs, PDF datasheets & sample orders: **[meet.uad360.com/hardware](https://meet.uad360.com/hardware/)**

---

## Official Downloads (Global CDN)

All packages below are served directly via GitHub Releases global CDN.  
*(Users in Mainland China can use our domestic high-speed mirror at [meet.uad360.com/downloads](https://meet.uad360.com/downloads/).)*

### Self-Hosted Server Packages *(Includes 1 Free Trial Room)*

| Package | Platform / Arch | Size | Direct Download |
|---|---|---:|---|
| **Linux Docker All-in-One** *(Offline full image + scripts)* | Linux `x86_64` (Docker) | 349 MB | [**Download `.zip`**](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Linux-Docker-AllInOne-x64.zip) · [`.sha256`](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Linux-Docker-AllInOne-x64.zip.sha256) |
| **Linux Docker Delta Upgrade** *(For existing Docker installs)* | Linux `x86_64` (Overlay) | 32 MB | [**Download `.tar.gz`**](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Linux-Docker-DeltaUpgrade-x64.tar.gz) · [`.sha256`](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Linux-Docker-DeltaUpgrade-x64.tar.gz.sha256) |
| **Windows Server Installer** *(Bundled PostgreSQL + Tray)* | Windows 10/11 / Server 2019+ `x64` | 56 MB | [**Download `.exe`**](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Server-Windows-x64-Setup.exe) · [`.sha256`](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Server-Windows-x64-Setup.exe.sha256) |

### Native Door Display Clients

| Client | Platform / Arch | Size | Direct Download |
|---|---|---:|---|
| **iPad / iOS App** | iPadOS / iOS / Apple Silicon | App Store | [**Download on App Store**](https://apps.apple.com/app/id6843904162) |
| **Linux Native Kiosk (GTK4 + Rust)** | Linux `x64` | 1.8 MB | [**Download `.tar.gz`**](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Door-Linux-x64.tar.gz) · [`.sha256`](https://github.com/ndq2002/zuad-meet/releases/latest/download/Meeting2027-Door-Linux-x64.tar.gz.sha256) |
| **Android Wall Display / Tablet** | `arm64-v8a` / `x86_64` | — | *Published in Releases as soon as signed APK ships* |
| **Windows Kiosk Display** | Windows 10/11 `x64` | — | *Published in Releases as soon as signed ZIP ships* |

> Browse all release notes & combined `SHA256SUMS.txt`: **[Releases](https://github.com/ndq2002/zuad-meet/releases)**

---

## 3-Minute Quick Start

### Option 1 — Cloud SaaS *(Zero Server Needed)*
1. Create a free workspace at **[cloud.uad360.com/register](https://cloud.uad360.com/register)** *(1st room free forever)*.
2. Connect Microsoft 365 / Google Workspace or create a room directly.
3. Install the iPad / Door Display client and enter the **6-digit pairing code**.

### Option 2 — Self-Hosted Linux (Docker All-in-One)
```bash
# 1. Verify integrity
sha256sum -c Meeting2027-Linux-Docker-AllInOne-x64.zip.sha256

# 2. Extract and run the 1-click offline installer
unzip Meeting2027-Linux-Docker-AllInOne-x64.zip -d zuad-meet
cd zuad-meet
sudo bash install.sh
```
Open `http://<your-server-ip>:8080` over LAN HTTP — works immediately with 1 built-in trial room. Upgrade to unlimited rooms anytime via an **8-digit online activation code** or an **air-gapped `.lic` Ed25519 certificate**.

### Option 3 — Self-Hosted Windows Server
1. Run `Meeting2027-Server-Windows-x64-Setup.exe` as **Administrator**.
2. The wizard automatically configures the bundled PostgreSQL service, backend API, and system tray controller.
3. Open `http://localhost:8080` in your browser.

📖 See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for delta upgrades, backup/restore, LAN HTTP pairing, and offline license activation.

---

## Cloud SaaS vs. Self-Hosted Licensing

| Feature | Cloud SaaS (`cloud.uad360.com`) | Self-Hosted (Docker / Windows) |
|---|---|---|
| **Starter Tier** | **1 room free forever** | **1 trial room built-in** |
| **Scaling Model** | Pay per active room (`$9/room/mo` or annual discount) | Annual or **Perpetual** license by room count |
| **Network Requirement** | Internet / HTTPS | **100% Air-Gapped LAN HTTP supported** |
| **License Activation** | Automatic via Cloud billing | **8-digit online code** or **offline `.lic` file** (Ed25519 signed) |
| **Door Displays** | iPad, Android, Linux, Windows, 12.2″ E-Ink | Identical clients, 6-digit instant pairing |

---

## Sales, Pilot Kits & Enterprise Support

- **Website & Pricing**: [https://meet.uad360.com](https://meet.uad360.com)
- **Request a Quote / Sample Hardware**: [https://meet.uad360.com/quote/](https://meet.uad360.com/quote/)
- **Email**: [andy@uad360.com](mailto:andy@uad360.com)
- **WhatsApp Direct**: [Chat with Andy (@zuadcn)](https://wa.me/qr/OYJTW3CNII3JF1)

---

<div align="center">
<sub>© 2026 ZUAD Meet (Guangzhou Lianzhan Intelligent Technology). Official binary release distribution repository.</sub>
</div>
