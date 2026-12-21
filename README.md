<div align="center">

<img src="assets/logo.png" alt="VpnBridge Logo" width="112" style="border-radius: 24px;" />

# VpnBridge

**Wirelessly share any Android VPN connection over Wi-Fi Hotspot — No Root, No USB Cable.**

[![Release](https://img.shields.io/github/v/release/sanugasandeshnew/VpnBridge?style=for-the-badge&color=00A8FF&label=LATEST)](https://github.com/sanugasandeshnew/VpnBridge/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge.apk)
[![Windows Setup](https://img.shields.io/badge/Windows-Setup%20Installer-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge-Setup.exe)
[![No Root](https://img.shields.io/badge/Root-Not%20Required-0D152A?style=for-the-badge)](https://github.com/sanugasandeshnew/VpnBridge)
[![Downloads](https://img.shields.io/github/downloads/sanugasandeshnew/VpnBridge/total?style=for-the-badge&color=1E6BFF)](https://github.com/sanugasandeshnew/VpnBridge/releases)

[**Download Android APK**](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge.apk) · [**Windows Setup**](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge-Setup.exe) · [**Windows Portable**](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge.exe) · [**Telegram Channel**](https://t.me/VpnBridge_official)

</div>
<div align="center">
  <img src="assets/banner.png" alt="VpnBridge Showcase" width="100%" />
</div>

---

## Downloads

| Platform | File | Notes | Direct Download |
| :--- | :--- | :--- | :---: |
| **Android** | `VpnBridge.apk` | Android 8.0 – 16+ | [Download APK](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge.apk) |
| **Windows (Recommended)** | `VpnBridge-Setup.exe` | Official installer · instant launch | [Download Setup](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge-Setup.exe) |
| **Windows (Portable)** | `VpnBridge.exe` | Standalone single EXE | [Download Portable](https://github.com/sanugasandeshnew/VpnBridge/releases/latest/download/VpnBridge.exe) |

> **All-in-One Windows App:** `sing-box v1.14.10` is bundled inside — auto-opens as Administrator with zero extra setup.

---

## Key Features

| Feature | Description |
| :--- | :--- |
| **Android → Android** | Full system-wide VPN tunnel powered by `hev-socks5-tunnel v2.18.0` (TCP + UDP) |
| **Android → Windows PC** | **Full TUN (All Apps)** via `sing-box` or **System Proxy** mode |
| **1-Scan Connect QR** | Scan from any phone QR scanner to join Wi-Fi & auto-connect |
| **Live Connected Devices Radar** | Floating orbiting device view with avatars & real-time status |
| **Per-Device Controls** | Tap any device for live `DOWN` / `UP` / `TOTAL` usage, **Pause/Resume**, or **Block/Unblock** |
| **Interactive Spotlight Tour** | Guided circular-highlight walkthrough on both Android & Windows |
| **Built-In Auto Updates** | Direct GitHub in-app downloader with live progress bar (Android & Windows) |
| **Offline App Sharing** | Send `VpnBridge.apk` via Bluetooth / Quick Share — zero internet needed |

---

## How It Works

```mermaid
flowchart LR
    V["Active Android VPN\n(V2Ray / NetMod / Any)"] --> H["Host Phone\nVpnBridge Share Mode\nSOCKS5 :10850 · HTTP :10851"]
    H -->|"Wi-Fi Hotspot"| A["Client Android\nhev-socks5-tunnel\nFull System VPN"]
    H -->|"Wi-Fi Hotspot"| W["Windows PC\nsing-box TUN / Proxy\nAll PC Apps"]
```

---

## Default Bridge Ports

| Service | Port | Protocol |
| :--- | :---: | :--- |
| SOCKS5 Proxy | `10850` | TCP + UDP Associate |
| HTTP / HTTPS Proxy | `10851` | HTTP CONNECT |
| Peer Registry (Radar) | `10852` | LAN HTTP (`/hello` · `/bye`) |

---

<div align="center">

## Support Development

VpnBridge is **100% free with zero ads**.  
To help keep it ad-free and support ongoing updates, consider donating a small amount of **USDT (TRC20)**. Thank you for your kindness!

```text
TEw4CAYq6BjKgfGDuQdS1jKwfkAoMkRhQK
```

[![Telegram](https://img.shields.io/badge/Telegram-@VpnBridge__official-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/VpnBridge_official)
[![GitHub](https://img.shields.io/badge/GitHub-sanugasandeshnew%2FVpnBridge-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sanugasandeshnew/VpnBridge)

<sub>Built with care by <b>Sanugasandesh</b></sub>

</div>