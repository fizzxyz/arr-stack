☁️ Panduan Integrasi Google Drive dengan Rclone di VPS Linux
Panduan ini menjelaskan langkah demi langkah untuk menginstal, mengonfigurasi, dan memasang (mount) Google Drive menggunakan Rclone pada VPS Linux (Ubuntu/Debian) Anda. Setelah selesai, film yang selesai diunduh secara lokal oleh Transmission akan otomatis diunggah ke Google Drive dan diputar oleh Jellyfin secara langsung.

🛠️ Langkah 1: Instalasi Rclone di VPS
Hubungkan ke VPS Anda menggunakan SSH, lalu jalankan perintah berikut untuk menginstal Rclone versi terbaru secara resmi:

bash

sudo curl https://rclone.org/install.sh | sudo bash
🔑 Langkah 2: Otorisasi Google Drive (rclone config)
Karena VPS Linux Anda tidak memiliki tampilan grafis (GUI/Browser) untuk masuk ke akun Google, kita akan menggunakan metode otorisasi headless.

A. Di Komputer Lokal Anda (Laptop/PC)
Unduh Rclone untuk sistem operasi komputer lokal Anda (Windows/macOS) dari rclone.org/downloads.
Buka Terminal/PowerShell di komputer lokal Anda, lalu jalankan perintah berikut:
bash

rclone authorize "drive"
Browser Anda akan otomatis terbuka. Masuklah menggunakan akun Google Anda dan berikan izin akses.
Setelah berhasil, Terminal komputer lokal Anda akan menampilkan kode token panjang. Salin kode token tersebut (kita akan menempelkannya di VPS nanti).
B. Di VPS Linux Anda (Melalui SSH)
Jalankan perintah konfigurasi Rclone:
bash

rclone config
Ikuti instruksi interaktif berikut:
Ketik n untuk membuat Remote baru.
name: Ketik gdrive.
type: Ketik drive (atau cari nomor untuk Google Drive).
client_id & client_secret: Kosongkan saja (tekan Enter).
scope: Pilih 1 (Full access).
root_folder_id & service_account_file: Kosongkan (tekan Enter).
Edit advanced config?: Ketik n (No).
Use auto config?: Ketik n (No - karena kita menggunakan VPS tanpa browser).
result: Tempel (paste) kode token panjang yang Anda salin dari komputer lokal tadi.
Configure this as a Shared Drive?: Ketik n (No - kecuali Anda menggunakan Shared Drive).
Ketik y untuk mengonfirmasi bahwa semua setelan sudah benar.
Ketik q untuk keluar dari konfigurasi.
📁 Langkah 3: Membuat Folder Mount di VPS
Buatlah folder lokal di VPS yang akan bertindak sebagai "jendela" penghubung ke Google Drive Anda:

bash

sudo mkdir -p /mnt/gdrive
sudo chown -R 1000:1000 /mnt/gdrive
⚙️ Langkah 4: Membuat Systemd Service (Auto-Start Mount)
Agar Google Drive Anda otomatis terpasang saat VPS dinyalakan dan tetap berjalan meskipun Anda menutup koneksi SSH, kita harus membuatnya berjalan sebagai systemd service.

Buat file service baru menggunakan editor teks:
bash

sudo nano /etc/systemd/system/rclone.service
Tempelkan konfigurasi berikut ke dalam file tersebut:
ini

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
Simpan file (Ketik Ctrl+O, lalu Enter, kemudian keluar dengan Ctrl+X).
Muat ulang sistem service dan aktifkan agar otomatis berjalan saat VPS boot:
bash

sudo systemctl daemon-reload
sudo systemctl enable rclone.service
sudo systemctl start rclone.service
Periksa apakah Google Drive berhasil terpasang:
bash

df -h | grep gdrive
(Jika berhasil, Anda akan melihat /mnt/gdrive terdaftar dengan kapasitas penyimpanan Google Drive Anda).
🐳 Langkah 5: Penyesuaian File .env Docker
Sekarang Google Drive Anda sudah terpasang dengan sukses di VPS pada jalur /mnt/gdrive. Langkah terakhir adalah memberi tahu Docker Compose Anda untuk menggunakan folder tersebut.

Hubungkan variabel MEDIA_DIR di file .env proyek Docker Anda ke jalur mount tersebut:
ini

# File: c:\Project\jellyseer\.env
MEDIA_DIR=/mnt/gdrive
Buat subfolder di dalam Google Drive Anda (bisa lewat browser biasa di HP/laptop atau langsung di terminal VPS) dengan struktur berikut:
/mnt/gdrive/movies
/mnt/gdrive/tv
Karena unduhan Transmission tetap harus berada di lokal VPS (bukan di Google Drive), modifikasi bagian volume Transmission di file docker-compose.yml Anda agar mengarah ke SSD lokal VPS, bukan ke folder mount Google Drive:
yaml

# File: docker-compose.yml
  transmission:
    ...
    volumes:
      - ${BASE_DIR}/transmission/config:/config
      - /home/username/downloads:/downloads # Ganti dengan folder lokal di VPS Anda!
Jalankan kembali Docker stack Anda di VPS:
bash

docker compose up -d --remove-orphans
💡 Bagaimana Cara Kerjanya Sekarang?
Transmission mendownload film ke folder lokal VPS /home/username/downloads (sangat cepat & aman).
Setelah selesai 100%, Radarr akan menyalin file tersebut ke /mnt/gdrive/movies/ (yang merupakan Google Drive). 
Rclone mendeteksi file baru dan mengunggahnya ke server Google di latar belakang.
Jellyfin membaca langsung dari /mnt/gdrive/movies/ untuk streaming.