---
name: Laporan bug
about: Laporkan perilaku aplikasi yang tidak sesuai dokumen
title: "[Bug] "
labels: bug
assignees: ''
---

## Ringkasan

<!-- Satu atau dua kalimat: apa yang salah. -->

## Langkah reproduksi

1. Buka halaman / jalankan perintah: ...
2. Lakukan: ...
3. Hasil yang muncul: ...

## Perilaku yang diharapkan

<!-- Rujuk acceptance criteria di docs/PRD.md atau docs/FEATURES.md bila relevan. -->

## Perilaku aktual

<!-- Sertakan pesan galat, kode status HTTP, atau cuplikan log. HAPUS rahasia/token/kata sandi sebelum menempel. -->

## Lingkungan

- Cabang / commit: <!-- mis. main @ 7543b56 -->
- Lokasi: <!-- lokal XAMPP / hosting publik -->
- PHP: <!-- mis. 8.3.35 -->
- Browser & ukuran layar: <!-- mis. Chrome 1xx, 360 px -->
- Kata sandi demo lokal dipakai: <!-- ya/tidak -->

## Gerbang yang sudah dijalankan

- [ ] `vendor/bin/pint --test`
- [ ] `vendor/bin/phpunit`
- [ ] `npx playwright test` (bila terkait tampilan/alur)
- [ ] `php artisan migrate:status` (bila terkait database)

## Fitur / task terkait

- ID fitur: <!-- F1–F6 atau R1–R3 -->
- ID task: <!-- T-nnn bila sudah ada -->

## Lampiran

<!-- Screenshot boleh ditempel bila tidak memuat data pribadi nyata. Untuk kerentanan keamanan, jangan pakai template ini — lihat SECURITY.md. -->
