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
| Tag rilis `v1.0.0`, `v1.1.0`, `v1.1.1` pada commit nyata | Disetujui pemilik 2026-11-29; di-push ke `origin`, [CHANGELOG.md](CHANGELOG.md) |
| Pembersihan branch task lama yang sudah ter-merge | 52 branch lokal dan 49 branch remote dihapus setelah izin pemilik; PR terbuka dan branch belum tergabung dipertahankan |
| Pengukuran rasio kontras token warna | 2026-11-29: dihitung dengan rumus WCAG 2.x, hasil dan dua temuan gagal ambang tercatat di [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) |

## Sedang berjalan

| Item | Keadaan |
|---|---|
| Kerapian dokumentasi dan indeks repo | PR #20 sudah di-merge ke `main` (`9638371`) setelah CI hijau; cabang kerja dihapus |
| Verifikasi gerbang setelah perubahan dokumentasi | `vendor/bin/pint --test` dan `vendor/bin/phpunit` sudah dijalankan ulang; hasil dicatat di [README utama](../README.md) |

## Usulan berikutnya

| Prioritas | Usulan | Alasan dari kondisi saat ini | Kriteria selesai yang diusulkan |
|---|---|---|---|
| Tinggi | Uji berkala tautan live `https://lokerdekat.rf.gd/loker/` dan sertifikat SSL dari HP serta jaringan berbeda | Pengecekan 2026-11-29 dari lingkungan pengembangan kembali gagal (HTTP 000, `schannel: server closed abruptly`) | Tautan mengembalikan HTTP 200 dari minimal dua jaringan; hasil dicatat di `PROGRESS.md` |
| Tinggi | Perbaiki token yang gagal ambang kontras setelah keputusan desain | Teks putih di atas primer `#0D9488` = 3,74:1 (butuh 4,5:1 untuk teks biasa); border `#CBD5E1` = 1,48:1 (butuh 3:1 untuk elemen UI) | Keputusan ADR baru bila warna primer diubah; verifikasi ulang rasio setelah perbaikan |
| Sedang | Tambahkan perintah E2E ke CI sebagai pekerjaan terpisah | [EVALS.md](EVALS.md) menjalankan Playwright hanya lokal; CI baru menjalankan lint, PHPUnit, dan build | Job CI E2E hijau dengan database uji yang tidak menyentuh data produksi |
| Sedang | Evaluasi skalabilitas penghitungan jarak di sisi PHP | `DashboardController` menghitung jarak dan memotong halaman di PHP karena urutan berbasis jarak (T-053); data seeder 260 loker | Benchmark dengan dataset lebih besar; keputusan dicatat sebagai ADR bila pendekatan diubah |
| Sedang | Lengkapi jawaban manusia di [REVIEW.md](REVIEW.md) | Dokumen berisi pertanyaan pemahaman yang memang ditujukan untuk manusia | Seluruh pertanyaan dijawab penulis; temuan ditindaklanjuti atau dicatat sebagai diterima |
| Rendah | Pemisahan peran pengelola menjadi level berbeda bila diperlukan | Saat ini hanya `user` dan `admin` (`SPEC.json`, ADR-011) | ADR baru bila peran ditambahkan; matriks di `SECURITY.md` diperbarui |

## Non-tujuan yang tetap berlaku

Sesuai `SPEC.json` dan [PRD.md](PRD.md), roadmap **tidak** merencanakan lamaran/unggah CV, pembayaran, notifikasi, chat, aplikasi native, atau fitur AI di dalam aplikasi. Perubahan pada non-tujuan memerlukan keputusan baru di [DECISIONS.md](DECISIONS.md).
