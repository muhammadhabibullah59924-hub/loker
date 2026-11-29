# Fitur LokerDekat

Dokumen ini menjelaskan fitur **yang benar-benar terimplementasi** di repository, dipetakan ke ID `F1`–`F6` di [PRD.md](PRD.md), kendali risiko `R1`–`R3`, dan task `T-nnn` di [TASKS.md](TASKS.md). Bukti tampilan ada di folder [`screenshots/`](screenshots/) dan di [README utama](../README.md).

## Fitur inti

| ID | Fitur | Perilaku aktual | Implementasi utama | Bukti |
|---|---|---|---|---|
| `F1` | Masuk dan daftar akun | Registrasi nama/email/password, login, logout, pembatasan 5 percobaan login per menit, pesan galat bahasa Indonesia | `AuthController`, `RegisterRequest`, `LoginRequest`, `routes/web.php`, `resources/views/auth/` | [login.png](screenshots/login.png) |
| `F2` | Dasbor loker terurut terdekat | Loker aktif, berkoordinat, belum kadaluarsa diurut menaik oleh `DistanceService`; nol izin lokasi jatuh ke pusat Probolinggo; 20 kartu per halaman | `DashboardController`, `DashboardRequest`, `DistanceService`, `config/loker.php`, `resources/views/dashboard.blade.php` | [dashboard.png](screenshots/dashboard.png) |
| `F3` | Peta dan lokasi loker | Halaman detail memuat Leaflet 1.9.4 self-host + ubin OpenStreetMap dengan marker koordinat loker; pesan galat, tautan OSM, dan alamat teks tersedia bila peta gagal | `JobDetailController`, `resources/views/lowongan.blade.php`, `public/vendor/leaflet/` | [detail-loker.png](screenshots/detail-loker.png) |
| `F4` | Kelola data loker (admin) | Tambah/ubah/nonaktifkan/hapus loker; pemilih titik lewat klik peta; filter panel; laporan favorit admin | `Admin\JobController`, `Admin\PanelController`, `Admin\FavoriteReportController`, `JobFormRequest`, `EnsureUserIsAdmin`, `resources/views/admin/` | [admin-panel.png](screenshots/admin-panel.png) |
| `F5` | Pencarian dan filter loker | Kata kunci PT/divisi, filter tipe, divisi (chip geser), radius, urutan (terdekat/terbaru/butuh terbanyak); filter otomatis 600 ms setelah mengetik | `DashboardController`, `DashboardRequest`, `resources/views/dashboard.blade.php` | [dashboard-statistik.png](screenshots/dashboard-statistik.png) |
| `F6` | Simpan loker favorit | Simpan/lepas favorit per akun; daftar bertahan setelah logout/login; laporan agregat untuk admin | `FavoriteController`, `Favorite`, `FavoriteTest`, `resources/views/favorit.blade.php` | [favorit.png](screenshots/favorit.png), [admin-favorit.png](screenshots/admin-favorit.png) |

## Kendali risiko

| Kendali | Penerapan di kode | Bukti |
|---|---|---|
| `R1` | Dasbor menampilkan minimal 3 loker terdekat lengkap dengan nama PT, alamat, divisi, dan jarak km tanpa filter | `DashboardNearestVisibleTest`, [dashboard.png](screenshots/dashboard.png) |
| `R2` | `JobFormRequest` menolak nama PT, alamat, divisi, atau koordinat kosong; query dasbor memfilter `is_active` dan koordinat bukan null | `JobRequiredFieldsTest`, [admin-form-map.png](screenshots/admin-form-map.png) |
| `R3` | Panduan tiga langkah (izinkan lokasi → lihat urut terdekat → buka detail dan peta) tampil di halaman depan | `resources/views/welcome.blade.php`, [landing.png](screenshots/landing.png) |

## Penyempurnaan yang dibangun di atas fitur inti

| Penyempurnaan | Task | Ringkasan |
|---|---|---|
| Loker kadaluarsa disembunyikan | T-015 | Loker dengan `deadline < today()` tidak tampil; loker tanpa batas waktu tetap tampil |
| Tanggal buka-tutup loker | T-018 | Kolom `opens_at` dan `closes_at` ditambahkan dan diisi lewat form admin |
| Loker populer | T-020, T-052, T-025 | Bagian "Loker Populer" mengurut loker dengan `positions_needed > 1`, mengikuti filter aktif, dan dihitung dalam statistik |
| Badge Premium Employer | T-024, T-046 | Kolom `is_premium`, tampilan badge, dan checkbox di form admin |
| Statistik dasbor | T-022, T-048 | Kartu jumlah loker aktif, populer, premium, dan divisi |
| Hero & desain kartu | T-026–T-029, T-034, T-038, T-040 | Hierarki visual dasbor, kartu, detail, dan halaman depan |
| Filter lanjutan | T-030–T-032, T-037, T-050 | Tipe, chip divisi geser, urutan, dan pengiriman filter otomatis |
| Halaman profil | T-043 | Ubah nama/email dan kata sandi dengan verifikasi kata sandi lama |
| Loker serupa | T-044 | Maksimal 3 loker aktif dengan divisi atau kota sama di halaman detail |
| FAQ statis | T-045 | Tiga pertanyaan umum di halaman depan, tanpa database tambahan |
| Paginasi | T-053 | Daftar dasbor dibagi 20 loker per halaman dengan filter terbawa |
| Laporan favorit admin | T-049 | Peringkat loker paling difavoritkan; rincian dibatasi pada data agregat di showcase publik |
| Akses HP & peta seluler | T-042, T-056 | Banner akses cepat dari HP; aset Leaflet self-host dan perbaikan peta seluler sudah masuk `main` lewat PR #24 dan dipasang ke hosting |
| Deploy lokal & publik | T-054, T-055 | Verifikasi XAMPP dan penyebaran ke InfinityFree pada `https://lokerdekat.rf.gd/loker/` |
| Showcase GitHub | T-057 | README bergaya portofolio dengan 11 screenshot, diagram Mermaid, dan panduan penggunaan |

## Yang bukan fitur proyek

Sesuai [PRD.md](PRD.md) dan `SPEC.json`, LokerDekat **tidak** menyediakan lamaran/unggah CV, pembayaran, notifikasi, chat, aplikasi mobile native, maupun model AI. Pengurutan jarak memakai aturan Haversine tetap, bukan pembelajaran mesin.
