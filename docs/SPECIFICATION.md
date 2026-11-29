# Spesifikasi Teknis LokerDekat

Dokumen ini adalah ringkasan teknis yang diekstraksi dari `SPEC.json` (sumber kebenaran spesifikasi) dan diverifikasi terhadap kode. Untuk acceptance criteria lengkap, lihat [PRD.md](PRD.md); untuk susunan sistem, lihat [ARCHITECTURE.md](ARCHITECTURE.md).

## Identitas proyek

| Field | Nilai |
|---|---|
| Nama aplikasi | LokerDekat |
| Slug | `lokerdekat` |
| Platform | Web |
| Level proses | Dasar |
| Bahasa antarmuka | Indonesia (`id`) |
| Jumlah pengembang | 1 |
| Durasi | 1 minggu |
| Tanggal dibuat | 2026-10-25 |
| Alat AI yang diungkapkan | GitHub Copilot |
| Titik awal | Proyek baru |

## Masalah dan tujuan

**Masalah:** anak muda yang belum tahu ke mana harus melangkah hanya mengikuti grup lowongan dan informasi offline, sehingga belum ada satu tempat yang menunjukkan lowongan terdekat lengkap dengan nama PT, alamat, dan divisi yang lowong.

**Tujuan:**

1. Pengguna menemukan loker terdekat dalam hitungan detik lewat dasbor yang diurut dari jarak terkecil.
2. Admin mengelola data loker (tambah, ubah, nonaktif) tanpa menyentuh kode atau database.

**Non-tujuan:** tidak ada lamaran/unggah CV, pembayaran, notifikasi, chat antar pengguna, dan aplikasi mobile native.

## Pengguna dan kondisi

- Persona: pemuda di Probolinggo yang baru mencari kerja dan belum tahu harus mulai dari mana.
- Kondisi: antarmuka berbahasa Indonesia, perangkat spesifikasi rendah, pengguna dengan kebutuhan aksesibilitas.
- Peran: `user` (pencari kerja) dan `admin` (pengelola data loker).

## Fitur

| ID | Nama | Prioritas |
|---|---|---|
| `F1` | Masuk dan daftar akun | must |
| `F2` | Dasbor loker terurut terdekat | must |
| `F3` | Peta dan lokasi loker | must |
| `F4` | Kelola data loker (admin) | must |
| `F5` | Pencarian dan filter loker | should |
| `F6` | Simpan loker favorit | could |

Rincian acceptance criteria dan status implementasi ada di [PRD.md](PRD.md) dan [FEATURES.md](FEATURES.md).

## Teknologi

| Lapisan | Pilihan | Versi terverifikasi |
|---|---|---|
| Frontend/UI | Blade + Bootstrap 5 via CDN | Bootstrap 5.3.8 |
| Backend | Laravel | 13.38.0 (`composer.lock`) |
| Bahasa | PHP | 8.3.35 |
| Database | MySQL / MariaDB XAMPP | 10.1.32 lokal; 8.0/11.4 hosting |
| Autentikasi | Email + password, bcrypt bawaan Laravel | Tanpa verifikasi email |
| Hosting | XAMPP lokal + InfinityFree publik | `https://lokerdekat.rf.gd/loker/` |
| Pengujian | PHPUnit + Playwright | 12.5.40 / 1.64.1 |
| Peta | Leaflet + OpenStreetMap | 1.9.4 (CDN di `main`; self-host di cabang T-056/hosting) |
| Penyimpanan file | Lokal di `public/uploads` | Logo |

`stack.commands` (`SPEC.json`) menetapkan: `composer install`, `vendor/bin/pint --test`, `vendor/bin/phpunit`, `composer install --no-dev --optimize-autoloader`, `php artisan serve`, dan `cp .env.example .env && php artisan key:generate`. Tidak ada pemeriksaan tipe statis.

## Model data

### `users`

`id`, `name`, `email` (unik), `password`, `role` (`user`/`admin`), `email_verified_at`, `remember_token`, `created_at`, `updated_at`.

### `jobs`

`id`, `company_name`, `address`, `division`, `city`, `description`, `requirements`, `deadline`, `opens_at`, `closes_at`, `latitude` (decimal 10,7), `longitude` (decimal 10,7), `is_active`, `job_type`, `positions_needed`, `is_premium`, `posted_by`, `created_at`, `updated_at`.

Kolom `opens_at`, `closes_at`, `job_type`, `positions_needed`, dan `is_premium` ditambahkan lewat empat migrasi lanjutan setelah tabel awal.

### `favorites`

`id`, `user_id`, `job_id`, `created_at`, `updated_at`, dengan batas unik pada pasangan `(user_id, job_id)`.

Relasi Eloquent: `User::jobs()` (hasMany), `User::favorites()` (hasMany), `User::favoritedJobs()` (belongsToMany lewat `favorites`), `Job::postedBy()` (belongsTo), `Job::favoritedBy()` (belongsToMany). Detail ada di [ARCHITECTURE.md](ARCHITECTURE.md).

## Data pribadi dan privasi

- Kategori `personal_data`: `location_contact`.
- Data pribadi yang disimpan: nama, email, dan kata sandi dalam bentuk hash.
- **Koordinat lokasi pengguna tidak disimpan**; dikirim pada sesi permintaan untuk menghitung jarak lalu dibuang.
- Koordinat loker disimpan karena merupakan data lowongan, bukan data pengguna.
- Tidak ada data pribadi nyata pada seeder maupun tes.

## Keamanan

- Peran: `user`, `admin`.
- Otorisasi lewat middleware pada server; seluruh rute admin berada di `/admin` dan dijaga `['auth','admin']`.
- Form Request untuk seluruh validasi; pesan galat bahasa Indonesia.
- Rahasia hanya di `.env` lokal / pengelola rahasia hosting; `.env` tidak di-commit.
- Checklist OWASP Top 10:2025 ada di [SECURITY.md](SECURITY.md).

## Desain

- Nada: ramah dan mudah dibaca pelamar muda.
- Warna primer: `#0D9488`; tanpa mode gelap.
- Font: font bawaan Bootstrap 5 (`system-ui`).
- Target: WCAG 2.2 AA (kontras, fokus keyboard, label form, target sentuh ≥ 24×24 px).
- Detail token dan komponen ada di [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md).

## Platform web

- Rendering: fullstack framework (Blade server-side).
- i18n: tidak dipakai (antarmuka tunggal Bahasa Indonesia).
- SEO: tidak dioptimalkan khusus.
- Origin aman diperlukan untuk Geolocation API (`localhost` atau HTTPS); fallback memakai titik pusat Probolinggo dari `config/loker.php`.

## Risiko dan kendali

| Risiko | Kendali |
|---|---|
| Koordinat loker salah membuat urutan jarak menyesatkan | Admin wajib memilih titik lewat peta; validasi R2 |
| MariaDB 10.1 lebih lama dari dukungan Laravel terbaru | Versi diverifikasi saat instalasi; ADR-008 untuk charset `utf8` |
| Geolocation ditolak di origin tidak aman | Fallback pusat Probolinggo + pesan galat ramah |
| Waktu 1 minggu untuk 6 fitur | F1–F4 diprioritaskan; F5–F6 menyusul; keduanya akhirnya selesai |

Kendali pemilik proyek: `R1` (dasbor langsung menampilkan loker terdekat), `R2` (validasi field wajib loker), `R3` (panduan tiga langkah).

## Metrik keberhasilan

| Metrik | Target | Cara ukur |
|---|---|---|
| Urutan dasbor sesuai jarak | Semua kartu menaik dari jarak terkecil | Membandingkan angka jarak di kartu dengan perhitungan jarak data |
| Data input admin tampil lengkap | 10 loker baru muncul semua pada posisi jaraknya | Menambah 10 loker lewat panel admin lalu memeriksa dasbor |

## Fasilitas AI dalam aplikasi

Tidak ada. Tidak ada model, API eksternal berbayar, atau layanan AI yang dipakai pada runtime aplikasi.
