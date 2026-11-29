# Instalasi LokerDekat

Panduan ini mencakup instalasi lokal dengan XAMPP dan catatan penyebaran ke hosting. Versi yang tercatat di sini diverifikasi dari `composer.lock`, `package.json`, dan `.env.example` pada repository ini.

## Persyaratan sistem

| Komponen | Versi terverifikasi | Keterangan |
|---|---|---|
| PHP | 8.3.35 | CLI `C:\php83\php.exe`; ekstensi `pdo_mysql`, `mbstring`, `openssl`, `fileinfo` |
| Composer | 2.10.3 | Mengelola dependensi PHP |
| Laravel | 13.38.0 | Terkunci di `composer.lock` |
| XAMPP | Apache + MySQL/MariaDB 10.1.32 (lokal) | MySQL dipakai untuk `db_loker_v2` |
| Node.js | 24.21.0 + npm 11.19.0 | Hanya diperlukan untuk tes E2E Playwright |
| Browser | Chrome/Firefox/Edge terbaru | Diperlukan izin lokasi lewat `localhost` atau HTTPS |

> Aset CSS/JavaScript tidak memerlukan build untuk menjalankan aplikasi: Bootstrap dan Leaflet dimuat dari CDN. `npm run build` hanya dipakai oleh tooling Vite bila dikembangkan kemudian.

## Instalasi lokal (XAMPP)

1. Pastikan layanan **Apache** dan **MySQL** di XAMPP aktif.
2. Clone repository ke direktori web server, misalnya `C:\xampp\htdocs\loker`.
3. Pasang dependensi PHP:

   ```bash
   composer install
   ```

4. Siapkan berkas lingkungan dan kunci aplikasi:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. Buat database `db_loker_v2` dengan charset `utf8` melalui phpMyAdmin atau MySQL CLI. Charset `utf8` dipilih untuk kompatibilitas dengan MariaDB 10.1 di XAMPP (ADR-008). Nilai `DB_DATABASE`, `DB_USERNAME`, dan `DB_PASSWORD` di `.env` harus disesuaikan dengan database lokal Anda.

6. Jalankan migrasi dan seeder:

   ```bash
   php artisan migrate --seed
   ```

   `LokerSeeder` menghasilkan 260 loker aktif di 23 divisi di sekitar Kota Probolinggo, satu akun `admin`, dan satu akun pencari kerja (T-052).

7. Pastikan direktori berikut dapat ditulis: `storage/`, `storage/framework/`, `storage/logs/`, `bootstrap/cache/`, dan `public/uploads/`.

8. Buka aplikasi melalui Apache:

   - `http://localhost/loker/` — memakai jembatan `index.php` + `.htaccess` di root (ADR-005).
   - Atau jalankan `php artisan serve` lalu buka `http://127.0.0.1:8000`.

## Verifikasi instalasi

| Pemeriksaan | Hasil yang diharapkan |
|---|---|
| `GET /` | Halaman depan LokerDekat tampil |
| `GET /register` | Form pendaftaran tampil |
| Masuk dengan akun demo | Nama pengguna tampil di navbar dan diarahkan ke `/dasbor` |
| `/dasbor` dengan izin lokasi | Kartu loker menampilkan nama PT, alamat, divisi, dan jarak km |
| `/lowongan/{id}` | Peta Leaflet memuat marker pada koordinat loker |

### Akun demo lokal

| Peran | Email | Kata sandi |
|---|---|---|
| Admin | `admin@lokerdekat.test` | `password` |
| Pencari kerja | `pencari@lokerdekat.test` | `password` |

Kata sandi demo hanya berlaku untuk data hasil seeder **lokal**. Kata sandi pada website publik sudah diganti pemilik proyek pada 2026-11-26 sesuai catatan `PROGRESS.md`; jangan menganggap kata sandi demo berlaku di sana.

## Menjalankan pengujian

```bash
vendor/bin/pint --test
vendor/bin/phpunit
npx playwright test
```

`php artisan test` **tidak tersedia** pada Laravel 13.38.0 yang terpasang; gunakan `vendor/bin/phpunit`. Tes PHPUnit memakai SQLite in-memory melalui `phpunit.xml`, sehingga tidak menyentuh database lokal. Tes E2E memakai server `php artisan serve` dan database MySQL lokal, jadi Apache/MySQL harus aktif. Detail ada di [TESTING.md](TESTING.md) dan [EVALS.md](EVALS.md).

## Deploy ke hosting publik

Artefak dan prosedur lengkap ada di [DEPLOY.md](../DEPLOY.md) dan contoh konfigurasi produksi di `.env.hosting.example`. Ringkasnya: upload ke `htdocs/loker/`, isi `.env` produksi, import database, aktifkan SSL, lalu verifikasi dari perangkat lain. **Jangan pernah meng-commit `.env` yang sudah terisi.**

## Masalah umum

Lihat [TROUBLESHOOTING.md](TROUBLESHOOTING.md) untuk halaman 500, halaman putih, 404, E2E gagal, dan kegagalan migrasi `is_premium`.
