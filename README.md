# Web Application Platform - Production & Deployment Documentation

Dokumentasi implementasi, deployment berbasis container, integrasi Cloudflare Tunnel, serta panduan operasional sistem web modern multi-tier.

---

## 📌 Ringkasan Cepat (Quick Overview)

Dokumentasi ini dirancang secara umum (*framework-agnostic best practices*) agar dapat diimplementasikan untuk berbagai arsitektur web berbasis container (Docker).

- **Dokumentasi Lengkap**: Silakan baca [`DOKUMENTASI_PROYEK.md`](./DOKUMENTASI_PROYEK.md)
- **Skrip Backup Database Otomatis**: Berada di [`scripts/backup_db.sh`](./scripts/backup_db.sh)

---

## 🚀 Perintah Cepat Operasional (Quick Commands)

```bash
# 1. Menjalankan seluruh service container
docker compose up -d

# 2. Memeriksa status kesehatan container
docker compose ps

# 3. Memeriksa live log aplikasi backend
docker compose logs -f web

# 4. Rebuild image dan restart service setelah update kode
docker compose up -d --build

# 5. Menjalankan migrasi database
docker compose exec web python manage.py migrate
```

Panduan lengkap mengenai instalasi, konfigurasi koneksi database, setup Cloudflare Tunnel (HTTPS), dan jadwal auto-backup crontab tersedia pada file **[DOKUMENTASI_PROYEK.md](./DOKUMENTASI_PROYEK.md)**.
