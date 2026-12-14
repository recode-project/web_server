<div align="center">

# Eka Dashboard
### Universal Self-Hosted Linux Server & Bare-Metal Control Center

[English](README.md) | **Bahasa Indonesia**

![Version](https://img.shields.io/badge/version-1.4.0-blue?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Multi--Distro-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-78_App_Store-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![LXD](https://img.shields.io/badge/LXD%20%2F%20Incus-Containers-FF6B6B?style=for-the-badge&logo=canonical&logoColor=white)
![Tests](https://img.shields.io/badge/Unit_Tests-143%2F143_Passing-10B981?style=for-the-badge)
![License](https://img.shields.io/badge/Copyright-Eka%20Harefa-orange?style=for-the-badge)

<p align="center">
  <b>Eka Dashboard</b> adalah pusat kendali server Linux serbaguna berbasis web untuk homelab, mini PC, SBC/ARM, VPS cloud, maupun server bare-metal produksi. Dirancang 100% portabel dan agnostik distro (Debian/Ubuntu, Fedora/RHEL, Arch, Alpine, openSUSE), menyatukan telemetri perangkat keras &amp; daya listrik RAPL, App Store 78 aplikasi Docker, orkestrasi LXD/Incus, firewall multi-backend, manajemen paket OS, DNS AdBlocker, backup offsite, hingga Web Terminal PTY dalam satu antarmuka Glassmorphism yang ringan.
</p>

<br />

<img src="docs/assets/demo.gif" alt="Demo Singkat 10 Detik Eka Dashboard" width="100%" />

<br />

[Ringkasan](#sekilas-pandang) • [Tangkapan Layar](#tangkapan-layar) • [Fitur Utama](#fitur-utama) • [Dukungan Distro](#dukungan-lingkungan--multi-distro) • [Instalasi Cepat](#panduan-instalasi-cepat) • [Arsitektur & Port](#arsitektur--port-mapping) • [Troubleshooting](#troubleshooting) • [Changelog](CHANGELOG.md)

---

</div>

## Sekilas Pandang

**Eka Dashboard** dibangun untuk menggantikan banyak panel terpisah dengan satu control plane ringan berbasis **Python Flask + Socket.IO + Vanilla Modular JS (Zero Inline JS)**. Seluruh deteksi sistem dilakukan secara dinamis saat runtime (tanpa hardcode IP, user, maupun perangkat), mendukung mode **Docker (`nsenter`)** maupun **Native Linux/VPS**, serta menyediakan kontrol visibilitas **Optional Modules Opt-In** agar fitur yang belum terpasang tetap rapi tanpa error.

| Aspek | Kemampuan Utama |
| :--- | :--- |
| **Portabilitas OS** | Multi-distro (`apt`, `dnf`, `yum`, `pacman`, `apk`, `zypper`) & multi-arsitektur (`x86_64`, `ARM64`) |
| **Mode Deployment** | Kontainer Docker terisolasi (`nsenter` ke kernel host) atau instalasi Native Linux / VPS |
| **App Store** | 78 aplikasi self-hosted terkurasi lintas 12 kategori + Smart 3-Tier Container Matcher untuk Docker Compose |
| **Telemetri & Daya** | CPU/RAM/Disk/Network real-time, Public NOC Wallboard, Hardware RAPL & Battery/UPS Power Engine + kalibrasi tarif global |
| **Arsitektur Frontend** | Modern Cybernetic Glassmorphism ([DESIGN_SYSTEM.md](DESIGN_SYSTEM.md)), 100% separasi berkas `static/*.js`, responsif desktop & mobile |
| **Keandalan** | Dilengkapi 143 unit test otomatis (`unittest`), audit log, RBAC (`owner`/`admin`/`operator`/`readonly`) |

---

## Tangkapan Layar

<table>
  <tr>
    <td width="50%" align="center">
      <b>Dashboard Utama &amp; Telemetri Real-Time</b><br /><br />
      <img src="docs/assets/dashboard.png" alt="Eka Dashboard Utama" width="100%" />
    </td>
    <td width="50%" align="center">
      <b>App Store 78 Aplikasi Self-Hosted</b><br /><br />
      <img src="docs/assets/app-store.png" alt="Eka Dashboard App Store" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>Network Manager (Antarmuka, Port &amp; Diagnostik)</b><br /><br />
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

## Fitur Utama

### 1. Live Telemetry, NOC Wallboard & Hardware Energy Engine (`/dashboard`, `/`, `/metrics`)
* **Telemetri Perangkat Keras:** Monitoring beban CPU multi-core, temperatur, penggunaan RAM, kapasitas disk, bandwidth jaringan live, serta **Public NOC Wallboard (`/`)** 6-kartu untuk pemantauan status armada server.
* **Hardware Power & Energy Engine:** Membaca daya aktual dari register fisik **Intel/AMD RAPL** (`/sys/class/powercap`) dan sensor **Battery/UPS** (`/sys/class/power_supply`) dengan fallback lintas arsitektur.
* **Interactive Energy Detail & Kalibrasi Global:** Klik kartu **Energy** membuka proyeksi kWh & biaya (per jam, harian, mingguan, bulanan, tahunan), preset 9 mata uang global + tarif/kWh kustom di `/settings`, serta reset counter kWh.

### 2. Self-Hosted App Store & Smart Container Matcher (`/store`)
* **78 Aplikasi Terkurasi (12 Kategori):** AI & LLM (`Ollama`, `Open WebUI`, `n8n`, `Flowise`, `Qdrant`, `LibreChat`), Database (`PostgreSQL`, `MariaDB`, `Redis`, `MongoDB`, `pgAdmin`, `MinIO`), Media (`Jellyfin`, `Plex`, `Immich`, `Navidrome`, `PhotoPrism`), Files (`Nextcloud`, `OnlyOffice`, `Obsidian Web`, `Syncthing`, `Stirling PDF`), Network (`AdGuard Home`, `Nginx Proxy Manager`, `Tailscale`, `WireGuard Easy`, `Cloudflared`, `RustDesk Server`), Monitoring (`Grafana`, `Prometheus`, `Uptime Kuma`, `Dozzle`, `Beszel`), Developer (`Portainer`, `Dockge`, `Gitea`, `Code-Server`, `PocketBase`), dan lainnya.
* **Smart 3-Tier Container Matcher:** Mendeteksi otomatis kontainer yang dipasang lewat App Store maupun Docker Compose / nama kustom sambil mengecualikan kontainer sidecar.
* **Lifecycle Manager & Live Logs:** Instalasi 1-klik dengan Docker Named Volumes + timezone dinamis (`{{AUTO_TZ}}`), dukungan Custom Docker App, serta **Manage Modal** (Start, Stop, Restart, Open UI, live 150-baris logs, dan Uninstall berproteksi).

### 3. LXD / Incus Orchestrator & Docker Panel (`/lxd`, `/panel_docker`)
* **Manajemen Kontainer LXD & Incus:** Dukungan multi-project (`--all-projects`), deteksi biner otomatis (`lxc`/`incus`), status IP LAN & Tailscale, kuota RAM/CPU/storage, port forwarding, serta Web Terminal root terisolasi.
* **Docker Container Panel:** Inspeksi kontainer, port, volume, environment variables, dan kontrol siklus hidup kontainer host.

### 4. AdBlocker DNS Suite & Web Reverse Proxy Shield (`/adblocker`, `/websites`)
* **AdGuard Home DNS Suite:** Master toggle proteksi, SafeBrowsing, SafeSearch, Parental Control, grafik query 24 jam, analitik Top Blocked / Top Queried / Top Clients, Live Query Log, dan Custom Filter Editor.
* **Web Server & Security Shield:** Deteksi multi-web-server (`nginx`, `apache2`, `httpd`, `caddy`), manajemen vhost, monitor SSL multi-domain, arsip backup web ZIP, serta deteksi serangan SSH/scanner dengan Ban IP `iptables`.

### 5. Firewall Multi-Backend, Services, Logs & Package Manager (`/firewall`, `/services`, `/logs`, `/packages`)
* **Central Firewall Manager:** Auto-deteksi lintas distro (`ufw` -> `firewalld` -> `nftables` -> `iptables`), aturan bernomor, preset SSH rate-limit, kebijakan default, dan inspeksi raw ruleset.
* **Services & System Daemons:** Kontrol penuh `systemd` (`start`, `stop`, `restart`, `enable`, `disable`, `mask`), inspeksi PID/memori cgroup, dan viewer `journalctl`.
* **System Logs & SSH Audit:** Explorer `journalctl` multi-filter, audit log SSH lintas distro (`/var/log/auth.log`, `/var/log/secure`, `journalctl`), dan kernel `dmesg`.
* **Package & OS Update Manager:** Mendukung 6 package manager (`apt`, `dnf`, `yum`, `pacman`, `apk`, `zypper`), klasifikasi security updates, deteksi reboot required, dan dry-run simulator.

### 6. Drive Health S.M.A.R.T., Backup Offsite, Alerting & Task Scheduler (`/smart`, `/backup`, `/alerts`, `/scheduler`)
* **Drive Health & S.M.A.R.T. Inspector:** Telemetri NVMe & SATA (suhu, wear level, TBW, bad sectors, Power-On Hours), runner Short/Long Self-Test, dan monitor Software RAID (`mdadm`) & ZFS Pool.
* **Disaster Recovery & Offsite Backup:** Snapshot multi-komponen (`manifest.json`), inspektur arsip interaktif, sinkronisasi cloud **Rclone**, dan penjadwalan cron otomatis.
* **Alerting Engine:** Notifikasi ambang batas (CPU, RAM, Storage, S.M.A.R.T., Reboot) via Telegram Bot, WhatsApp Gateway, maupun Generic Webhook (Discord/Slack).
* **Task Scheduler:** Visual manager Crontab & Systemd Timers lengkap dengan konsol dry-run tester.

### 7. Web Terminal PTY, File Manager, VPN Mesh & SMB Sharing (`/terminal`, `/files`, `/vpn`, `/sharing`)
* **Web Terminal PTY:** Konsol interaktif non-login (`bash -i`), multi-tab, auto-resize sinkron `TIOCSWINSZ`, dan isolasi PTY per sesi.
* **File Explorer & SMB Sharing:** Navigasi disk fisik host (`lsblk`) + manajemen Samba share dengan tautan UNC/SMB akurat dan monitor sesi `smbstatus`.
* **VPN Mesh & Network Manager:** Tailscale Mesh (+ P2P Ping), WireGuard Hub (generator QR & `.conf`), ZeroTier, port scanner (`ss`), diagnostik Ping/DNS, dan routing table.

---

## Dukungan Lingkungan & Multi-Distro

| Komponen | Backend yang Didukung Otomatis |
| :--- | :--- |
| **Package Manager** | `apt` (Debian/Ubuntu), `dnf` / `yum` (Fedora/RHEL/Rocky/Alma), `pacman` (Arch/Manjaro), `apk` (Alpine), `zypper` (openSUSE) |
| **Firewall** | `ufw`, `firewalld`, `nftables`, `iptables` |
| **Web Server** | `nginx`, `apache2`, `httpd`, `caddy` |
| **Container Engine** | Docker Engine + LXD / Incus |
| **Mode Eksekusi Host** | Docker Container (`nsenter` ke PID 1 host) atau Native Linux / VPS |

---

## Panduan Instalasi Cepat

### Prasyarat Sistem
* Sistem Operasi: Linux (`Ubuntu`, `Debian`, `Fedora`, `Rocky/Alma/RHEL`, `Arch/Garuda`, `openSUSE`, atau `Alpine`).
* Docker Engine (v20.10+) & Docker Compose Plugin (v2.0+) untuk mode kontainer, **atau** Python 3.9+ untuk mode Native Linux.

### Cara 1: Installer Universal Interaktif (`install.sh` — Disarankan)
```bash
git clone https://github.com/recode-project/web_server.git eka_dashboard
cd eka_dashboard
chmod +x install.sh
sudo ./install.sh --port 80
```

### Cara 2: Docker Compose Langsung
```bash
git clone https://github.com/recode-project/web_server.git eka_dashboard
cd eka_dashboard
docker compose up --build -d
docker compose ps
```

Akses dashboard melalui browser:
```text
http://<IP_SERVER_ANDA>/
```
Pada kunjungan pertama, halaman **Setup Admin** akan memandu pembuatan akun administrator pertama secara otomatis. Lihat [INSTALLATION.md](INSTALLATION.md) untuk panduan lengkap mode Native Linux.

---

## Arsitektur & Port Mapping

| Layanan / Protokol | Port Host | Port Kontainer | Deskripsi |
| :--- | :--- | :--- | :--- |
| **Eka Dashboard Web UI** | `80` (dapat dikustomisasi) | `5000` (TCP) | Antarmuka panel web utama |
| **AdGuard DNS Server** *(opsional)* | `53` (TCP/UDP) | `53` (TCP/UDP) | Resolver DNS lokal untuk perangkat jaringan |
| **AdGuard Home Web UI** *(opsional)* | `8053` (HTTP) | `80` (TCP) | Antarmuka web konsol native AdGuard Home |
| **LXD / Incus Socket** *(opsional)* | Local Unix Socket | `/var/snap/lxd/common/lxd/unix.socket` | Manajemen kontainer virtualisasi |
| **Docker Socket** *(opsional)* | Local Unix Socket | `/var/run/docker.sock` | Manajemen kontainer & App Store 78 aplikasi |

---

## Troubleshooting

### 1. Port 53 Bentrok dengan `systemd-resolved`
```bash
sudo sed -i 's/#DNSStubListener=yes/DNSStubListener=no/' /etc/systemd/resolved.conf
sudo systemctl restart systemd-resolved
sudo ss -tulpn | grep :53
```

### 2. Memperbarui Dashboard ke Versi Terbaru
```bash
cd eka_dashboard
git pull origin main
docker compose build
docker compose up -d
```

---

## Dokumentasi & Riwayat Pembaruan

* [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) — Standar desain Glassmorphism dan token antarmuka.
* [INSTALLATION.md](INSTALLATION.md) — Panduan instalasi Docker & Native Linux.
* [ADBLOCKER_DOCS.md](ADBLOCKER_DOCS.md) — Panduan konfigurasi router & filter AdBlocker DNS.
* [CHANGELOG.md](CHANGELOG.md) — Riwayat pembaruan teknis & catatan Multi-Agent Sync.

---

## Hak Cipta & Kepemilikan

© **2026 Eka Harefa**. Seluruh hak cipta dilindungi undang-undang.

Seluruh kode sumber (*source code*), struktur arsitektur, aset desain antarmuka, dan algoritma logika sistem di dalam repositori ini adalah karya cipta dan milik eksklusif dari **Eka Harefa** (`recode-project`).

**KETENTUAN PENGGUNAAN:**
* Dilarang keras menyalin, menduplikasi, mempublikasikan ulang (*re-upload*), atau memperjualbelikan kode proyek ini tanpa izin tertulis resmi dari pemilik hak cipta.
* Modifikasi untuk kebutuhan personal diizinkan selama tidak menghilangkan atribusi hak cipta resmi **Eka Harefa**.
* Segala bentuk pelanggaran hak kekayaan intelektual akan ditindaklanjuti sesuai dengan hukum perlindungan hak cipta yang berlaku.
