# 🎬 Panduan Setup Lengkap: Arr Stack & Jellyfin Media Server (Hybrid Local-Cloud)

Dokumen ini berisi panduan lengkap langkah-demi-langkah untuk melakukan deployment **Arr Stack** (Jellyseerr, Radarr, Sonarr, Prowlarr, Bazarr, Transmission, FlareSolverr) dan **Jellyfin Media Server** di VPS Linux (RAM 4GB / 2 Core Xeon Gold) dengan penyimpanan hybrid menggunakan **Google Drive** via **Rclone**.

---

## 🏗️ Konsep Penyimpanan Hybrid (PENTING!)
Untuk performa optimal dan menghemat kuota Google Drive API:
1. **Unduhan Torrent (Transmission):** Disimpan di **SSD Lokal VPS** (`LOCAL_DOWNLOADS`) agar penulisan file berjalan cepat dan aman dari blokir API Google.
2. **Perpustakaan Media Utama (Jellyfin, Radarr, Sonarr):** Disimpan di **Google Drive Cloud** (`GDRIVE_MOVIES` dan `GDRIVE_TV`) yang dipasang secara lokal menggunakan Rclone di `/mnt/gdrive/`. Radarr/Sonarr akan otomatis mengunggah film utuh ke Drive begitu unduhan selesai.

---

## 📁 Struktur Folder Proyek

Pastikan struktur folder pada VPS Anda mengikuti skema berikut:
```text
/home/username/arr-stack/         # Direktori Utama Proyek
├── docker-compose.yml
├── .env
├── data/                         # Folder Konfigurasi Aplikasi (Lokal SSD)
│   ├── jellyfin/, radarr/, sonarr/, prowlarr/, bazarr/, transmission/
└── media/                        # Folder Data Media Utama
    └── downloads/                # Folder Lokal unduhan mentah (Lokal SSD)
```

Dan folder di **Google Drive Cloud** Anda:
```text
Google Drive/
├── movies/                       # Folder Film (Terhubung ke Radarr & Jellyfin)
└── tv/                           # Folder TV Series (Terhubung ke Sonarr & Jellyfin)
```

---

## 🚀 LANGKAH 1: Persiapan Rclone & Mount Google Drive di VPS

Hubungkan ke VPS Anda menggunakan SSH, lalu lakukan konfigurasi Rclone berikut:

### 1. Instalasi Rclone di VPS
```bash
sudo curl https://rclone.org/install.sh | sudo bash
```

### 2. Otorisasi Akun Google Drive (rclone config)
Karena VPS Linux bersifat *headless* (tanpa browser), lakukan otorisasi dengan bantuan laptop lokal Anda:

1. **Di Laptop Lokal Anda:**
   * Unduh Rclone dari [rclone.org/downloads](https://rclone.org/downloads).
   * Buka Terminal/PowerShell lokal, ketik: `rclone authorize "drive"`.
   * Masuk menggunakan Google Drive Anda di browser yang muncul, lalu **salin kode token** yang tampil di terminal lokal.
2. **Di VPS Linux Anda:**
   * Jalankan `rclone config`.
   * Ketik **`n`** (New remote), beri nama **`gdrive`**.
   * Pilih tipe penyimpanan nomor **`24`** (`Google Drive` / `drive`).
   * Masukkan **`client_id`** dan **`client_secret`** Anda *(Disarankan membuatnya sendiri di Google Cloud Console agar koneksi stabil)*.
   * Pada pilihan **scope**, ketik **`1`** (Full access).
   * Ketik **`n`** pada *Edit advanced config* dan *Use auto config*.
   * Tempelkan kode token panjang yang Anda salin dari laptop lokal Anda ke kolom **result/config_token**.
   * Konfirmasi dengan ketik **`y`**, lalu keluar dengan ketik **`q`**.

### 3. Buat Folder Mount di VPS
```bash
sudo mkdir -p /mnt/gdrive
sudo chown -R 1000:1000 /mnt/gdrive
```

### 4. Setup Rclone Auto-Start (Systemd Service)
Agar Google Drive otomatis terpasang saat VPS dinyalakan dan koneksi tidak mati saat Anda keluar dari terminal SSH:

1. Buat file service baru:
   ```bash
   sudo nano /etc/systemd/system/rclone.service
   ```
2. Tempelkan konfigurasi berikut:
   ```ini
   [Unit]
   Description=Rclone Google Drive Mount
   AssertPathIsDirectory=/mnt/gdrive
   After=network-online.target

   [Service]
   Type=simple
   User=root
   ExecStart=/usr/bin/rclone mount gdrive: /mnt/gdrive \
     --config=/root/.config/rclone/rclone.conf \
     --allow-other \
     --dir-cache-time 1000h \
     --vfs-cache-mode writes \
     --vfs-cache-max-age 2h \
     --vfs-cache-max-size 10G \
     --buffer-size 32M \
     --log-level INFO \
     --log-file=/var/log/rclone.log
   ExecStop=/bin/umount -l /mnt/gdrive
   Restart=on-failure
   RestartSec=10

   [Install]
   WantedBy=multi-user.target
   ```
3. Simpan (Ketik `Ctrl+O`, lalu `Enter`, keluar dengan `Ctrl+X`).
4. Aktifkan dan jalankan servicenya:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable rclone.service
   sudo systemctl start rclone.service
   ```
5. Pastikan statusnya sukses: `df -h | grep gdrive`.

### 5. Buat Folder Library di Google Drive
```bash
mkdir -p /mnt/gdrive/movies /mnt/gdrive/tv
```

---

## 🚀 LANGKAH 2: Persiapan Folder & File Project

1. Pindahkan folder proyek `/jellyseer` dari laptop ke VPS Anda (misalnya ke `/home/username/arr-stack/`).
2. Masuk ke direktori proyek Anda di VPS, lalu buat folder penyimpanan lokal yang dibutuhkan:
   ```bash
   mkdir -p data/jellyfin/config data/jellyfin/cache data/jellyseerr/config data/radarr/config data/sonarr/config data/prowlarr/config data/bazarr/config data/transmission/config
   mkdir -p media/downloads
   ```
3. Salin file template `.env.example` menjadi `.env`:
   ```bash
   cp .env.example .env
   ```
4. Buka file `.env` di VPS, lalu **ubah setelan penyimpanan hybrid** menjadi mengarah ke Google Drive:
   ```ini
   LOCAL_DOWNLOADS=./media/downloads
   GDRIVE_MOVIES=/mnt/gdrive/movies
   GDRIVE_TV=/mnt/gdrive/tv
   ```

---

## 🚀 LANGKAH 3: Menjalankan Docker Compose

Jalankan perintah berikut untuk mengunduh image dan menyalakan seluruh stack di latar belakang:

```bash
docker compose up -d --remove-orphans
```

---

## 🔗 LANGKAH 4: Konfigurasi Integrasi Aplikasi (Web UI)

Berikut adalah daftar URL akses default di VPS Anda (ganti `localhost` dengan IP VPS Anda):

| Layanan | URL Port | Keterangan |
| :--- | :--- | :--- |
| **Homepage (Dashboard)** | `http://<IP-VPS>:3000` | Dasbor pemantauan utama |
| **Jellyfin** | `http://<IP-VPS>:8096` | Media Server Utama |
| **Jellyseerr** | `http://<IP-VPS>:5055` | Halaman request film |
| **Radarr** | `http://<IP-VPS>:7878` | Manajemen pencarian Film |
| **Sonarr** | `http://<IP-VPS>:8989` | Manajemen pencarian TV Series |
| **Prowlarr** | `http://<IP-VPS>:9696` | Indexer (Torrent Tracker) Manager |
| **Bazarr** | `http://<IP-VPS>:6767` | Pengunduh Subtitle otomatis |
| **Transmission** | `http://<IP-VPS>:9091` | Downloader Client |

### 1. Hubungkan Prowlarr ke Radarr & Sonarr
1. Buka **Prowlarr** > **Settings** > **Apps**.
2. Klik ikon `+` lalu pilih **Radarr** / **Sonarr**.
3. Masukkan URL internal kontainer Docker:
   - Radarr: `http://radarr:7878`
   - Sonarr: `http://sonarr:8989`
4. Ambil API Key dari menu **Settings > General** di masing-masing aplikasi (Radarr/Sonarr) lalu masukkan ke kolom API Key di Prowlarr. Klik **Save**.

### 2. Setup FlareSolverr di Prowlarr
Penting untuk melewati proteksi Cloudflare (Cloudflare Bypass) pada tracker torrent publik:
1. Buka **Prowlarr** > **Settings** > **Indexer Proxies**. Klik `+` (Add) dan pilih **FlareSolverr**.
2. Isi kolom berikut:
   * **Name**: FlareSolverr
   * **Tags**: `flaresolverr` (gunakan huruf kecil semua)
   * **Host**: `http://flaresolverr:8191`
3. Klik **Save**.
4. Untuk memaksa tracker (seperti 1337x) menggunakan FlareSolverr: Masuk ke **Settings > Indexers**, edit tracker pilihan Anda, cari kolom **Tags** di paling bawah, ketik `flaresolverr`, lalu klik **Save**.

### 3. Hubungkan Radarr/Sonarr ke Transmission & Tambahkan Remote Path Mapping
Langkah ini sangat penting agar file unduhan lokal di VPS terbaca oleh Radarr/Sonarr untuk dipindahkan ke Google Drive.
1. Buka **Radarr/Sonarr** > **Settings** > **Download Clients**. Klik `+` dan pilih **Transmission**.
2. Masukkan Host: `transmission`, Port: `9091`, beserta Username & Password sesuai yang Anda atur di `.env`. Klik **Save**.
3. **Tambahkan Remote Path Mapping (Wajib):**
   * Di halaman **Settings > Download Clients**, scroll ke paling bawah, klik `+` pada bagian **Remote Path Mappings**.
   * **Host**: `transmission`
   * **Remote Path**: `/downloads/`
   * **Local Path**: `/data/downloads/`
   * Klik **Save** (Simpan). Ulangi langkah ini di **Sonarr**.

### 4. Hubungkan Bazarr untuk Unduh Subtitle
1. Buka **Bazarr** > **Settings** > **Sonarr / Radarr**.
2. Aktifkan integrasi, masukkan Host: `sonarr` / `radarr` (port 8989 / 7878) dan salin API Key masing-masing.
3. Di **Settings > Languages**, tambahkan bahasa subtitle pilihan Anda (misalnya: *Indonesian*, *English*).

### 5. Aktifkan Widget Dasbor Homepage
1. Buka masing-masing aplikasi (Jellyfin, Radarr, Sonarr, Prowlarr, Bazarr) dan salin **API Key** mereka.
2. Buka file `.env` di VPS Anda, lalu tempelkan masing-masing API Key pada baris yang sesuai (`JELLYFIN_KEY`, `RADARR_KEY`, dll.).
3. Restart Homepage agar membaca kunci baru:
   ```bash
   docker compose restart homepage
   ```

---

## 🛠️ Tips Troubleshooting

### 1. Error: "Host validation failed" (Saat Menggunakan Cloudflare Tunnel / Reverse Proxy)
Secara bawaan, Homepage (Next.js) memblokir akses jika mendeteksi *hostname* (domain) yang tidak dikenal demi keamanan. Jika Anda mengakses dasbor melalui Cloudflare Tunnel (misalnya `https://homepage.domainanda.com`), Anda akan melihat error ini.

**Solusinya:**
1. Buka file **`.env`** di VPS Anda.
2. Cari variabel **`HOMEPAGE_ALLOWED_HOSTS`**.
3. Tambahkan domain Cloudflare Tunnel Anda (pisahkan dengan koma). Contoh:
   ```ini
   HOMEPAGE_ALLOWED_HOSTS=localhost,127.0.0.1,localhost:3000,homepage.domainanda.com
   ```
4. Jalankan ulang kontainer Homepage untuk menerapkan perubahan:
   ```bash
   docker compose up -d homepage
   ```

### 2. Permission Error (Linux/macOS)
Jika kontainer tidak bisa menulis data ke folder media lokal, pastikan kepemilikan folder diatur ke user Docker (PUID/PGID `1000`):
```bash
sudo chown -R 1000:1000 ./data ./media
```

