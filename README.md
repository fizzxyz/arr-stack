# 🎬 Simplified Arr Stack & Media Server Docker Setup

Repositori ini berisi konfigurasi lengkap **Arr Stack** (Jellyseerr, Radarr, Sonarr, Prowlarr, Bazarr, Transmission, FlareSolverr) dan **Jellyfin** Media Server, lengkap dengan dasbor monitoring **Homepage** yang dikonfigurasi secara rapi dan dinamis.

---

## 📁 Struktur Folder Media Terpadu (PENTING!)

Agar proses import file media dari Transmission ke library Radarr/Sonarr terjadi secara instan tanpa membebani disk (disebut **Hardlink** atau **Atomic Move**), kita memetakan folder media di `.env` ke `MEDIA_DIR=./media`. 

Pastikan struktur folder di dalam folder `./media` Anda mengikuti struktur berikut:
```text
./media/
├── downloads/        # Tempat Transmission menyimpan file yang sedang/selesai diunduh
│   └── torrents/     # Khusus untuk file dari Radarr/Sonarr via Transmission
├── movies/           # Terhubung ke Radarr & Jellyfin
└── tv/               # Terhubung ke Sonarr & Jellyfin
```

---

## 🚀 Cara Menjalankan Stack

### Langkah 1: Kloning & Persiapan Folder
Buka PowerShell/Terminal di direktori project `c:\Project\jellyseer\`, lalu jalankan perintah berikut untuk membuat struktur folder yang dibutuhkan secara otomatis:

```powershell
mkdir -Force data/jellyfin/config, data/jellyfin/cache, data/jellyseerr/config, data/radarr/config, data/sonarr/config, data/prowlarr/config, data/bazarr/config, data/transmission/config
mkdir -Force media/downloads/torrents, media/movies, media/tv
```

### Langkah 2: Jalankan Docker Compose
Jalankan perintah berikut untuk mengunduh image dan menjalankan seluruh container di latar belakang (*background*):

```bash
docker compose up -d --remove-orphans
```

### Langkah 3: Akses Layanan & Konfigurasi
Berikut adalah daftar URL port lokal untuk mengakses setiap layanan:

| Layanan | URL Port | Keterangan |
| :--- | :--- | :--- |
| **Homepage (Dashboard)** | [http://localhost:3000](http://localhost:3000) | Dasbor pemantauan utama |
| **Jellyfin** | [http://localhost:8096](http://localhost:8096) | Media Server Utama untuk menonton film/series |
| **Jellyseerr** | [http://localhost:5055](http://localhost:5055) | Tempat request Film & TV Series |
| **Radarr** | [http://localhost:7878](http://localhost:7878) | Manajemen & pencarian Film |
| **Sonarr** | [http://localhost:8989](http://localhost:8989) | Manajemen & pencarian TV Series |
| **Prowlarr** | [http://localhost:9696](http://localhost:9696) | Indexer Manager |
| **Bazarr** | [http://localhost:6767](http://localhost:6767) | Pengunduh Subtitle otomatis |
| **Transmission** | [http://localhost:9091](http://localhost:9091) | Torrent Download Client |
| **FlareSolverr** | [http://localhost:8191](http://localhost:8191) | Proxy pemintas Cloudflare |

---

## 🔗 Panduan Integrasi Alur Proses

### 1. Hubungkan Prowlarr ke Radarr & Sonarr
1. Buka **Prowlarr** > **Settings** > **Apps**.
2. Klik ikon `+` untuk menambahkan aplikasi baru (pilih Radarr atau Sonarr).
3. Masukkan URL internal docker:
   - Radarr: `http://radarr:7878`
   - Sonarr: `http://sonarr:8989`
4. Ambil API Key dari menu **Settings > General** di masing-masing aplikasi (Radarr/Sonarr) lalu masukkan ke kolom API Key di Prowlarr.
5. Klik **Save**. Sekarang, tracker Torrent yang Anda tambahkan di Prowlarr akan tersinkronisasi otomatis ke semua aplikasi Arr.

### 1.5. Setup FlareSolverr di Prowlarr (Untuk Melewati Proteksi Cloudflare)
FlareSolverr membantu Prowlarr mencari torrent pada tracker publik yang dilindungi Cloudflare (misal: 1337x, YTS).
1. Buka **Prowlarr** > **Settings** > **Indexer Proxies**.
2. Klik `+` (Add) dan pilih **FlareSolverr**.
3. Isi kolom berikut:
   *   **Name**: FlareSolverr
   *   **Tags**: `flaresolverr` (gunakan huruf kecil semua)
   *   **Host**: `http://flaresolverr:8191` (URL internal Docker)
4. Klik **Test** untuk memastikan status sukses, lalu klik **Save**.
5. Untuk memaksa suatu indexer menggunakan FlareSolverr: Pergi ke **Settings > Indexers**, pilih tracker yang ingin Anda atur, cari kolom **Tags** di paling bawah, masukkan tag `flaresolverr`, lalu klik **Save**.

### 2. Hubungkan Radarr/Sonarr ke Transmission (Download Client)
1. Buka **Radarr/Sonarr** > **Settings** > **Download Clients**.
2. Klik `+` dan pilih **Transmission**.
3. Isi konfigurasi berikut:
   - **Host**: `transmission` (gunakan nama service docker)
   - **Port**: `9091`
   - **Username & Password**: Isi sesuai yang Anda atur di `.env` (default: `admin` / `admin_secure_password_123`).
4. Klik **Test** untuk memastikan koneksi berhasil, lalu klik **Save**.
5. **Tambahkan Remote Path Mapping (PENTING untuk menghindari error "directory does not exist"):**
   * Di menu **Settings > Download Clients**, scroll ke paling bawah ke bagian **Remote Path Mappings**, lalu klik `+` (Add).
   * **Host**: `transmission` (Pilih nama client yang Anda buat tadi)
   * **Remote Path**: `/downloads/` (Jalur download internal Transmission)
   * **Local Path**: `/data/downloads/` (Jalur akses file di kontainer Radarr/Sonarr)
   * Klik **Save** (Simpan). Ulangi langkah ini di **Sonarr**.

### 3. Hubungkan Bazarr untuk Unduh Subtitle Otomatis
1. Buka **Bazarr** > **Settings** > **Sonarr / Radarr**.
2. Nyalakan integrasi, lalu isi:
   - **Host**: `sonarr` / `radarr` (port 8989 / 7878)
   - **API Key**: Ambil API Key dari Sonarr / Radarr Anda.
3. Masukkan path mapping jika diperlukan, namun karena volume kita sama (`/data`), Anda hanya perlu menyamakan root path `/data` di konfigurasi Bazarr.
4. Di **Settings > Languages**, tambahkan bahasa subtitle pilihan Anda (misalnya: *Indonesian*, *English*).

### 4. Aktifkan Widget Dasbor Homepage (PENTING)
Agar dasbor di `http://localhost:3000` dapat menampilkan statistik live (seperti jumlah download di Transmission, status streaming Jellyfin, film hilang di Radarr, dll.):
1. Buka masing-masing aplikasi (Jellyfin, Radarr, Sonarr, Prowlarr, Bazarr).
2. Pergi ke halaman Pengaturan/Profile untuk menyalin **API Key**.
3. Buka file `.env` di komputer Anda, lalu tempelkan API Key tersebut di baris variabel yang sesuai:
   ```ini
   JELLYFIN_KEY=api_key_jellyfin_anda
   RADARR_KEY=api_key_radarr_anda
   ...
   ```
4. Setelah memperbarui `.env`, jalankan perintah berikut untuk me-restart Homepage agar membaca API Key yang baru:
   ```bash
   docker compose restart homepage
   ```

---

## 🛠️ Tips Troubleshooting
*   **Permission Error (Linux/macOS)**: Jika kontainer tidak bisa menulis data ke folder media, pastikan kepemilikan folder diatur ke user Anda:
    ```bash
    sudo chown -R 1000:1000 ./data ./media
    ```
