<div align="center">

# Eka Dashboard
### Universal Self-Hosted Linux Server & Bare-Metal Control Center

**English** | [Bahasa Indonesia](README.id.md)

![Version](https://img.shields.io/badge/version-1.4.0-blue?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Multi--Distro-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-78_App_Store-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![LXD](https://img.shields.io/badge/LXD%20%2F%20Incus-Containers-FF6B6B?style=for-the-badge&logo=canonical&logoColor=white)
![Tests](https://img.shields.io/badge/Unit_Tests-143%2F143_Passing-10B981?style=for-the-badge)
![License](https://img.shields.io/badge/Copyright-Eka%20Harefa-orange?style=for-the-badge)

<p align="center">
  <b>Eka Dashboard</b> is a lightweight, distro-agnostic web control center for Linux homelabs, mini PCs, ARM SBCs, cloud VPS, and bare-metal production servers. It unifies real-time hardware &amp; RAPL power telemetry, a 78-app Docker Store, LXD/Incus orchestration, multi-backend firewall management, OS updates, AdGuard DNS AdBlocker, offsite backups, and a PTY Web Terminal into one Glassmorphism interface.
</p>

<br />

<img src="docs/assets/demo.gif" alt="Eka Dashboard 10-second Live Demo" width="100%" />

<br />

[Overview](#-overview) • [Screenshots](#-screenshots) • [Key Features](#-key-features) • [Distro Support](#-multi-distro--environment-support) • [Quick Start](#-quick-start) • [Architecture](#-architecture--port-mapping) • [Troubleshooting](#-troubleshooting) • [Changelog](CHANGELOG.md)

---

</div>

## Overview

**Eka Dashboard** replaces fragmented server administration panels with a single portable control plane built on **Python Flask + Socket.IO + Modular Vanilla JS (Zero Inline JS)**. All host detection happens dynamically at runtime with zero hardcoded IPs, usernames, or devices. It runs seamlessly either as a **Docker container (`nsenter` to host kernel)** or **Native Linux/VPS service**, with **Optional Modules Opt-In** so uninstalled services stay clean without errors.

| Pillar | Highlights |
| :--- | :--- |
| **OS Portability** | Multi-distro (`apt`, `dnf`, `yum`, `pacman`, `apk`, `zypper`) & multi-arch (`x86_64`, `ARM64`) |
| **Deployment Modes** | Isolated Docker container (`nsenter` host bridge) or Native Linux / VPS service |
| **Self-Hosted App Store** | 78 curated apps across 12 categories + Smart 3-Tier Container Matcher for Compose stacks |
| **Telemetry & Power** | Live CPU/RAM/Disk/Network, Public NOC Wallboard, Intel/AMD RAPL & Battery/UPS Power Engine + global tariff calibration |
| **Frontend Architecture** | Cybernetic Glassmorphism ([DESIGN_SYSTEM.md](DESIGN_SYSTEM.md)), 100% separated `static/*.js`, desktop & mobile responsive |
| **Security & Reliability** | 143 automated unit tests (`unittest`), audit logging, granular RBAC (`owner`/`admin`/`operator`/`readonly`), isolated PTY sessions |

---

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <b>Main Control Center &amp; Live Telemetry</b><br /><br />
      <img src="docs/assets/dashboard.png" alt="Eka Dashboard Main Telemetry" width="100%" />
    </td>
    <td width="50%" align="center">
      <b>78-App Self-Hosted Docker Store</b><br /><br />
      <img src="docs/assets/app-store.png" alt="Eka Dashboard 78-App Store" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>Network Manager (Interfaces, Ports &amp; Diagnostics)</b><br /><br />
      <img src="docs/assets/network.png" alt="Eka Dashboard Network Manager" width="100%" />
    </td>
    <td width="50%" align="center">
      <b>Public NOC Wallboard (`/`)</b><br /><br />
      <img src="docs/assets/noc-wallboard.png" alt="Eka Dashboard Public NOC Wallboard" width="100%" />
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <b>Drive Health &amp; S.M.A.R.T. Inspector (`/smart`)</b><br /><br />
      <img src="docs/assets/drive-health.png" alt="Eka Dashboard Drive Health SMART" width="75%" />
    </td>
  </tr>
</table>

---

## Key Features

### 1. Live Telemetry, NOC Wallboard & Hardware Energy Engine (`/dashboard`, `/`, `/metrics`)
* **Real-Time Hardware Telemetry:** Multi-core CPU load, thermal sensors, RAM, storage, live network throughput, and a 6-card **Public NOC Wallboard (`/`)**.
* **Hardware Power & Energy Engine:** Reads actual wattage from **Intel/AMD RAPL** (`/sys/class/powercap`) and **Battery/UPS** (`/sys/class/power_supply`) with cross-architecture fallback.
* **Interactive Energy Detail & Global Calibration:** Click the **Energy** card for live wattage and projected kWh/cost breakdowns (hourly, daily, weekly, monthly, yearly) with 9 global currency presets + custom tariff/kWh in `/settings`.

### 2. Self-Hosted App Store & Smart Container Matcher (`/store`)
* **78 Curated Apps across 12 Categories:** AI & LLM (`Ollama`, `Open WebUI`, `n8n`, `Flowise`, `Qdrant`, `LibreChat`), Databases (`PostgreSQL`, `MariaDB`, `Redis`, `MongoDB`, `pgAdmin`, `MinIO`), Media (`Jellyfin`, `Plex`, `Immich`, `Navidrome`, `PhotoPrism`), Files (`Nextcloud`, `OnlyOffice`, `Obsidian Web`, `Syncthing`, `Stirling PDF`), Network (`AdGuard Home`, `Nginx Proxy Manager`, `Tailscale`, `WireGuard Easy`, `Cloudflared`, `RustDesk Server`), Monitoring (`Grafana`, `Prometheus`, `Uptime Kuma`, `Dozzle`, `Beszel`), Developer (`Portainer`, `Dockge`, `Gitea`, `Code-Server`, `PocketBase`), and more.
* **Smart 3-Tier Container Matcher:** Automatically detects containers deployed via App Store or external Docker Compose stacks while excluding sidecars (`runner`, `worker`, `exporter`).
* **1-Click Lifecycle & Live Logs:** Named Docker volumes, dynamic timezone injection (`{{AUTO_TZ}}`), custom Docker app deployment, and a unified **Manage Modal** (Start, Stop, Restart, Open UI, 150-line live logs, protected Uninstall).

### 3. LXD / Incus Orchestrator & Docker Panel (`/lxd`, `/panel_docker`)
* **LXD & Incus Containers:** Multi-project support (`--all-projects`), automatic binary detection (`lxc`/`incus`), LAN & Tailscale IP visibility, CPU/RAM/storage limits, port forwarding, and isolated root Web Terminal per container.
* **Docker Panel:** Inspect containers, ports, volumes, environment variables, and lifecycle controls.

### 4. DNS AdBlocker Suite & Reverse Proxy Shield (`/adblocker`, `/websites`)
* **AdGuard Home DNS Suite:** Protection toggles (SafeBrowsing, SafeSearch, Parental Control), 24h query charts, Top Blocked / Top Queried / Top Clients analytics, Live Query Log, and Custom Filter Editor.
* **Web Server & Security Shield:** Auto-detects `nginx`, `apache2`, `httpd`, and `caddy`; manages vhosts, syntax validation, SSL expiry monitoring, web archive backups, and SSH/scanner intrusion detection with 1-click `iptables` IP banning.

### 5. Multi-Backend Firewall, Services, Logs & Package Manager (`/firewall`, `/services`, `/logs`, `/packages`)
* **Central Firewall Manager:** Auto-detects `ufw` -> `firewalld` -> `nftables` -> `iptables` with numbered rules, SSH rate-limit presets, default policies, and raw ruleset inspection.
* **Services & Daemons:** Full `systemd` control (`start`, `stop`, `restart`, `enable`, `disable`, `mask`), PID/cgroup memory stats, and `journalctl` log viewer.
* **System Logs & SSH Audit:** Multi-filter `journalctl` explorer, cross-distro SSH auth audit (`/var/log/auth.log`, `/var/log/secure`, `journalctl`), and kernel `dmesg` ring buffer inspection.
* **Package & OS Updates:** Supports 6 package managers (`apt`, `dnf`, `yum`, `pacman`, `apk`, `zypper`), security vs regular classification, reboot-required detection, and dry-run upgrade simulator.

### 6. Drive Health S.M.A.R.T., Offsite Backup, Alerts & Scheduler (`/smart`, `/backup`, `/alerts`, `/scheduler`)
* **S.M.A.R.T. & RAID Inspector:** NVMe & SATA wear level, TBW, bad sectors, temperature, Power-On Hours, interactive Short/Long self-tests, and `mdadm` / ZFS pool inspection.
* **Disaster Recovery & Offsite Backup:** Multi-component snapshots (`manifest.json`), interactive archive inspector, **Rclone** cloud sync, and automated cron schedules.
* **Multi-Channel Alerting:** Threshold alerts (CPU, RAM, Storage, S.M.A.R.T., Reboot) via Telegram Bot, WhatsApp Gateway, or Generic Webhook (Discord/Slack).
* **Task Scheduler:** Visual Crontab & Systemd Timers manager with dry-run test console.

### 7. Web Terminal PTY, File Manager, VPN Mesh & SMB Sharing (`/terminal`, `/files`, `/vpn`, `/sharing`)
* **Web Terminal PTY:** Clean non-login interactive shell (`bash -i`), multi-tab, auto-resize (`TIOCSWINSZ`), and per-socket isolated PTY sessions.
* **Physical-Disk File Explorer & SMB Sharing:** Organizes host storage by real physical disks (`lsblk`), manages Samba shares with accurate LAN/Tailscale UNC/SMB paths, and monitors live `smbstatus` sessions.
* **VPN Mesh & Network Manager:** Tailscale Mesh (+ P2P Ping), WireGuard Hub (QR & `.conf` generator), ZeroTier, real-time port scanner (`ss`), Ping/DNS diagnostics, and routing table viewer.

---

## Multi-Distro & Environment Support

| Component | Supported Backends (Auto-Detected) |
| :--- | :--- |
| **Package Manager** | `apt` (Debian/Ubuntu), `dnf` / `yum` (Fedora/RHEL/Rocky/Alma), `pacman` (Arch/Manjaro), `apk` (Alpine), `zypper` (openSUSE) |
| **Firewall** | `ufw`, `firewalld`, `nftables`, `iptables` |
| **Web Server** | `nginx`, `apache2`, `httpd`, `caddy` |
| **Container Engine** | Docker Engine + LXD / Incus |
| **Host Execution Mode** | Docker Container (`nsenter` to host PID 1) or Native Linux / VPS |

---

## Quick Start

### Prerequisites
* Linux OS (`Ubuntu`, `Debian`, `Fedora`, `Rocky/Alma/RHEL`, `Arch`, `openSUSE`, or `Alpine`).
* Docker Engine (v20.10+) & Docker Compose Plugin (v2.0+) for container mode, **or** Python 3.9+ for Native Linux mode.

### Option 1: Interactive Universal Installer (Recommended)
Cross-distro, non-destructive installer supporting `--port`, `--dir`, `--reset-admin`, and `--shift-casaos`:
```bash
git clone https://github.com/recode-project/web_server.git eka_dashboard
cd eka_dashboard
chmod +x install.sh
sudo ./install.sh --port 80
```

### Option 2: Docker Compose
```bash
git clone https://github.com/recode-project/web_server.git eka_dashboard
cd eka_dashboard
docker compose up --build -d
docker compose ps
```

Open your browser and navigate to:
```text
http://<YOUR_SERVER_IP>/
```
On first launch, the **Setup Admin** wizard guides you through creating your initial administrator account.

For detailed native Linux and advanced deployment options, see [INSTALLATION.md](INSTALLATION.md).

---

## Architecture & Port Mapping

| Service / Protocol | Host Port | Container Port | Description |
| :--- | :--- | :--- | :--- |
| **Eka Dashboard Web UI** | `80` (customizable) | `5000` (TCP) | Main web control panel (configurable via `--port` or reverse proxy) |
| **AdGuard DNS Server** *(optional)* | `53` (TCP/UDP) | `53` (TCP/UDP) | Local network DNS ad-blocking resolver |
| **AdGuard Home Web UI** *(optional)* | `8053` (HTTP) | `80` (TCP) | Native AdGuard Home admin console |
| **LXD / Incus Socket** *(optional)* | Unix Socket | `/var/snap/lxd/common/lxd/unix.socket` | System container orchestration |
| **Docker Socket** *(optional)* | Unix Socket | `/var/run/docker.sock` | Container management & 78-App Store |

---

## Troubleshooting

### 1. Port 53 Conflict with `systemd-resolved`
On Ubuntu/Debian, `systemd-resolved` typically binds port 53 (`127.0.0.53:53`). To free port 53 for AdGuard Home:
```bash
sudo sed -i 's/#DNSStubListener=yes/DNSStubListener=no/' /etc/systemd/resolved.conf
sudo systemctl restart systemd-resolved
sudo ss -tulpn | grep :53
```

### 2. Updating to the Latest Version
Update an existing installation without losing configuration data:
```bash
cd eka_dashboard
git pull origin main
docker compose build
docker compose up -d
```

---

## Documentation & Changelog

* [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) — Glassmorphism design tokens, wallpaper formula, and UI guidelines.
* [INSTALLATION.md](INSTALLATION.md) — Detailed Docker & Native Linux installation guide.
* [ADBLOCKER_DOCS.md](ADBLOCKER_DOCS.md) — DNS AdBlocker router setup and filter documentation.
* [CHANGELOG.md](CHANGELOG.md) — Full technical changelog & Multi-Agent Sync log.

---

## Copyright & Ownership

© **2026 Eka Harefa**. All rights reserved.

All source code, architectural structure, UI design assets, and system logic in this repository are the intellectual property of **Eka Harefa** (`recode-project`).

**TERMS OF USE:**
* Copying, duplicating, re-uploading, or reselling this project's source code without explicit written permission from the copyright owner is strictly prohibited.
* Modifications for personal use are permitted provided that official **Eka Harefa** copyright attribution is preserved.
* Any infringement of intellectual property rights will be pursued under applicable copyright law.
