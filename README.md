<div align="center">

<img src="assets/logo.png" alt="VpnBridge Logo" width="112" style="border-radius: 24px;" />

# VpnBridge

**Wirelessly share any Android VPN connection over Wi-Fi Hotspot — No Root, No USB Cable.**

[![Release](https://img.shields.io/github/v/release/sanugasandeshnew/VpnBridge?style=for-the-badge&color=00A8FF&label=LATEST)](https://github.com/sanugasandeshnew/VpnBridge/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge.apk)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge.exe)
[![No Root](https://img.shields.io/badge/Root-Not%20Required-0D152A?style=for-the-badge)](https://github.com/sanugasandeshnew/VpnBridge)
[![Downloads](https://img.shields.io/github/downloads/sanugasandeshnew/VpnBridge/total?style=for-the-badge&color=1E6BFF)](https://github.com/sanugasandeshnew/VpnBridge/releases)

[**Download Android APK**](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge.apk) · [**Download Windows EXE**](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge.exe) · [**Telegram Support**](https://t.me/sanugasandesh)

</div>

---

## Why VpnBridge?

Android's built-in Wi-Fi Hotspot normally bypasses VPN tunnels (`tun0`), so connected phones and PCs cannot use your active **V2Ray, NetMod, free, or paid VPN**.

**VpnBridge** solves this cleanly in user space — **without root and without USB cables** — by turning your Android phone into a high-speed SOCKS5/HTTP bridge with dedicated full-tunnel clients for both **Android** and **Windows**.

---

## Downloads

| Platform | File | Requirements | Direct Download |
| :--- | :--- | :--- | :---: |
| **Android** | `VpnBridge.apk` | Android 8.0 – 16+ | [Download APK](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge.apk) |
| **Windows** | `VpnBridge.exe` | Windows 10 / 11 (64-bit) | [Download EXE](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge.exe) |

> **All-in-One Windows App:** `sing-box v1.14.10` is bundled inside `VpnBridge.exe` — no Python or separate downloads needed.

---

## Key Features

| Feature | Description |
| :--- | :--- |
| **Android → Android** | Full system-wide VPN tunnel powered by `hev-socks5-tunnel v2.18.0` (TCP + UDP) |
| **Android → Windows PC** | Choose **Full TUN (All Apps)** via `sing-box` or **System Proxy** (no Admin needed) |
| **1-Scan Connect QR** | Scan from any phone QR scanner to open VpnBridge & auto-connect (supports auto Wi-Fi join) |
| **Live Connected Devices Radar** | Floating orbiting device view with real profile avatars & names |
| **Per-Device Controls** | Tap any connected device to view live `DOWN` / `UP` / `TOTAL` usage, **Pause/Resume**, or **Block/Unblock** |
| **Auto-Reconnect** | Detects when Host stops sharing (`RECONNECTING`) and auto-recovers when back online |
| **Offline App Sharing** | Send `VpnBridge.apk` via Bluetooth, Quick Share, or Nearby Share — zero internet needed |
| **In-App Auto Updater** | Automatic update check & one-tap APK installer directly from GitHub Releases |
| **True Black AMOLED UI** | Smooth Cyan–Blue aesthetic with curved-notch floating navbar (Android) & compact left-rail UI (Windows) |

---

## How It Works

```mermaid
flowchart LR
    V["Active Android VPN\n(V2Ray / NetMod / Any)"] --> H["Host Phone\nVpnBridge Share Mode\nSOCKS5 :10850 · HTTP :10851"]
    H -->|"Wi-Fi Hotspot"| A["Client Android\nhev-socks5-tunnel\nFull System VPN"]
    H -->|"Wi-Fi Hotspot"| W["Windows PC\nsing-box TUN / Proxy\nAll PC Apps"]
```

---

## Quick Start

### 1. Host Phone (Has VPN + Mobile Data)
1. Turn ON your VPN app (**NetMod users:** enable **Bypass LAN** in Settings).
2. Turn ON **Wi-Fi Hotspot**.
3. Open **VpnBridge** → **Share** tab → tap **START SHARING**.
4. Tap the **QR icon** to let friends join in one scan.

### 2. Client Phone (Android)
1. Connect to the Host's Wi-Fi Hotspot (or scan the Host QR from any QR scanner).
2. Open **VpnBridge** → **Receive** tab → tap **CONNECT TO HOST VPN**.

### 3. Windows PC
1. Connect your PC to the Host's Wi-Fi Hotspot.
2. Run **`VpnBridge.exe`** (Run as Admin for **Full TUN**, or pick **System Proxy**).
3. Click **Auto-Detect** → **Scan Ports** → **CONNECT TO HOST VPN**.

---

## Default Bridge Ports

| Service | Port | Protocol |
| :--- | :---: | :--- |
| SOCKS5 Proxy | `10850` | TCP + UDP Associate |
| HTTP / HTTPS Proxy | `10851` | HTTP CONNECT |
| Peer Registry (Radar) | `10852` | LAN HTTP (`/hello` · `/bye`) |

---

## Updates

VpnBridge checks [`version.json`](version.json) automatically on launch and via **About Us → Check for Updates**. When a new release is available, Android users can download and install it right inside the app while keeping all saved settings and profile data.

---

<div align="center">

### Developer & Support

Built by **Sanugasandesh**

[![Telegram](https://img.shields.io/badge/Telegram-@sanugasandesh-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/sanugasandesh)
[![Email](https://img.shields.io/badge/Email-sanugasandesh%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sanugasandesh@gmail.com)

<sub>If VpnBridge helped you, consider giving this repo a ⭐ star!</sub>

</div>