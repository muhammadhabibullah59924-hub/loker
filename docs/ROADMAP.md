# Roadmap LokerDekat

Rencana pengembangan lanjutan. Item di bawah dibedakan menjadi **selesai**, **sedang berjalan**, dan **usulan**. Usulan bukan komitmen jadwal dan belum menjadi task `T-nnn` sampai ditambahkan ke [TASKS.md](TASKS.md) dengan kriteria selesai yang dapat dicek.

## Selesai

| Item | Bukti |
|---|---|
| Fondasi Laravel, CI, database, dan landing page | T-001–T-003, [TASKS.md](TASKS.md) |
| Fitur inti F1–F6 beserta kendali `R1`–`R3` | T-004–T-011, [PRD.md](PRD.md), [FEATURES.md](FEATURES.md) |
| Pengujian unit, fitur, dan satu alur E2E | T-012, [TESTING.md](TESTING.md) |
| Penyempurnaan tampilan, profil, FAQ, loker serupa, dan filter lanjutan | T-013–T-048 |
| Laporan favorit admin, 260 loker, paginasi, dan perbaikan CI | T-049–T-053 |
| Deploy produksi-lokal XAMPP dan hosting publik InfinityFree | T-054–T-055, [DEPLOY.md](../DEPLOY.md) |
| Peta tampil dari HP dan showcase GitHub dengan 11 screenshot | T-056–T-057, `PROGRESS.md` |
| Kata sandi akun demo produksi diganti pemilik | `PROGRESS.md`, 2026-11-26 |

## Sedang berjalan

| Item | Keadaan |
|---|---|
| Kerapian dokumentasi dan indeks repo | Working tree 2026-11-29: dokumen baru di `docs/`, README diperbarui, perintah tes diselaraskan; menunggu ditinjau dan di-commit |
| Verifikasi gerbang setelah perubahan dokumentasi | `vendor/bin/pint --test` dan `vendor/bin/phpunit` sudah dijalankan ulang; hasil dicatat di [README utama](../README.md) |

## Usulan berikutnya

| Prioritas | Usulan | Alasan dari kondisi saat ini | Kriteria selesai yang diusulkan |
|---|---|---|---|
| Tinggi | Uji berkala tautan live `https://lokerdekat.rf.gd/loker/` dan sertifikat SSL dari HP serta jaringan berbeda | `PROGRESS.md` T-057 mencatat tautan tidak merespons dari lingkungan pengembangan meski dipasang sesuai keputusan pemilik | Tautan mengembalikan HTTP 200 dari minimal dua jaringan; hasil dicatat di `PROGRESS.md` |
| Tinggi | Hitung rasio kontras token warna dan perbaiki bila di bawah ambang | [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) menyatakan rasio persis "belum dihitung" | Laporan rasio kontras untuk pasangan teks/latar utama; penyesuaian token bila < 4,5:1 untuk teks |
| Sedang | Tambahkan perintah E2E ke CI sebagai pekerjaan terpisah | [EVALS.md](EVALS.md) menjalankan Playwright hanya lokal; CI baru menjalankan lint, PHPUnit, dan build | Job CI E2E hijau dengan database uji yang tidak menyentuh data produksi |
| Sedang | Terbitkan tag `v1.0.0`, `v1.1.0`, `v1.1.1` sesuai [CHANGELOG.md](CHANGELOG.md) setelah persetujuan pemilik | Repository belum memiliki tag sama sekali | Tag dibuat pada commit yang tercantum di CHANGELOG; tidak ada riwayat yang ditulis ulang |
| Sedang | Evaluasi skalabilitas penghitungan jarak di sisi PHP | `DashboardController` menghitung jarak dan memotong halaman di PHP karena urutan berbasis jarak (T-053); data seeder 260 loker | Benchmark dengan dataset lebih besar; keputusan dicatat sebagai ADR bila pendekatan diubah |
| Sedang | Lengkapi jawaban manusia di [REVIEW.md](REVIEW.md) | Dokumen berisi pertanyaan pemahaman yang memang ditujukan untuk manusia | Seluruh pertanyaan dijawab penulis; temuan ditindaklanjuti atau dicatat sebagai diterima |
| Rendah | Bersihkan branch task lama yang sudah di-merge setelah review | [WORKFLOW.md](WORKFLOW.md) menetapkan branch dihapus setelah merge; banyak branch `feat/*`, `fix/*`, `docs/*`, `test/*` masih tersisa | Daftar branch yang akan dihapus disetujui pemilik terlebih dahulu; tidak ada penghapusan tanpa izin |
| Rendah | Pemisahan peran pengelola menjadi level berbeda bila diperlukan | Saat ini hanya `user` dan `admin` (`SPEC.json`, ADR-011) | ADR baru bila peran ditambahkan; matriks di `SECURITY.md` diperbarui |

## Non-tujuan yang tetap berlaku

Sesuai `SPEC.json` dan [PRD.md](PRD.md), roadmap **tidak** merencanakan lamaran/unggah CV, pembayaran, notifikasi, chat, aplikasi native, atau fitur AI di dalam aplikasi. Perubahan pada non-tujuan memerlukan keputusan baru di [DECISIONS.md](DECISIONS.md).
