# Panduan Pengembangan LokerDekat

Dokumen ini menjelaskan cara kerja harian pengembang/agen pada repository ini. Aturan yang bersifat mutlak ada di [GUARDRAILS.md](GUARDRAILS.md) dan [AGENTS.md](../AGENTS.md).

## Ritual satu task

1. Baca [PROGRESS.md](PROGRESS.md), [TASKS.md](TASKS.md), dan [GUARDRAILS.md](GUARDRAILS.md).
2. Pilih **tepat satu** task berstatus `todo` yang dependensinya sudah `done`, lalu ubah statusnya menjadi `doing`.
3. Buat cabang kerja dari `main` — lihat [GIT_WORKFLOW.md](GIT_WORKFLOW.md).
4. Implementasikan perubahan sekecil mungkin sesuai acceptance criteria di [PRD.md](PRD.md).
5. Jalankan gerbang di [EVALS.md](EVALS.md), lalu perbarui dokumentasi.
6. Commit kecil, buka PR memakai `.github/pull_request_template.md`, dan **berhenti untuk review manusia** sebelum merge.

## Gerbang kualitas

| Gerbang | Perintah | Catatan |
|---|---|---|
| Lint | `vendor/bin/pint --test` | Pint 1.32.1; tanpa galat |
| Tes | `vendor/bin/phpunit` | PHPUnit 12.5.40; memakai SQLite in-memory |
| E2E | `npx playwright test` | 4 spesifikasi; memerlukan MySQL lokal aktif |
| Build | `composer install --no-dev --optimize-autoloader` | Jalankan terakhir karena menghapus dependency dev |

> `php artisan test` tidak terdaftar pada Laravel 13.38.0. Semua dokumen dan CI memakai `vendor/bin/phpunit`. Bila `vendor/bin/phpunit` belum ada, jalankan `composer install` terlebih dahulu.

Bila cache produksi aktif, jalankan `php artisan optimize:clear` sebelum tes dan bangun ulang cache setelahnya.

## Tanggung jawab tiap lapisan

| Lapisan | Lokasi | Aturan |
|---|---|---|
| Route | `routes/web.php` | Rute admin selalu dalam grup `prefix('admin')` + middleware `['auth','admin']` |
| Controller | `app/Http/Controllers/` | Mengatur alur; fungsi ±30 baris maksimal |
| Form Request | `app/Http/Requests/` | Seluruh validasi dan pesan galat bahasa Indonesia |
| Model | `app/Models/` | Eloquent dan relasi; tidak mencampur format tampilan |
| Service | `app/Services/` | Logika bisnis; perhitungan jarak **hanya** di `DistanceService.php` |
| Middleware | `app/Http/Middleware/` | Otorisasi peran, bukan penyembunyian tombol di view |
| View | `resources/views/` | Blade hanya menampilkan data yang sudah disiapkan controller |
| CSS | `public/css/app.css`, `resources/css/` | Token mengikuti [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) |
| Tes | `tests/Unit/`, `tests/Feature/`, `tests/e2e/` | Setiap perbaikan bug mendapat tes baru |

## Konvensi kode

- PHP: `StudlyCaps` untuk kelas, `camelCase` untuk fungsi/variabel, `snake_case` untuk kolom database.
- Kartu loker selalu memuat **nama PT, alamat jalan, divisi, dan jarak km** dengan urutan tersebut.
- Pesan galat menyebut langkah berikutnya, bukan detail teknis.
- Komentar menjelaskan **mengapa**, bukan mengulang kode.
- Dilarang: query SQL hasil penyambungan string, logika jarak di view/controller, rahasia di kode, menonaktifkan tes/lint.

Rincian ada di [CODE_STYLE.md](CODE_STYLE.md).

## Menambah fitur baru

1. Pastikan ID fitur baru tidak bentrok dengan `F1`–`F6`; bila perlu, catat perluasan di [PRD.md](PRD.md) dan [DECISIONS.md](DECISIONS.md).
2. Tambah task baru di [TASKS.md](TASKS.md) dengan kriteria selesai yang dapat dicek mesin.
3. Tulis tes yang gagal lebih dulu, lalu implementasikan sampai lulus ([EVALS.md](EVALS.md) bagian Regression Policy).
4. Perbarui [FEATURES.md](FEATURES.md), [README utama](../README.md), dan [PROGRESS.md](PROGRESS.md).
5. Jika menambah kolom/migrasi atau dependensi, minta persetujuan manusia terlebih dahulu sesuai [GUARDRAILS.md](GUARDRAILS.md).

## Bekerja dengan agen AI

- Agen membaca `AGENTS.md` dan dokumen di [docs/README.md](README.md) sesuai kebutuhan.
- Agen tidak mengarang API, versi paket, hasil tes, atau statistik; semua diverifikasi dari kode, lockfile, atau perintah yang dijalankan.
- Agen tidak mengubah riwayat commit lama, melakukan force push, atau menghapus branch tanpa persetujuan.
- Setiap perubahan yang diterima harus bisa dijelaskan penulis; detail ada di [CODE_STYLE.md](CODE_STYLE.md) bagian AI-Generated Code Rules dan [REVIEW.md](REVIEW.md).

## Lingkungan pengembangan

- Apache dan MySQL XAMPP harus aktif untuk E2E dan smoke test.
- `php artisan serve` dipakai oleh Playwright pada `127.0.0.1:8000` (lihat `playwright.config.ts`).
- Izin lokasi hanya bekerja di `localhost` atau HTTPS; gunakan fallback pusat Probolinggo saat menguji penolakan izin.
- Deploy publik memakai InfinityFree; prosedurnya ada di [DEPLOY.md](../DEPLOY.md).

## Troubleshooting

Gejala umum dan perbaikannya ada di [TROUBLESHOOTING.md](TROUBLESHOOTING.md).
