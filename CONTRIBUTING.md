# Berkontribusi ke LokerDekat

Terima kasih telah meninjau dan ingin memperbaiki LokerDekat. Proyek ini dikembangkan dengan satu task per cabang dan satu review manusia sebelum merge, sehingga kontribusi yang kecil dan fokus paling mudah diterima.

## Sebelum mulai

1. Baca [README.md](README.md), [AGENTS.md](AGENTS.md), dan [docs/GUARDRAILS.md](docs/GUARDRAILS.md).
2. Lihat task yang tersedia di [docs/TASKS.md](docs/TASKS.md) dan keadaan terakhir di [docs/PROGRESS.md](docs/PROGRESS.md).
3. Siapkan lingkungan sesuai [docs/INSTALLATION.md](docs/INSTALLATION.md).

## Alur kerja

1. Pilih satu task `T-nnn` yang belum dikerjakan; ubah statusnya menjadi `doing`.
2. Buat cabang dari `main`: `feat/T-nnn-nama`, `fix/T-nnn-nama`, `docs/nama`, atau `test/T-nnn-nama`.
3. Tulis tes yang gagal lebih dulu untuk perbaikan bug, lalu implementasikan perbaikannya.
4. Jalankan gerbang kualitas:

   ```bash
   vendor/bin/pint --test
   vendor/bin/phpunit
   npx playwright test
   composer install --no-dev --optimize-autoloader
   ```

   Gunakan `vendor/bin/phpunit`; perintah `php artisan test` tidak tersedia pada Laravel 13.38.0 yang terpasang.

5. Perbarui [docs/PROGRESS.md](docs/PROGRESS.md), [docs/DECISIONS.md](docs/DECISIONS.md) bila ada keputusan baru, dan [docs/LESSONS.md](docs/LESSONS.md) bila ada pelajaran penting.
6. Commit dengan Conventional Commits dan rujukan task, lalu buka PR memakai `.github/pull_request_template.md`.

## Yang diperiksa peninjau

- Perubahan sesuai acceptance criteria di [docs/PRD.md](docs/PRD.md) dan tidak menyentuh non-tujuan (lamaran, pembayaran, chat, aplikasi native).
- Lint, tes, E2E, dan build lulus; tidak ada tes yang dinonaktifkan atau dilemahkan.
- Tidak ada rahasia (`APP_KEY`, `DB_PASSWORD`), `.env`, atau data pribadi nyata di diff.
- Dependensi baru diverifikasi nama, lisensi, dan keperluannya; skema data dan ADR hanya berubah dengan persetujuan.
- Dokumentasi mengikuti perubahan kode dan tautan di [docs/README.md](docs/README.md) tetap berfungsi.

## Masukan tanpa kode

Bila menemukan bug atau mengusulkan fitur, buka issue memakai template yang tersedia di `.github/ISSUE_TEMPLATE/`. Untuk kerentanan keamanan, ikuti petunjuk di [SECURITY.md](SECURITY.md) — jangan membuka issue publik.

## Konvensi penulisan

- Bahasa Indonesia untuk antarmuka, pesan galat, dan dokumentasi.
- `StudlyCaps` untuk kelas, `camelCase` untuk fungsi, `snake_case` untuk kolom database.
- ID fitur `F1`–`F6`, kendali `R1`–`R3`, dan ID task `T-nnn` ditulis persis seperti di dokumen resmi.
- Detail gaya kode ada di [docs/CODE_STYLE.md](docs/CODE_STYLE.md); tampilan mengikuti [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md).

Review manusia dilakukan sebelum merge. Agen AI diharapkan berhenti dan meminta persetujuan pada titik tersebut.
