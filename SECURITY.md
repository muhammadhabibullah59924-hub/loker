# Kebijakan Keamanan LokerDekat

Ringkasan ini menunjuk ke dokumen keamanan lengkap di [docs/SECURITY.md](docs/SECURITY.md), yang memuat model ancaman, matriks otorisasi peran, pengelolaan rahasia, dan checklist OWASP Top 10:2025.

## Versi yang didukung

Keamanan dipelihara pada cabang `main` dan cabang task yang masih aktif. Perbaikan kerentanan masuk melalui PR dengan gerbang [docs/EVALS.md](docs/EVALS.md) tetap hijau.

## Melaporkan kerentanan

**Jangan membuka issue publik** untuk kerentanan atau untuk menempelkan rahasia. Hubungi pemilik repository melalui kanal pribadi di GitHub (profil akun), atau gunakan fitur pelaporan kerentanan pribadi bila tersedia pada repository. Sertakan:

1. Versi/commit yang terdampak.
2. Langkah untuk mereproduksi.
3. Dampak yang mungkin terjadi.
4. Saran perbaikan bila ada.

Laporan akan ditinjau sebelum detail dipublikasikan.

## Aturan yang berlaku di repository ini

- Kredensial (`APP_KEY`, `DB_PASSWORD`, token hosting, kata sandi akun) **hanya** berada di `.env` lokal atau pengelola rahasia hosting, dan tidak pernah di-commit. Templat aman tersedia di `.env.example` dan `.env.hosting.example`.
- Kata sandi pengguna disimpan sebagai hash bcrypt bawaan Laravel.
- Seluruh rute `/admin` dijaga middleware `['auth','admin']` di sisi server.
- Validasi input memakai Form Request; pesan galat tidak membocorkan detail internal.
- Koordinat lokasi pengguna tidak disimpan ke database.
- Akun demo hasil seeder memakai kata sandi yang diketahui umum pada lingkungan **lokal**. Kata sandi pada website publik sudah diganti pemilik proyek pada 2026-11-26; jangan menganggap kata sandi demo berlaku di produksi.

## Status pemeriksaan

Secret scanning dan push protection di GitHub dapat menolak commit yang memuat rahasia. Setiap PR wajib memuat pemeriksaan "tidak ada rahasia atau data pribadi nyata di diff" sesuai template `.github/pull_request_template.md`.

## Catatan

Dokumen ini tidak menjanjikan waktu respons tetap, layanan bug bounty, atau dukungan untuk versi lama di luar `main`.
