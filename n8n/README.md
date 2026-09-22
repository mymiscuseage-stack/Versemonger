# n8n (self-hosted, gratis) via Docker Compose

Setup ini menjalankan [n8n](https://n8n.io) versi self-hosted (Community
Edition, gratis) secara lokal lewat Docker Compose, dengan data yang
persisten dan zona waktu `Asia/Jakarta`.

## Prasyarat

- Docker Desktop terinstal dan berjalan (Mac/Windows) atau Docker Engine +
  Docker Compose plugin (Linux).

## Menjalankan

```bash
cd n8n
cp .env.example .env   # opsional, edit kalau mau ubah timezone dll
docker compose up -d
```

Buka **http://localhost:5678** di browser. Pada kunjungan pertama, n8n akan
minta membuat akun owner (nama, email, password) — ini tersimpan lokal, tidak
dikirim ke server n8n manapun.

## Cek status

```bash
docker compose ps
docker compose logs -f n8n
```

## Data persisten

Semua data n8n (workflow, credentials terenkripsi, riwayat eksekusi,
database SQLite internal) disimpan di named volume Docker `n8n_data`,
di-mount ke `/home/node/.n8n` di dalam container. Volume ini tetap ada
walau container dihentikan/dihapus (`docker compose down`), dan hanya
hilang kalau kamu jalankan `docker compose down -v` (menghapus volume juga).

Untuk backup manual:

```bash
docker run --rm -v n8n_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/n8n_data_backup.tar.gz -C /data .
```

## Zona waktu

`GENERIC_TIMEZONE` dan `TZ` di-set ke `Asia/Jakarta` (bisa diubah lewat
file `.env`). `GENERIC_TIMEZONE` dipakai n8n untuk scheduling (Cron
node, dsb), `TZ` untuk timestamp di level OS/container.

## Menghentikan

```bash
docker compose down       # stop, volume tetap ada (data aman)
docker compose down -v    # stop + hapus volume (data ikut hilang)
```

## Catatan keamanan

- `N8N_SECURE_COOKIE=false` sengaja dipakai supaya login berfungsi di
  `http://localhost` (bukan HTTPS). Kalau nanti setup ini diekspos ke
  jaringan/internet lewat domain dengan HTTPS (reverse proxy + TLS),
  set `N8N_SECURE_COOKIE=true` dan tambahkan `N8N_HOST`, `N8N_PROTOCOL=https`,
  `WEBHOOK_URL` sesuai domain tersebut.
- Jangan expose port 5678 langsung ke internet tanpa reverse proxy +
  autentikasi tambahan.
