# Dokumentasi LokerDekat

Indeks seluruh dokumentasi proyek. Setiap dokumen merujuk pada kode dan konfigurasi yang benar-benar ada di repository ini. Untuk gambaran umum, mulai dari [README utama](../README.md).

## Mulai dari sini

| Dokumen | Isi |
|---|---|
| [README utama](../README.md) | Ringkasan, tampilan, alur sistem, cara penggunaan, dan tautan cepat |
| [INSTALLATION.md](INSTALLATION.md) | Persyaratan dan langkah instalasi lokal serta hosting |
| [CONFIGURATION.md](CONFIGURATION.md) | Variabel lingkungan, konfigurasi lokasi default, dan cache |
| [PANDUAN_PENGGUNAAN.md](PANDUAN_PENGGUNAAN.md) | Panduan pencari kerja dan pengelola langkah demi langkah |

## Produk dan fitur

| Dokumen | Isi |
|---|---|
| [PRD.md](PRD.md) | Masalah, tujuan, non-tujuan, pengguna, dan acceptance criteria F1–F6 |
| [FEATURES.md](FEATURES.md) | Fitur yang benar-benar terimplementasi beserta berkas kode terkait |
| [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) | Token warna, tipografi, komponen, dan aksesibilitas |
| [SPECIFICATION.md](SPECIFICATION.md) | Spesifikasi teknis ringkas hasil ekstraksi `SPEC.json` |

## Arsitektur dan kode

| Dokumen | Isi |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Diagram sistem, model data, alur data, dan batasan desain |
| [CODE_STYLE.md](CODE_STYLE.md) | Konvensi penamaan, pola kode, dan larangan |
| [SECURITY.md](SECURITY.md) | Model ancaman, otorisasi peran, rahasia, dan OWASP 2025 |
| [DEVELOPMENT.md](DEVELOPMENT.md) | Ritual harian pengembangan dan gerbang kualitas |

## Operasional

| Dokumen | Isi |
|---|---|
| [TESTING.md](TESTING.md) | Strategi pengujian, daftar perintah, dan checklist manual |
| [EVALS.md](EVALS.md) | Gerbang lulus yang dapat dicek mesin sebelum merge |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Gejala, penyebab, dan perbaikan masalah umum |
| [DEPLOY.md](../DEPLOY.md) | Deploy ke hosting publik InfinityFree |

## Pengelolaan proyek

| Dokumen | Isi |
|---|---|
| [TASKS.md](TASKS.md) | Daftar task T-001–T-057 beserta statusnya |
| [PROGRESS.md](PROGRESS.md) | Catatan hidup keadaan terakhir proyek |
| [WORKFLOW.md](WORKFLOW.md) | Siklus kerja dan titik kontrol manusia |
| [GIT_WORKFLOW.md](GIT_WORKFLOW.md) | Standar branch, commit, PR, dan penandaan rilis |
| [DECISIONS.md](DECISIONS.md) | ADR-001–ADR-015 beserta alasannya |
| [LESSONS.md](LESSONS.md) | Kesalahan berulang dan pelajaran yang dijadikan aturan |
| [REVIEW.md](REVIEW.md) | Pertanyaan pemahaman yang dijawab manusia |
| [GUARDRAILS.md](GUARDRAILS.md) | Batas mutlak yang tidak boleh dilanggar |
| [CHANGELOG.md](CHANGELOG.md) | Riwayat perubahan berbasis milestone Git nyata |
| [ROADMAP.md](ROADMAP.md) | Rencana dan usulan pengembangan lanjutan |

## Konvensi dokumentasi

- Bahasa utama dokumentasi adalah **Bahasa Indonesia**; beberapa dokumen generasi awal memakai judul berbahasa Inggris dan tetap dipertahankan agar tautan lama tidak rusak.
- ID fitur (`F1`–`F6`), kendali risiko (`R1`–`R3`), dan ID task (`T-nnn`) ditulis persis seperti di [PRD.md](PRD.md) dan [TASKS.md](TASKS.md).
- Perintah gerbang kualitas mengikuti `SPEC.json` → `stack.commands`: `vendor/bin/phpunit`, bukan `php artisan test` (perintah tersebut tidak tersedia pada Laravel 13.38.0 yang terpasang).
- Perubahan kode wajib diiringi pembaruan [PROGRESS.md](PROGRESS.md); keputusan arsitektur dicatat di [DECISIONS.md](DECISIONS.md).
- Agen AI bekerja menurut [AGENTS.md](../AGENTS.md) dan [GUARDRAILS.md](GUARDRAILS.md).
