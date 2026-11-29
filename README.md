# LokerDekat

**Website info loker yang mengurutkan lowongan dari yang paling dekat ke lokasi pengguna.**<br>
*Lengkap dengan peta lokasi, divisi yang lowong, dan daftar loker favorit — khusus pencari kerja di Kota Probolinggo.*

[![Demo](https://img.shields.io/badge/Demo-lokerdekat.rf.gd-0D9488?logo=globe&logoColor=white)](https://lokerdekat.rf.gd/loker/) [![CI](https://github.com/muhammadhabibullah59924-hub/loker/actions/workflows/ci.yml/badge.svg)](https://github.com/muhammadhabibullah59924-hub/loker/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Laravel](https://img.shields.io/badge/Laravel-13.38.0-FF2D20?logo=laravel&logoColor=white)](https://laravel.com) [![PHP](https://img.shields.io/badge/PHP-8.3.35-777BB4?logo=php&logoColor=white)](https://www.php.net) [![MySQL](https://img.shields.io/badge/MySQL-MariaDB-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com) [![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.8-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com) [![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900)](https://leafletjs.com)

[Demo langsung](https://lokerdekat.rf.gd/loker/) · [Dokumentasi](docs/README.md) · [Instalasi](docs/INSTALLATION.md) · [Panduan penggunaan](docs/PANDUAN_PENGGUNAAN.md) · [Arsitektur](docs/ARCHITECTURE.md) · [Changelog](docs/CHANGELOG.md)

---

## Ringkasan proyek

Anak muda di Probolinggo sering hanya mengikuti grup lowongan tanpa tahu ke mana harus melangkah dan mana yang benar-benar bisa didatangi. **LokerDekat** menyajikan lowongan yang **diurutkan dari yang paling dekat** ke lokasi pengguna, lengkap dengan nama PT, alamat jalan, divisi yang lowong, dan peta lokasi.

- **Tujuan:** membantu pencari kerja menemukan loker terdekat dalam hitungan detik, dan memungkinkan admin mengelola katalog loker tanpa menyentuh kode atau database.
- **Fokus:** informasi lowongan, bukan lamaran. Tidak ada fitur unggah CV, pembayaran, notifikasi, chat, aplikasi native, maupun AI di dalam aplikasi.
- **Data:** seluruh loker bersifat fiktif hasil seeder untuk demonstrasi (260 loker, 23 divisi).
- **Privasi:** koordinat lokasi pengguna hanya dipakai selama sesi untuk menghitung jarak dan **tidak disimpan ke basis data**.
- **Pengguna:** pencari kerja (melihat, mencari, menyimpan favorit) dan pengelola (mengelola katalog loker lewat panel admin).

Proyek ini berjalan di level proses **dasar**: satu pengembang, satu minggu, dengan gerbang kualitas yang dijalankan lokal sebelum PR. Spesifikasi lengkap ada di [`SPEC.json`](SPEC.json) dan ringkasannya di [dokumen spesifikasi](docs/SPECIFICATION.md).

---

## Tampilan aplikasi

### Antarmuka pencari kerja

| | |
|---|---|
| [![Halaman depan LokerDekat](docs/screenshots/landing.png)](docs/screenshots/landing.png) **1. Halaman depan (F2, R3)** — hero, contoh kartu loker, keunggulan, FAQ, dan panduan tiga langkah: izinkan lokasi → lihat urutan terdekat → buka detail. | [![Masuk ke LokerDekat](docs/screenshots/login.png)](docs/screenshots/login.png) **2. Masuk / daftar (F1)** — kartu form di kiri dan panel gradien berisi keunggulan di kanan. |
| [![Statistik dan filter dasbor](docs/screenshots/dashboard-statistik.png)](docs/screenshots/dashboard-statistik.png) **3. Statistik & filter (F2, F5)** — jumlah loker aktif, populer, premium, divisi; pencarian, tipe, radius, urutan, dan chip divisi. | [![Daftar loker terdekat](docs/screenshots/dashboard.png)](docs/screenshots/dashboard.png) **4. Daftar loker (F2, R1)** — kartu berurutan dari terdekat, memuat nama PT, alamat, divisi, dan jarak km. |
| [![Detail loker dan peta](docs/screenshots/detail-loker.png)](docs/screenshots/detail-loker.png) **5. Detail + peta (F3)** — ringkasan, deskripsi, syarat, peta lokasi PT, dan tombol simpan favorit. | [![Daftar favorit](docs/screenshots/favorit.png)](docs/screenshots/favorit.png) **6. Favorit (F6)** — loker tersimpan tetap ada setelah keluar dan masuk lagi, lengkap dengan jarak dan aksi batal. |
| [![Dasbor LokerDekat di HP](docs/screenshots/dashboard-mobile.png)](docs/screenshots/dashboard-mobile.png) **7. Tampilan HP** — kartu dan filter menyesuaikan layar sentuh; cocok dipakai dengan izin lokasi. | |

### Antarmuka pengelola

| | |
|---|---|
| [![Panel admin](docs/screenshots/admin-panel.png)](docs/screenshots/admin-panel.png) **1. Panel admin (F4)** — ringkasan loker tayang/nonaktif/premium/butuh banyak orang, filter, dan tabel kelola loker. | [![Form tambah loker](docs/screenshots/admin-form.png)](docs/screenshots/admin-form.png) **2. Tambah loker (F4)** — formulir dikelompokkan menjadi bagian bernomor dengan panel panduan. |
| [![Pemilih titik peta](docs/screenshots/admin-form-map.png)](docs/screenshots/admin-form-map.png) **3. Pemilih titik (F4, R2)** — titik lintang/bujur dipilih langsung dari peta; loker tanpa koordinat tidak tayang. | [![Laporan favorit admin](docs/screenshots/admin-favorit.png)](docs/screenshots/admin-favorit.png) **4. Laporan favorit (F4, F6)** — peringkat loker paling difavoritkan; tampilan publik dibatasi pada data agregat. |

---

## Cara penggunaan

1. Buka **[https://lokerdekat.rf.gd/loker/](https://lokerdekat.rf.gd/loker/)**, lalu klik **Daftar** atau **Masuk**.
2. Izinkan akses lokasi saat diminta — loker diurutkan dari yang terdekat. Jika ditolak, aplikasi memakai urutan default pusat Kota Probolinggo.
3. Saring dengan kata kunci, tipe, radius, urutan, dan chip divisi; buka kartu untuk melihat peta.
4. Tekan **Simpan favorit** lalu buka menu **Favorit** untuk melihatnya kembali.
5. Admin: masuk lalu buka **Panel Admin** untuk menambah/ubah/nonaktifkan loker dan melihat **Laporan Favorit**.

Akun demo **lokal** (hasil seeder): `pencari@lokerdekat.test` dan `admin@lokerdekat.test` dengan kata sandi `password`. Kata sandi akun demo di website publik sudah diganti pemilik proyek pada 2026-11-26. Langkah lengkap ada di [Panduan Penggunaan](docs/PANDUAN_PENGGUNAAN.md).

---

## Alur sistem

### Alur pencari kerja

```mermaid
flowchart LR
    A["Buka website"] --> B["Daftar / Masuk (F1)"]
    B --> C["Izinkan lokasi"]
    C --> D["Dasbor: loker terurut terdekat (F2)"]
    D --> E{"Cari / filter (F5)"}
    E -- "Ya" --> F["Hasil disaring, urutan jarak tetap"]
    E -- "Tidak" --> G["Semua loker aktif"]
    F --> H["Buka detail + peta (F3)"]
    G --> H
    H --> I["Simpan favorit (F6)"]
    I --> J["Lihat lagi di menu Favorit"]
```

### Alur pengelola

```mermaid
flowchart LR
    A["Masuk sebagai admin (F1)"] --> B["Panel Admin (F4)"]
    B --> C{"Aksi"}
    C -- "Tambah / ubah" --> D["Form loker: isi data + titik peta (R2)"]
    C -- "Nonaktifkan" --> E["Loker disembunyikan, data tetap ada"]
    C -- "Lihat laporan" --> F["Laporan favorit (F6)"]
    D --> G["Loker tampil di dasbor sesuai jarak"]
```

---

## Arsitektur sistem

```mermaid
flowchart TB
    subgraph Client["Perangkat pengguna"]
        CB["Browser pencari kerja<br/>desktop & HP"]
        AB["Browser admin"]
    end
    subgraph Server["Hosting"]
        WEB["Apache / XAMPP + index.php bridge"]
        LAR["Laravel 13: controller, service DistanceService, Blade"]
    end
    subgraph Data["Data & layanan eksternal"]
        DB[("MySQL / MariaDB<br/>users, jobs, favorites")]
        OSM["Leaflet 1.9.4 + OpenStreetMap"]
        CDN["Bootstrap 5 CDN"]
    end
    CB --> WEB --> LAR
    AB --> WEB --> LAR
    LAR --> DB
    LAR --> OSM
    LAR --> CDN
```

Penjelasan lengkap: [Arsitektur](docs/ARCHITECTURE.md).

---

## Fitur utama

| ID | Fitur | Status | Bukti tampilan |
|---|---|---|---|
| `F1` | Masuk dan daftar akun | Selesai | [Masuk](docs/screenshots/login.png) |
| `F2` | Dasbor loker terurut terdekat | Selesai | [Statistik](docs/screenshots/dashboard-statistik.png) · [Daftar](docs/screenshots/dashboard.png) |
| `F3` | Peta dan lokasi loker | Selesai | [Detail + peta](docs/screenshots/detail-loker.png) |
| `F4` | Kelola data loker (admin) | Selesai | [Panel](docs/screenshots/admin-panel.png) · [Form](docs/screenshots/admin-form.png) |
| `F5` | Pencarian dan filter loker | Selesai | [Filter](docs/screenshots/dashboard-statistik.png) |
| `F6` | Simpan loker favorit | Selesai | [Favorit](docs/screenshots/favorit.png) · [Laporan](docs/screenshots/admin-favorit.png) |

Rincian implementasi dan daftar penyempurnaan (profil, FAQ, loker serupa, loker populer, badge premium, paginasi) ada di [FEATURES.md](docs/FEATURES.md).

---

## Teknologi yang digunakan

| Kategori | Teknologi | Versi terverifikasi | Fungsi |
|---|---|---|---|
| Backend | Laravel | 13.38.0 (`composer.lock`) | Routing, Form Request, Blade, Eloquent, autentikasi sesi |
| Bahasa | PHP | 8.3.35 | Logika aplikasi dan perhitungan jarak Haversine |
| Database | MySQL / MariaDB | 10.1.32 lokal; 8.0/11.4 hosting | Tabel `users`, `jobs`, `favorites` |
| UI | Bootstrap (CDN) | 5.3.8 | Layout responsif dan komponen |
| Template | Blade | bawaan Laravel | Render halaman server-side |
| Peta | Leaflet + OpenStreetMap | 1.9.4 (aset self-host) | Marker lokasi loker dan peta detail |
| Testing | PHPUnit + Playwright | 12.5.40 / 1.64.1 | Tes unit, fitur, dan alur E2E |

> Aset Leaflet 1.9.4 self-host di `public/vendor/leaflet/` sudah masuk ke `main` lewat PR #24 dan dipasang ke hosting publik. Bootstrap tetap memakai CDN jsDelivr.

---

## Persyaratan sistem

| Komponen | Versi / ketentuan |
|---|---|
| PHP | 8.3 atau lebih baru (terverifikasi 8.3.35) |
| Composer | 2.x |
| XAMPP | Apache + MySQL/MariaDB aktif |
| Database | `db_loker_v2` dengan charset `utf8` |
| Node.js | 24.x + npm (hanya untuk tes E2E Playwright) |
| Browser | Chrome/Firefox/Edge terbaru; izin lokasi memerlukan `localhost` atau HTTPS |

---

## Instalasi

1. Pastikan PHP 8.3, Composer, dan XAMPP (Apache + MySQL) terpasang.
2. Clone repository ke folder web, misalnya `C:\xampp\htdocs\loker`.
3. Jalankan `composer install`.
4. Salin `.env.example` menjadi `.env`, lalu `php artisan key:generate`.
5. Nyalakan Apache + MySQL, buat database `db_loker_v2` dengan charset `utf8` (ADR-008), lalu isi `DB_*` di `.env`.
6. Jalankan `php artisan migrate --seed`.
7. Pastikan `storage/`, `bootstrap/cache/`, dan `public/uploads/` dapat ditulis.
8. Buka `http://localhost/loker/` lewat Apache, atau jalankan `php artisan serve` lalu buka `http://127.0.0.1:8000`.

Panduan lengkap ada di [INSTALLATION.md](docs/INSTALLATION.md); prosedur hosting publik ada di [DEPLOY.md](DEPLOY.md).

---

## Konfigurasi

Konfigurasi memakai berkas `.env` yang tidak di-commit. Dua templat resmi: `.env.example` (lokal) dan `.env.hosting.example` (produksi). Variabel penting: `APP_KEY`, `APP_URL`, `APP_DEBUG`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, dan `SESSION_SECURE_COOKIE`.

Titik cadangan lokasi pengguna disimpan di `config/loker.php` sebagai alun-alun Kota Probolinggo (lintang `-7.7145`, bujur `113.2146`) sesuai ADR-009. Pengujian memakai SQLite in-memory melalui `phpunit.xml`, sehingga tidak menyentuh database kerja.

Detail lengkap ada di [CONFIGURATION.md](docs/CONFIGURATION.md).

---

## Menjalankan aplikasi dan pengujian

```bash
# Pengembangan
php artisan serve                 # http://127.0.0.1:8000
# atau lewat Apache: http://localhost/loker/

# Gerbang kualitas
vendor/bin/pint --test
vendor/bin/phpunit
npx playwright test
composer install --no-dev --optimize-autoloader
```

> `php artisan test` **tidak tersedia** pada Laravel 13.38.0 yang terpasang; gunakan `vendor/bin/phpunit`.

| Tujuan | Perintah | Hasil terverifikasi |
|---|---|---|
| Gaya kode | `vendor/bin/pint --test` | Lulus (2026-11-29) |
| Tes unit & fitur | `vendor/bin/phpunit` | 135 tes / 483 asersi lulus (2026-11-29) |
| Alur E2E | `npx playwright test` | 4/4 lulus (2026-11-29, setelah layanan MySQL lokal dinyalakan) |
| Build produksi | `composer install --no-dev --optimize-autoloader` | Tercatat berhasil pada 2026-11-26 (`PROGRESS.md`) |

Rincian strategi dan checklist manual ada di [TESTING.md](docs/TESTING.md); kriteria lulus ada di [EVALS.md](docs/EVALS.md).

---

## Struktur direktori proyek

```text
loker/
├── AGENTS.md                 # pintu masuk dan batas kerja agen AI
├── SPEC.json                 # sumber kebenaran spesifikasi
├── README.md                 # dokumentasi utama repository
├── CONTRIBUTING.md           # panduan kontribusi
├── SECURITY.md               # ringkasan kebijakan keamanan
├── DEPLOY.md                 # panduan deploy ke InfinityFree
├── LICENSE                   # MIT License
├── composer.json / lock      # dependensi PHP beserta versi terkunci
├── package.json / lock       # tooling Vite dan Playwright
├── phpunit.xml               # konfigurasi tes (SQLite in-memory)
├── playwright.config.ts      # konfigurasi E2E
├── app/
│   ├── Http/Controllers/     # Auth, Dashboard, JobDetail, Favorite, Profile, Admin/*
│   ├── Http/Middleware/      # EnsureUserIsAdmin
│   ├── Http/Requests/        # validasi Form Request
│   ├── Models/               # User, Job, Favorite
│   ├── Providers/            # AppServiceProvider
│   └── Services/             # DistanceService (Haversine)
├── bootstrap/                # bootstrap aplikasi dan cache
├── config/                   # konfigurasi Laravel + loker.php
├── database/
│   ├── migrations/           # skema users, jobs, favorites + 4 migrasi lanjutan
│   ├── seeders/              # DatabaseSeeder, LokerSeeder
│   └── factories/            # UserFactory
├── docs/                     # dokumentasi lengkap (lihat docs/README.md)
│   └── screenshots/          # 11 screenshot showcase + hasil E2E (di-ignore)
├── kit/                      # pembangkit paket dokumen dari SPEC.json
├── public/                   # index.php, .htaccess, CSS, favicon, uploads
├── resources/views/          # template Blade (layout, auth, dashboard, admin, ...)
├── routes/web.php            # seluruh rute aplikasi
├── storage/                  # log, sesi, cache, dan berkas unggahan
├── tests/
│   ├── Unit/                 # DistanceServiceTest
│   ├── Feature/              # 19 tes HTTP/fitur
│   └── e2e/                  # 2 spesifikasi Playwright
└── .github/
    ├── workflows/ci.yml      # lint, phpunit, build
    ├── dependabot.yml        # pembaruan Composer & GitHub Actions
    ├── ISSUE_TEMPLATE/       # template bug dan usulan fitur
    └── pull_request_template.md
```

---

## Dokumentasi lengkap

Seluruh indeks ada di [docs/README.md](docs/README.md).

| Dokumen | Fungsi |
|---|---|
| [docs/INSTALLATION.md](docs/INSTALLATION.md) | Persyaratan dan langkah instalasi lokal serta hosting |
| [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | Variabel lingkungan, lokasi default, dan cache |
| [docs/SPECIFICATION.md](docs/SPECIFICATION.md) | Ringkasan spesifikasi teknis dari `SPEC.json` |
| [docs/PRD.md](docs/PRD.md) | Masalah, tujuan, dan acceptance criteria F1–F6 |
| [docs/FEATURES.md](docs/FEATURES.md) | Fitur aktual beserta implementasinya |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Susunan sistem, model data, dan alur data |
| [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md) | Warna, tipografi, komponen, dan aksesibilitas |
| [docs/CODE_STYLE.md](docs/CODE_STYLE.md) | Konvensi penamaan, commit, dan larangan kode |
| [docs/SECURITY.md](docs/SECURITY.md) | Ancaman, otorisasi peran, dan OWASP 2025 |
| [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) | Ritual harian dan gerbang pengembangan |
| [docs/TESTING.md](docs/TESTING.md) | Strategi tes, perintah, dan checklist manual |
| [docs/EVALS.md](docs/EVALS.md) | Gerbang kelayakan lulus |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Gejala, penyebab, dan perbaikan umum |
| [docs/GIT_WORKFLOW.md](docs/GIT_WORKFLOW.md) | Standar branch, commit, PR, dan rilis |
| [docs/WORKFLOW.md](docs/WORKFLOW.md) | Siklus kerja dan titik kontrol manusia |
| [docs/TASKS.md](docs/TASKS.md) | Daftar task T-001–T-057 |
| [docs/PROGRESS.md](docs/PROGRESS.md) | Keadaan terakhir proyek |
| [docs/DECISIONS.md](docs/DECISIONS.md) | ADR-001–ADR-015 beserta alasannya |
| [docs/LESSONS.md](docs/LESSONS.md) | Kesalahan berulang dan pelajaran |
| [docs/REVIEW.md](docs/REVIEW.md) | Pertanyaan pemahaman untuk manusia |
| [docs/GUARDRAILS.md](docs/GUARDRAILS.md) | Batas mutlak proyek |
| [docs/CHANGELOG.md](docs/CHANGELOG.md) | Riwayat perubahan per milestone |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Rencana pengembangan lanjutan |
| [docs/PANDUAN_PENGGUNAAN.md](docs/PANDUAN_PENGGUNAAN.md) | Panduan lengkap pencari kerja dan pengelola |
| [DEPLOY.md](DEPLOY.md) | Deploy ke hosting publik |

---

## Troubleshooting

| Gejala | Penyebab umum | Langkah awal |
|---|---|---|
| Halaman 500 / tidak bisa dibuka | Apache atau MySQL XAMPP mati | Aktifkan layanan, cek `storage/logs/laravel.log` |
| `Command "test" is not defined` | `php artisan test` tidak tersedia | Pakai `vendor/bin/phpunit` |
| `Unknown column 'is_premium'` | Migrasi T-024 masih pending | `php artisan migrate:status`, lalu `php artisan migrate` |
| Halaman putih / 404 di hosting | `APP_KEY` kosong atau `.htaccess` tidak ter-upload | Periksa `.env` dan struktur `public/` di hosting |
| Peta tidak tampil di HP | Aset Leaflet gagal dimuat | Aset self-host ada di `public/vendor/leaflet/`; alamat teks tetap tampil sebagai cadangan |

Daftar lengkap ada di [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

---

## Roadmap

- **Selesai:** F1–F6, seluruh gerbang kualitas, showcase GitHub, deploy lokal dan publik, peta seluler.
- **Sedang berjalan:** kerapian dokumentasi repositori dan penyelarasan perintah tes.
- **Berikutnya:** verifikasi berkala tautan live dan SSL, pengukuran rasio kontras warna, kemungkinan menambah E2E ke CI, dan penerbitan tag rilis setelah persetujuan pemilik.

Rencana lengkap dan kriteria selesai ada di [ROADMAP.md](docs/ROADMAP.md).

---

## Kontribusi

Ikuti [CONTRIBUTING.md](CONTRIBUTING.md) dan [docs/WORKFLOW.md](docs/WORKFLOW.md): satu task per cabang, PR kecil, CI hijau, dan review manusia sebelum merge. Pesan commit mengikuti Conventional Commits seperti tercantum di [docs/CODE_STYLE.md](docs/CODE_STYLE.md). Agen AI bekerja sesuai [AGENTS.md](AGENTS.md) dan [docs/GUARDRAILS.md](docs/GUARDRAILS.md).

## Lisensi

Proyek ini menggunakan lisensi [MIT License](LICENSE). Copyright © 2026 Muhammad Habibullah.

## Pengungkapan penggunaan AI

Proyek ini disusun dengan bantuan **GitHub Copilot**, termasuk pembuatan paket dokumen awal dari `SPEC.json`. Seluruh perubahan ditinjau dan dipahami penulis sebelum diterima.
