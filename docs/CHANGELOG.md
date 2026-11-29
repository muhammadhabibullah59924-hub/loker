# Changelog LokerDekat

Seluruh perubahan penting dicatat di sini dengan format **Added / Changed / Fixed / Removed / Security**.

## Tentang penomoran versi

Nomor versi di bawah dipetakan ke rentang commit dan task yang benar-benar ada di riwayat `main`. Setelah audit awal mencatat bahwa repository belum memiliki tag, pemilik proyek menyetujui pembuatan tag pada 2026-11-29. Tag beranotasi `v1.0.0`, `v1.1.0`, dan `v1.1.1` kini dibuat pada commit yang tercantum di tabel berikut dan sudah di-push ke `origin`, tanpa menulis ulang riwayat lama.

| Versi | Tanggal | Rentang commit | Milestone |
|---|---|---|---|
| Unreleased | 2026-11-29 | Working tree saat ini | Kerapian dokumentasi dan konsistensi gerbang tes |
| v1.1.1 | 2026-11-26 | `3ba026d` – `7543b56` | T-056, T-057 |
| v1.1.0 | 2026-11-22 – 2026-11-25 | `4123c81` – `ed57150` | T-049 – T-055 |
| v1.0.0 | 2026-10-25 – 2026-11-19 | `ed285af` – `0a3de96` | T-001 – T-048 |

---

## Unreleased (2026-11-29)

Perubahan di-commit di cabang `docs/repository-audit` (`a3992a3`, `b6a617d`, `956e9cc`), di-push ke `origin`, dan dibuka sebagai PR **#20**. Tag beranotasi untuk tiga versi di bawah juga sudah di-push. Setelah CI hijau dan persetujuan pemilik, PR #20 di-merge ke `main` sebagai merge commit `9638371`.

### Added

- `docs/README.md` sebagai indeks seluruh dokumentasi.
- `docs/INSTALLATION.md`, `docs/FEATURES.md`, `docs/CONFIGURATION.md`, `docs/DEVELOPMENT.md`, `docs/TROUBLESHOOTING.md`, `docs/SPECIFICATION.md`, `docs/GIT_WORKFLOW.md`, `docs/ROADMAP.md`, dan `docs/CHANGELOG.md`.
- `CONTRIBUTING.md`, `SECURITY.md` di root, serta template issue di `.github/ISSUE_TEMPLATE/`.
- Aset Leaflet 1.9.4 self-host di `public/vendor/leaflet/` dan perbaikan peta dari HP (T-056) masuk ke `main` lewat PR #24.

### Changed

- Perintah gerbang tes diselaraskan menjadi `vendor/bin/phpunit` di `.github/workflows/ci.yml`, `composer.json`, `SPEC.json`, `AGENTS.md`, `docs/EVALS.md`, `docs/TESTING.md`, `docs/WORKFLOW.md`, `docs/REVIEW.md`, `docs/TASKS.md`, dan `kit/schema/spec.schema.md`.
- `README.md` disusun ulang sebagai dokumentasi indeks dengan bagian persyaratan, konfigurasi, struktur direktori, troubleshooting, roadmap, kontribusi, dan lisensi.
- Badge jumlah tes statis dihapus; hasil pengujian dicantumkan sebagai tabel terverifikasi.

### Fixed

- Kontradiksi perintah tes antara README dan CI/AGENTS.md.
- Kontradiksi kata sandi demo: README dan panduan kini membedakan akun seeder lokal dengan kata sandi produksi yang sudah diganti.
- Klaim aset Leaflet lokal di README sempat dikoreksi menjadi CDN jsDelivr untuk `main`; setelah T-056 di-merge lewat PR #24, `main` kembali memakai aset self-host dan dokumentasi diselaraskan.

### Removed

- 52 branch lokal dan 49 branch remote yang sudah ter-merge ke `main` (dihapus setelah izin pemilik). Branch dengan PR terbuka dan branch yang belum ter-merge sengaja dipertahankan. Tidak ada berkas atau fitur aplikasi yang dihapus.

### Security

- Tidak ada perubahan mekanisme keamanan aplikasi; templat `.env` masih tidak memuat rahasia dan tidak ada kredensial yang ditambahkan ke repository.

---

## v1.1.1 (2026-11-26)

Commit penutup: `7543b56 docs(T-057): catat deploy dan password demo (#19)`.

### Added

- Showcase GitHub bergaya portofolio dengan 11 screenshot berlabel `F1`–`F6`, diagram alur dan arsitektur Mermaid, serta tabel fitur dan teknologi (`4a9b43e`, PR #17).
- `docs/PANDUAN_PENGGUNAAN.md` untuk pencari kerja dan pengelola.
- Enam screenshot baru: masuk, favorit, panel admin, form loker, pemilih titik, dan laporan favorit admin.
- Artefak deploy lanjutan T-056: aset Leaflet self-host dan perbaikan peta untuk HP, dipasang ke hosting publik (`3ba026d`).
- ADR-014 (showcase website di GitHub) dan ADR-015 (format showcase meniru repo sejawat).

### Changed

- `README.md`, `docs/PROGRESS.md`, `docs/DECISIONS.md`, dan About halaman GitHub diperbarui; *default branch* resmi ditetapkan ke `main`.
- Keluaran screenshot E2E dipindahkan ke `docs/screenshots/e2e/` dan di-ignore agar tidak menimpa gambar showcase.
- Laporan favorit admin pada showcase dibatasi pada data agregat agar email pengguna tidak tampil publik.

### Fixed

- Peta tidak tampil pada perangkat HP; perbaikan T-056 sudah dipasang ke hosting dan diverifikasi (`/vendor/leaflet/leaflet.js`, `/vendor/leaflet/leaflet.css`, `/css/app.css` mengembalikan HTTP 200).

### Removed

- Skrip sementara pengubah kata sandi di `public/` dan berkas kredensial sementara di `Temp/opencode` setelah deploy selesai.

### Security

- Kata sandi kedua akun demo di database produksi diganti pemilik proyek; kredensial tidak pernah ditampilkan atau disimpan di repository.
- Tautan website dan deskripsi About GitHub diisi melalui API dengan kredensial yang sudah tersimpan, tanpa menampilkan token.

---

## v1.1.0 (2026-11-22 – 2026-11-25)

Commit awal `4123c81` (T-049) sampai `ed57150` (T-055); PR #13–#16.

### Added

- Halaman `/admin/favorit` berisi peringkat loker paling difavoritkan dan rincian favorit per pengguna (T-049, ADR-011).
- Chip divisi dasbor berupa pita horizontal yang dapat digeser dengan petunjuk `aria-describedby` (T-050).
- Seeder 260 loker untuk 23 divisi dengan rentang 11–14 loker per divisi (T-052).
- Paginasi daftar loker 20 kartu per halaman dengan filter terbawa memakai `withQueryString()` (T-053).
- `DEPLOY.md` dan `.env.hosting.example` sebagai artefak deploy publik InfinityFree (T-055).

### Changed

- `DashboardController` memuat filter yang sama untuk bagian "Loker Populer" sehingga tidak menampilkan loker bertipe/divisi lain saat filter aktif (T-052).
- `actions/checkout` di CI di-pin ke SHA v7.0.1 (`3d3c42e5aac5ba805825da76410c181273ba90b1`) untuk runtime `node24` (T-051).
- `LokerSeeder` dibuat toleran terhadap database lokal yang belum memiliki kolom `is_premium` (T-052).

### Fixed

- Regresi filter yang tersamar saat data masih 30 loker: loker Part-Time tetap tampil saat filter Full-Time aktif.
- `Unknown column 'is_premium' in 'field list'` saat admin menyimpan/ubah loker — migrasi T-024 dijalankan dan jalur tulis diverifikasi (T-054).
- Peringatan depresi Node.js 20 pada GitHub Actions; CI `main` hijau tanpa anotasi (run `45002595874`).
- `ZipArchive::extractTo()` di hosting hanya membuat folder; ZIP dibangun ulang memakai separator `/` dan diekstrak per berkas (T-055).

### Removed

- Berkas sementara di server publik (`*.zip`, `*.sql`, skrip setup/diag/status) setelah deploy selesai.

### Security

- Laporan favorit admin dijaga `auth` + `admin` dan bersifat baca-saja; perluasan akses tercatat di `docs/SECURITY.md` dan ADR-011.
- `.env` produksi diisi nilai hosting, termasuk `APP_KEY`, `APP_URL` HTTPS, dan `SESSION_SECURE_COOKIE=true`; rahasia tidak masuk repository.
- Sesuai izin eksplisit pemilik, `APP_ENV=production` dan `APP_DEBUG=false` pada lingkungan produksi-lokal.

---

## v1.0.0 (2026-10-25 – 2026-11-19)

Commit awal `ed285af` (T-001) sampai `0a3de96` (T-048).

### Added

- Kerangka Laravel 13, paket dokumen dari `SPEC.json`, CI, `.gitignore`, dan dua tes awal (T-001).
- Tabel `users`, `jobs`, `favorites`, model Eloquent beserta relasi, dan seeder 24 loker Probolinggo (T-002).
- Halaman depan dengan panduan tiga langkah `R3` (T-003).
- Registrasi, masuk, keluar, middleware `admin`, `DistanceService` Haversine beserta tes unit (T-004–T-006).
- Dasbor terurut terdekat dengan fallback pusat Probolinggo, detail loker + peta Leaflet, CRUD admin, pencarian/radius, dan favorit (T-007–T-011).
- Alur E2E Playwright, penyesuaian desain/aksesibilitas, dan paket rilis README (T-012–T-014).
- Loker populer, tipe lowongan, statistik, badge Premium Employer, hero, redesign kartu/detail/landing, filter tipe/divisi/urutan, dan chip geser (T-020–T-035).
- Navbar profesional, filter otomatis, halaman profil, loker serupa, FAQ, isian tipe/form admin, dan halaman masuk/daftar dua kolom (T-036–T-048).
- Berkas `LICENSE` MIT dan badge CI/README (T-019, `5630a64`).

### Changed

- Redirect setelah masuk/daftar mengarah ke `/dasbor`; peta memakai Leaflet 1.9.4 dari jsDelivr (T-007, T-008).
- Seeder ditambah loker baru dengan deadline masa depan; batas eksekusi PHP dinaikkan 30 → 60 detik lewat `.htaccess` (T-017, T-021).
- Kolom `opens_at`/`closes_at`, `job_type`, `positions_needed`, dan `is_premium` ditambahkan lewat migrasi bertahap.
- CSS diberi versi `filemtime` agar perubahan tidak tertahan cache browser (T-034).

### Fixed

- Website lokal tidak bisa dibuka karena layanan Apache/MySQL mati (T-016).
- Error fatal `Maximum execution time of 30 seconds exceeded` saat login setelah idle (T-021).
- Variabel `$jumlahLokerAktif` tidak terdefinisi karena key view memakai `snake_case` (T-022).
- Loker kadaluarsa masih tampil di dasbor (T-015).
- E2E flaky akibat redirect geolokasi; distabilisasi memakai koordinat eksplisit dan penanda `data-filter-siap` (T-043–T-045).

### Removed

- Migrasi antrean bawaan dan `QUEUE_CONNECTION` diubah ke `sync` (ADR-007, T-002).
- Bagian CTA ganda di bawah panduan halaman depan beserta CSS `.cta-daftar`, karena tombol Daftar/Masuk sudah ada di hero (T-039).

### Security

- Middleware `admin` menjaga seluruh rute `/admin` di server, bukan hanya menyembunyikan tombol.
- Form Request memvalidasi semua input; pesan galat berbahasa Indonesia tanpa membocorkan detail internal.
- Limiter 5 percobaan login per menit (`throttle:login`) mengatasi OWASP A07 (T-004).
- Kata sandi disimpan sebagai hash bcrypt bawaan Laravel; koordinat lokasi pengguna tidak disimpan ke database.
- `docs/SECURITY.md` memetakan ancaman dan checklist OWASP Top 10:2025.
