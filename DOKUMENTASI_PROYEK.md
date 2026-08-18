# Panduan Deployment & Operasional Produksi Aplikasi Web Multi-Tier
**Kategori:** Dokumentasi Implementasi Infrastruktur & Containerization  
**Lingkungan:** Production Server (Linux/Debian Environment)  

---

## 📋 Daftar Isi
1. [Gambaran Arsitektur Sistem (General Multi-Tier)](#1-gambaran-arsitektur-sistem-general-multi-tier)
2. [Panduan Menghubungkan Database ke Aplikasi (Step-by-Step)](#2-panduan-menghubungkan-database-ke-aplikasi-step-by-step)
3. [Panduan Instalasi & Deployment Berbasis Docker](#3-panduan-instalasi--deployment-berbasis-docker)
4. [Panduan Konfigurasi Environment & Keamanan Produksi](#4-panduan-konfigurasi-environment--keamanan-produksi)
5. [Panduan Konfigurasi Cloudflare Tunnel (SSL/HTTPS Publik)](#5-panduan-konfigurasi-cloudflare-tunnel-sslhttps-publik)
6. [Panduan Skrip Auto-Backup Database & Jadwal Crontab](#6-panduan-skrip-auto-backup-database--jadwal-crontab)
7. [Panduan Operasional, Monitoring, & Troubleshooting](#7-panduan-operasional-monitoring--troubleshooting)

---

## 1. Gambaran Arsitektur Sistem (General Multi-Tier)

Dokumentasi ini menerapkan pola arsitektur **Multi-Tier Containerized Web Architecture** yang bersifat umum (*framework-agnostic*). Pola ini memisahkan tanggung jawab sistem ke dalam lapisan-lapisan independen guna menjamin keamanan, skalabilitas, dan kemudahan pemeliharaan:

```
[ Klien / Browser Publik ]
            │ (HTTPS Aman via Cloudflare Tunnel)
            ▼
┌─────────────────────────────────────────────────────────────┐
│ 1. EDGE & INGRESS LAYER                                     │
│    Daemon Cloudflare Tunnel (cloudflared) pada Host         │
│    - SSL/TLS Termination otomatis                           │
│    - Proteksi DDoS & menyembunyikan IP publik host server   │
└───────────────────────────┬─────────────────────────────────┘
                            │ Forward HTTP (localhost:8080)
                            ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. WEB SERVER & REVERSE PROXY LAYER                         │
│    Container: Nginx / Gateway Proxy                         │
│    - Menangani Static Files & Media Storage langsung        │
│    - Reverse Proxy & load forwarding ke backend service     │
│    - Rate limiting & konfigurasi max body upload            │
└───────────────────────────┬─────────────────────────────────┘
                            │ Proxy Pass (Port 8000)
                            ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. APPLICATION & BACKEND SERVICE LAYER                      │
│    Container: App Web Service (Gunicorn / Node / Uvicorn)    │
│    - Menjalankan logika bisnis, API, dan router aplikasi    │
│    - Terisolasi di dalam virtual network Docker             │
└───────────────────────────┬─────────────────────────────────┘
                            │ TCP / Socket (Port 3306)
                            ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. PERSISTENCE & DATABASE LAYER                             │
│    Container: Database Engine (MariaDB / MySQL / PostgreSQL)│
│    - Terhubung via Docker internal service name             │
│    - Data tersimpan persisten di Docker Named Volume        │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Panduan Menghubungkan Database ke Aplikasi (Step-by-Step)

Berikut adalah prinsip dan instruksi umum langkah demi langkah untuk menghubungkan database ke aplikasi berbasis container:

### • Poin 1: Menyiapkan Jaringan Bersama (Docker Network & Service Discovery)
* Seluruh container (aplikasi dan database) harus berada dalam satu jaringan Docker yang sama (*Docker Bridge Network*).
* Komunikasi antar-container tidak menggunakan alamat IP fisik/host, melainkan menggunakan **nama service** (contoh: host database cukup diisi `db`).

### • Poin 2: Menetapkan Parameter Variabel Lingkungan (Environment Variables)
Aplikasi harus mengambil kredensial database secara dinamis melalui environment variable, bukan di-hardcode dalam kode program. Variabel standar yang diperlukan:
* `DB_ENGINE` / `DATABASE_ENGINE`: Driver database (contoh: `mysql`, `postgresql`, `sqlite3`).
* `DB_HOST`: Nama service container database (contoh: `db`).
* `DB_PORT`: Port standar database (contoh: `3306` untuk MySQL/MariaDB, `5432` untuk PostgreSQL).
* `DB_NAME`: Nama database yang akan digunakan aplikasi.
* `DB_USER`: Akun pengguna aplikasi (bukan akun root).
* `DB_PASSWORD`: Kata sandi pengguna database.

### • Poin 3: Memastikan Urutan Booting & Healthcheck (`depends_on`)
Database membutuhkan waktu beberapa detik untuk inisialisasi awal saat container dinyalakan. Agar aplikasi tidak crash karena mencoba terhubung sebelum database siap:
* Pasang **Health Check** pada service database.
* Konfigurasikan dependensi pada service aplikasi agar menunggu database berstatus *healthy*:
  ```yaml
  depends_on:
    db:
      condition: service_healthy
  ```

### • Poin 4: Memasang Driver / Client Database pada Runtime Aplikasi
Pastikan sistem runtime aplikasi memiliki library/driver konektor database yang sesuai:
* Python: `mysqlclient`, `psycopg2-binary`, atau `asyncmy`.
* Node.js: `mysql2`, `pg`, atau `typeorm`.
* PHP: `pdo_mysql` atau `pdo_pgsql`.

### • Poin 5: Inisialisasi Skema & Migrasi Database
Setelah koneksi terkonfigurasi, jalankan perintah migrasi skema melalui container aplikasi:
```bash
docker compose exec web <perintah-migrasi-aplikasi>
# Contoh Django: python manage.py migrate
# Contoh Node/Prisma: npx prisma migrate deploy
# Contoh Laravel: php artisan migrate --force
```

### • Poin 6: Verifikasi & Uji Konektivitas
Untuk memastikan database terhubung dan tabel berhasil dibuat:
1. Uji query dari dalam container database:
   ```bash
   docker exec -it <nama-container-db> mysql -u <user> -p<password> <database_name> -e "SHOW TABLES;"
   ```
2. Periksa log booting aplikasi untuk memastikan tidak ada error *connection refused* atau *access denied*:
   ```bash
   docker compose logs -f web
   ```

---

## 3. Panduan Instalasi & Deployment Berbasis Docker

### 3.1 Menjalankan Service untuk Pertama Kali
1. Masuk ke direktori root proyek:
   ```bash
   cd /path/to/project
   ```
2. Build image dan jalankan seluruh container di latar belakang (*detached mode*):
   ```bash
   docker compose up -d --build
   ```
3. Periksa status seluruh container:
   ```bash
   docker compose ps
   ```

### 3.2 Alur Pembaruan Kode & Redeployment
Jika terdapat pembaruan kode atau dependensi baru:
```bash
# 1. Update source code (misal via git pull)
# git pull origin main

# 2. Rebuild dan restart service web & proxy
docker compose up -d --build web nginx

# 3. Jalankan migrasi skema database jika ada perubahan model
docker compose exec web python manage.py migrate

# 4. Kumpulkan aset statis (static assets)
docker compose exec web python manage.py collectstatic --noinput
```

---

## 4. Panduan Konfigurasi Environment & Keamanan Produksi

Untuk kebutuhan deployment publik yang aman, seluruh parameter sensitif dipisahkan ke dalam file `.env`:

### 4.1 Template File `.env` Produksi
```ini
# --- Konfigurasi Keamanan Aplikasi ---
APP_SECRET_KEY=ganti-dengan-string-acak-yang-panjang-dan-unik
APP_DEBUG=False
APP_ALLOWED_HOSTS=domainanda.com,www.domainanda.com,localhost,127.0.0.1
APP_HTTPS=True

# --- Konfigurasi Database ---
MYSQL_DATABASE=appdb
MYSQL_USER=appuser
MYSQL_PASSWORD=password_db_yang_kuat
MYSQL_ROOT_PASSWORD=password_root_yang_sangat_kuat
MYSQL_HOST=db
MYSQL_PORT=3306

# --- Integrasi Pihak Ketiga (Opsional) ---
PAYMENT_GATEWAY_KEY=your_secret_key
NOTIFICATION_BOT_TOKEN=your_bot_token
```

### 4.2 Checklist Keamanan Produksi
* [ ] Pastikan `DEBUG` selalu bernilai `False` pada lingkungan produksi.
* [ ] Konfigurasikan `ALLOWED_HOSTS` dan `CSRF_TRUSTED_ORIGINS` hanya untuk domain resmi.
* [ ] Jangan pernah melakukan commit file `.env` ke public repository (masukkan ke `.gitignore`).

---

## 5. Panduan Konfigurasi Cloudflare Tunnel (SSL/HTTPS Publik)

Cloudflare Tunnel (`cloudflared`) memungkinkan aplikasi web diakses dari internet secara aman dengan HTTPS otomatis tanpa perlu membuka port router atau IP publik server.

### 5.1 Langkah 1: Instalasi `cloudflared` pada Host Server
```bash
# Unduh paket rilis cloudflared
curl -L --output cloudflared.deb https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb

# Pasang paket di sistem
sudo dpkg -i cloudflared.deb && rm cloudflared.deb
```

### 5.2 Langkah 2: Autentikasi Cloudflare
```bash
cloudflared tunnel login
```
*Buka URL otentikasi yang muncul di terminal pada browser, lalu pilih domain yang Anda kelola di Cloudflare.*

### 5.3 Langkah 3: Membuat Tunnel Baru
```bash
cloudflared tunnel create <nama-tunnel-anda>
```
*Perintah ini akan mencetak **Tunnel ID** (UUID) dan file kredensial JSON di `~/.cloudflared/<TUNNEL_ID>.json`.*

### 5.4 Langkah 4: Membuat File Konfigurasi Ingress
Buat file `~/.cloudflared/config.yml`:
```yaml
tunnel: <TUNNEL_ID>
credentials-file: /home/<user>/.cloudflared/<TUNNEL_ID>.json

ingress:
  - hostname: app.domainanda.com
    service: http://localhost:8080
  - service: http_status:404
```

### 5.5 Langkah 5: Routing DNS Domain
```bash
cloudflared tunnel route dns <nama-tunnel-anda> app.domainanda.com
```

### 5.6 Langkah 6: Menjalankan sebagai Systemd Service Otomatis
```bash
sudo cloudflared --config /home/<user>/.cloudflared/config.yml service install
sudo systemctl enable --now cloudflared
```

### 5.7 Langkah 7: Sinkronisasi Domain pada Aplikasi
Daftarkan domain publik pada `CSRF_TRUSTED_ORIGINS` di konfigurasi aplikasi web:
```python
CSRF_TRUSTED_ORIGINS = [
    https://app.domainanda.com,
    http://localhost:8080,
]
```

---

## 6. Panduan Skrip Auto-Backup Database & Jadwal Crontab

Skrip otomasi backup telah disiapkan di lokasi:  
`./scripts/backup_db.sh`

### 6.1 Karakteristik Skrip Backup
* Menjalankan dump database langsung dari container MariaDB/MySQL.
* Mengompresi hasil dump secara otomatis (`.sql.gz`).
* Menyimpan riwayat backup ke direktori terpusat: `~/backups/db/`.
* Mencatat riwayat dan status eksekusi pada file log `backup.log`.
* Memiliki fitur rotasi file (otomatis menghapus backup lebih dari 30 hari).

### 6.2 Cara Uji Coba Manual
```bash
bash ./scripts/backup_db.sh
```
*Periksa file hasil dump di `~/backups/db/`.*

### 6.3 Mengaktifkan Jadwal Cron Otomatis (Setiap Jam 12 Malam)
1. Buka editor crontab:
   ```bash
   crontab -e
   ```
2. Tambahkan baris jadwal berikut:
   ```cron
   0 0 * * * /bin/bash /path/to/project/scripts/backup_db.sh >> ~/backups/db/backup.log 2>&1
   ```
3. Simpan konfigurasi crontab.

### 6.4 Prosedur Restore Database dari Backup
Jika diperlukan pemulihan data:
```bash
# 1. Tentukan file backup target
RESTORE_FILE="~/backups/db/backup_<dbname>_YYYYMMDD_HHMMSS.sql.gz"

# 2. Masukkan data ke container database
gunzip < "$RESTORE_FILE" | docker exec -i <nama-container-db> mysql -u <db_user> -p<db_password> <db_name>

# 3. Restart container web
docker compose restart web
```

---

## 7. Panduan Operasional, Monitoring, & Troubleshooting

### 7.1 Monitoring Log Aplikasi
* **Melihat seluruh log secara real-time:**
  ```bash
  docker compose logs -f
  ```
* **Melihat log container tertentu (web/db/nginx):**
  ```bash
  docker compose logs -f web
  docker compose logs -f db
  docker compose logs -f nginx
  ```

### 7.2 Masuk ke Interactive Shell Aplikasi
```bash
docker compose exec web python manage.py shell
```

### 7.3 Troubleshooting Kasus Umum

| Gejala Masalah | Indikasi Penyebab | Solusi Penanganan |
| :--- | :--- | :--- |
| **502 Bad Gateway** | Service backend belum siap atau Gunicorn/App mengalami crash. | Jalankan `docker compose logs web` untuk memeriksa traceback error, lalu restart via `docker compose restart web`. |
| **CSRF Verification Failed** | Domain yang diakses belum terdaftar di `CSRF_TRUSTED_ORIGINS`. | Tambahkan skema `https://domainanda.com` ke file konfigurasi aplikasi, lalu restart service web. |
| **Static Files / CSS Gagal Dimuat** | Aset statis belum dikompilasi atau volume mapping Nginx terputus. | Jalankan `docker compose exec web python manage.py collectstatic --noinput` lalu reload Nginx (`docker compose restart nginx`). |
| **Database Connection Refused** | Service database belum selesai inisialisasi / parameter host salah. | Pastikan `DB_HOST` menggunakan nama service docker (`db`), bukan `localhost` / `127.0.0.1`. Cek kesehatan container via `docker compose ps`. |

---
*Dokumentasi ini disusun sebagai standar operasional prosedur (SOP) deployment dan pemeliharaan aplikasi web berbasis container.*
