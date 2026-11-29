# Konfigurasi LokerDekat

Semua rahasia berada di berkas `.env` lokal dan **tidak pernah di-commit**. Dua templat resmi tersedia: `.env.example` untuk lokal dan `.env.hosting.example` untuk hosting publik. Keduanya tidak berisi kunci terisi.

## Variabel lingkungan utama

Nilai default di bawah diambil dari `.env.example`; sesuaikan dengan lingkungan Anda.

| Variabel | Nilai contoh | Fungsi |
|---|---|---|
| `APP_NAME` | `LokerDekat` | Nama aplikasi di header dan pesan |
| `APP_ENV` | `local` | Mode aplikasi; produksi memakai `production` |
| `APP_KEY` | kosong di templat, diisi `php artisan key:generate` | Kunci enkripsi Laravel; wajib terisi |
| `APP_DEBUG` | `true` di templat; `false` di produksi | Tampilan detail galat; matikan di produksi |
| `APP_URL` | `http://localhost/loker` | Basis URL untuk tautan dan pengiriman lokasi |
| `DB_CONNECTION` | `mysql` | Driver database |
| `DB_HOST` | `127.0.0.1` | Host MySQL |
| `DB_PORT` | `3306` | Port MySQL |
| `DB_DATABASE` | `db_loker_v2` | Nama database |
| `DB_USERNAME` | `root` | Pengguna database |
| `DB_PASSWORD` | kosong di templat | Kata sandi database (rahasia) |
| `DB_CHARSET` | `utf8` | Charset sesuai ADR-008 untuk MariaDB 10.1 |
| `SESSION_DRIVER` | `database` | Sesi disimpan di tabel `sessions` |
| `QUEUE_CONNECTION` | `sync` | Antrean dimatikan sesuai ADR-007 |
| `CACHE_STORE` | `database` | Penyimpanan cache |
| `BCRYPT_ROUNDS` | dari templat | Faktor biaya hash kata sandi |
| `MAIL_MAILER` | dari templat | Tidak dipakai untuk verifikasi email (sesuai `SPEC.json`) |

Templat hosting menambahkan `SESSION_SECURE_COOKIE=true` dan `APP_URL=https://lokerdekat.rf.gd/loker` karena Geolocation API hanya tersedia di origin aman (HTTPS atau `localhost`).

## Konfigurasi lokasi default

`config/loker.php` menyimpan titik cadangan yang dipakai saat pengguna menolak atau belum memberikan izin lokasi:

```php
'lokasi_default' => [
    'lat' => -7.7145,
    'lng' => 113.2146,
    'nama' => 'pusat Kota Probolinggo',
],
```

Nilai ini adalah alun-alun Kota Probolinggo dan keputusannya tercatat di **ADR-009** pada [DECISIONS.md](DECISIONS.md). Koordinat **pengguna** tidak pernah disimpan: nilai dikirim pada permintaan `/dasbor`, dipakai `DashboardController` untuk menghitung jarak, lalu dibuang setelah respons. Koordinat **loker** memang disimpan di tabel `jobs` dan wajib diisi admin lewat klik peta (R2).

## Konfigurasi pengujian

`phpunit.xml` menimpa sebagian variabel lingkungan agar tes tidak menyentuh data kerja:

| Variabel | Nilai saat tes |
|---|---|
| `APP_ENV` | `testing` |
| `DB_CONNECTION` | `sqlite` |
| `DB_DATABASE` | `:memory:` |
| `CACHE_STORE` | `array` |
| `SESSION_DRIVER` | `array` |
| `QUEUE_CONNECTION` | `sync` |
| `BCRYPT_ROUNDS` | `4` |

Perintah tes yang benar adalah `vendor/bin/phpunit`. Laravel 13.38.0 yang terpasang **tidak memiliki** perintah `php artisan test`.

## Cache konfigurasi

Bila cache produksi aktif (`config:cache`, `route:cache`, `view:cache`), jalankan `php artisan optimize:clear` sebelum tes agar nilai dari `phpunit.xml` benar-benar dipakai. Bangun ulang cache setelah seluruh gerbang lulus. Aturan ini tercatat di [EVALS.md](EVALS.md) bagian Deploy Gate dan [LESSONS.md](LESSONS.md).

## Aset eksternal

| Aset | Sumber pada cabang `main` | Catatan |
|---|---|---|
| Bootstrap 5.3.8 | CDN jsDelivr, tautan di `resources/views/layouts/app.blade.php` | Tidak ada dependensi build untuk menjalankan aplikasi |
| Leaflet 1.9.4 | Aset self-host di `public/vendor/leaflet/`, dimuat via `asset()` di halaman detail dan form admin | Sudah masuk `main` lewat PR #24 dan dipasang di hosting; ubin tetap memakai OpenStreetMap |
| Ubin peta | OpenStreetMap | Diperlukan koneksi jaringan; alamat teks tetap tampil bila ubin gagal |

## Daftar periksa sebelum produksi

- [ ] `.env` produksi berisi `APP_KEY`, bukan `.env.example` yang masih kosong.
- [ ] `APP_DEBUG=false` dan `APP_ENV=production`.
- [ ] `APP_URL` memakai HTTPS dan sesuai domain.
- [ ] `SESSION_SECURE_COOKIE=true`.
- [ ] Kredensial database berasal dari panel hosting, bukan dari repository.
- [ ] Folder `storage/` dan `bootstrap/cache/` dapat ditulis.
- [ ] Tidak ada berkas `.env`, `*.pem`, atau `*.key` yang ikut ter-commit.
