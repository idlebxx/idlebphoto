<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&duration=3000&pause=500&color=00F7FF&center=true&vCenter=true&width=700&lines=IDLEB+X;Forensic+Intelligence+Suite;Advanced+Metadata+Extraction;GPS+Forensics+%2B+OSINT" alt="Typing SVG" />

```

╔═══════════════════════════════════════════════════════════════════════════════╗
║                                                                               ║
║      ██▓▄▄▄█████▓ ██▓    ▓█████ ▄▄▄▄    ██▓    ██▒   █▓▓█████  ██▓▄▄▄█████▓    ║
║      ▓██▒▓  ██▒ ▓▒▓██▒    ▓█   ▀▓█████▄ ▓██▒   ▓██░   █▒▓█   ▀ ▓██▒▓  ██▒ ▓▒    ║
║      ▒██▒▒ ███░▒ ▒▒██░    ▒███  ▒██▒ ▄█▒██░    ▓██  █▒░▒███   ▒██▒▒ ███░▒ ▒    ║
║      ░██░▒ ███░ ▒░▒██░    ▒▓█  ▄▒██░█▀ ▒██░     ▒██ █░░▒▓█  ▄ ░██░░ ███░ ▒░    ║
║      ░██░░ █████▓ ░██████▒░▒████░▓█  ▀█▒░██████▒  ▒▀█░  ░▒████▒░██░░ █████▓     ║
║      ░▓  ░▓▒▒░ ░░ ░ ▒░▓  ░░░ ▒░ ░▒▓███▀▒░ ▒░▓  ░   ░ ░   ░░ ▒░ ░░▓  ░▓▒▒░ ░░    ║
║       ▒ ░▒ ░▒░  ░ ░ ░ ▒  ░ ░ ░  ░░▒   ░ ░ ░ ▒  ░ ░   ░    ░ ░  ░ ▒ ░▒ ░▒░  ░    ║
║       ▒ ░░  ░░░ ░   ░ ░      ░    ░       ░ ░      ░        ░    ▒ ░░  ░░░ ░    ║
║       ░   ░  ░ ░     ░  ░   ░  ░ ░         ░  ░      ░        ░  ░ ░  ░  ░ ░    ║
║                                                                               ║
║                 ADVANCED METADATA FORENSICS & OSINT TOOL                      ║
║                      Version 3.0 | Enterprise Grade                          ║
╚═══════════════════════════════════════════════════════════════════════════════╝

```

<br/>

[![Version](https://img.shields.io/badge/version-3.0-blue?style=for-the-badge&logo=github)](https://github.com/idlebx)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge&logo=opensourceinitiative)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Termux%20%7C%20Linux%20%7C%20macOS-black?style=for-the-badge&logo=linux)](https://termux.com)
[![Security](https://img.shields.io/badge/Security-Advanced-red?style=for-the-badge&logo=bugcrowd)]()

<br/>

> ### ⚡ **"Forensics at the speed of intelligence. Your digital evidence, weaponized."**

<br/>

</div>

---

## 🎯 **Overview**

**IDLEB X** is a professional-grade forensic intelligence suite designed for **OSINT investigators, security analysts, and digital forensic experts**. It extracts, analyzes, and sanitizes metadata from images, videos, and documents with precision and speed.

---

## ✨ **Key Features**

| Module | Capability | Output |
|--------|-----------|--------|
| 🔍 **Deep Analysis** | Extract ALL metadata tags | HTML Report + Terminal |
| 📍 **GPS Forensics** | Triangulate exact coordinates | Google Maps Link |
| 🧹 **Secure Scrub** | Remove 100% of metadata | Clean file + Backup |
| 📁 **Bulk Processing** | Sanitize entire directories | Automated batch cleaning |
| 🛡️ **Risk Detection** | Flag sensitive data | Color-coded alerts |
| 📊 **HTML Reports** | Professional documentation | Shareable evidence |

---

## 🚀 **Quick Installation**

### 📱 **Termux (Android)**
```bash
pkg update -y && pkg upgrade -y
pkg install git exiftool -y
git clone https://github.com/idlebx/IDLEB-X.git
cd IDLEB-X
chmod +x idlebx.sh
./idlebx.sh
```

💻 Linux / macOS

```bash
sudo apt update && sudo apt install exiftool -y   # Debian/Ubuntu
brew install exiftool                             # macOS
git clone https://github.com/idlebx/IDLEB-X.git
cd IDLEB-X
chmod +x idlebx.sh
./idlebx.sh
```

---

🎮 Usage Guide

```
┌─────────────────────────────────────────────────────────────────┐
│  🔧 SELECT OPERATION MODE                                      │
├─────────────────────────────────────────────────────────────────┤
│  [1] 🔍 Deep Analysis (HTML Report)                           │
│  [2] 📍 GPS Forensics (Map Locator)                           │
│  [3] 🧹 Secure Scrub (Single File + Backup)                   │
│  [4] 📁 Bulk Scrub (Entire Directory)                         │
│  [0] 🚪 Exit                                                   │
├─────────────────────────────────────────────────────────────────┤
│  📡 Contact: @idlebx2 | @xlb_me                                │
└─────────────────────────────────────────────────────────────────┘
```

---

📊 Sample HTML Report Preview

```
┌─────────────────────────────────────────────────────────────────┐
│  🔍 IDLEB X Forensic Report: image.jpg                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────────────┬────────────────────────────────────┐ │
│  │ Tag                  │ Value                              │ │
│  ├──────────────────────┼────────────────────────────────────┤ │
│  │ GPS Latitude         │ 35° 48' 30.08" N   ⚠️ RISK         │ │
│  │ GPS Longitude        │ 36° 39' 00.00" E   ⚠️ RISK         │ │
│  │ Camera Model         │ Galaxy A05s        ⚠️ RISK         │ │
│  │ Software Version     │ AP3A.240905.015    ⚠️ RISK         │ │
│  └──────────────────────┴────────────────────────────────────┘ │
│                                                                  │
│  🔍 Powered by IDLEB X | 📡 @idlebx2 | 📸 @xlb_me               │
└─────────────────────────────────────────────────────────────────┘
```

---

📂 Project Structure

```
IDLEB-X/
├── idlebx.sh              # Main executable
├── reports/               # HTML forensic reports
├── clean_output/          # Scrubbed files output
├── backups/               # Original file backups
├── LICENSE                # MIT License
└── README.md              # This file
```

---

📞 Contact & Support

<div align="center">

Platform Handle
📡 Telegram @idlebx2
📸 Instagram @xlb_me
🐙 GitHub idlebx

</div>

---

📜 License

```
MIT License - Free for personal and commercial use.
Copyright (c) 2026 MOOHAMED IDLEB X (IDLEB X)
```

---

<div align="center">

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   ⚡ "Empowering investigators with precision forensics." ⚡
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

⬆ Back to Top

</div>
