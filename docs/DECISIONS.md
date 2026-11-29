# Decisions: LokerDekat

Catatan keputusan arsitektur (Architecture Decision Records). Keputusan **tidak dibatalkan diam-diam**: untuk mengubahnya, tambahkan ADR baru yang berstatus `Supersedes ADR-nnn` dan jelaskan alasannya.

## How to Use

- Buat ADR baru saat memilih teknologi, mengubah skema, berkompromi pada keamanan, atau menambah dependensi besar.
- Setiap ADR memakai format: Status, Tanggal, Konteks, Keputusan, Konsekuensi, Alternatif yang dipertimbangkan.
- Agen wajib membaca ADR di bawah sebelum mengusulkan perubahan arsitektur.

## Decision Records

Semua ADR di bawah memakai tanggal 2026-10-25 kecuali dibuat kemudian.

### ADR-001: Platform web

- **Status:** Accepted
- **Tanggal:** 2026-10-25
- **Konteks:** Mahasiswa memilih platform web (C-02) agar LokerDekat dibuka lewat browser tanpa instalasi, dengan fitur utama menampilkan loker terurut berdasarkan lokasi pengguna.
- **Keputusan:** Membangun aplikasi web dengan rendering di sisi server, memakai Geolocation API browser untuk lokasi dan tidak memakai platform pendukung lain (`meta.secondary_platforms` kosong).
- **Konsekuensi:** Fitur lokasi hanya bekerja pada origin aman (localhost/HTTPS); admin berada di aplikasi yang sama sehingga tidak perlu proyek terpisah.
- **Alternatif yang dipertimbangkan:** Mobile (butuh build dan distribusi APK), Desktop (terlalu berat untuk berbagi lowongan), IoT (tidak relevan dengan kebutuhan).

### ADR-002: Frontend dan UI

- **Status:** Accepted
- **Tanggal:** 2026-10-25
- **Konteks:** Stack dipilih mahasiswa, dengan alasan yang dikutip persis: **"Sudah dipelajari di kelas."** Frontend ditetapkan sebagai Blade + Bootstrap 5 via CDN tanpa langkah build aset.
- **Keputusan:** Memakai template Laravel Blade yang dirapikan Bootstrap 5 dari CDN, warna primer `#0D9488`, tanpa mode gelap, tanpa bundler.
- **Konsekuensi:** Tidak ada `npm install`/`npm run build` sehingga deployment sederhana; penyesuaian dilakukan lewat kelas CSS tambahan; risiko yang disampaikan saat wawancara: kebutuhan bergantung pada ketersediaan CDN — disiapkan cadangan berkas lokal di `public/`.
- **Alternatif yang dipertimbangkan:** Rekomendasi kit untuk frontend web adalah Next.js dengan Tailwind CSS + shadcn/ui; dipakai sebagai pembanding saja, tanpa usulan perpindahan karena pilihan mahasiswa menang.

### ADR-003: Backend dan data

- **Status:** Accepted
- **Tanggal:** 2026-10-25
- **Konteks:** Mahasiswa memilih Laravel dan MySQL/MariaDB bawaan XAMPP; alasan stack: "Sudah dipelajari di kelas." Model data pokok: `users`, `jobs`, dan `favorites`.
- **Keputusan:** Laravel menangani routing, validasi (Form Request), autentikasi, dan logika pengurutan jarak melalui `DistanceService`; MySQL menyimpan tiga tabel dengan `jobs.latitude`/`jobs.longitude` sebagai kunci fitur urutan terdekat.
- **Konsekuensi:** Pengurutan jarak dihitung di server sehingga konsisten; seluruh loker aktif dibaca tiap permintaan, masih wajar untuk ukuran data tugas; kompatibilitas MariaDB 10.1 XAMPP sudah diverifikasi saat `T-002` dan membutuhkan charset `utf8` (lihat ADR-008).
- **Alternatif yang dipertimbangkan:** PostgreSQL (rekomendasi kit, tidak dipakai), SQLite (terlalu terbatas untuk banyak penulis), API terpisah (menambah kompleksitas tanpa kebutuhan).

### ADR-004: Autentikasi dan keamanan

- **Status:** Accepted
- **Tanggal:** 2026-10-25
- **Konteks:** Mahasiswa memilih login email + password tanpa verifikasi email (W-04) untuk dua peran: `user` dan `admin`.
- **Keputusan:** Memakai autentikasi bawaan Laravel dengan hash bcrypt, sesi cookie bertanda tangan, CSRF token pada semua form, middleware peran untuk seluruh rute `/admin`, dan larangan menyimpan koordinat lokasi pengguna ke basis data.
- **Konsekuensi:** Registrasi langsung aktif sehingga email bisa dipakai orang lain — risiko disadari dan dicatat; otorisasi diperiksa di server, bukan lewat penyembunyian tombol.
- **Alternatif yang dipertimbangkan:** Verifikasi email (butuh layanan email transaksional), login sosial Google (butuh kredensial OAuth), tanpa login (tidak memungkinkan favorit dan panel admin).

### ADR-005: Hosting dan deployment

- **Status:** Accepted
- **Tanggal:** 2026-10-25
- **Konteks:** Mahasiswa memilih localhost XAMPP (W-06) untuk keperluan tugas; tidak ada kebutuhan akses publik.
- **Keputusan:** Aplikasi berjalan di Apache + MySQL XAMPP pada komputer pengembang, dibuka lewat `http://localhost/loker`; karena document root XAMPP menunjuk ke folder proyek sementara titik masuk Laravel berada di `public/`, dibuat `index.php` di root beserta `.htaccess` yang meneruskan permintaan ke `public/` (jembatan subfolder) sehingga alamat `/loker` berfungsi tanpa menyentuh `httpd-vhosts.conf`; CI GitHub Actions tetap disiapkan agar setiap PR teruji.
- **Konsekuensi:** Tidak ada domain, TLS, atau cadangan otomatis; deployment produksi ditunda dan bila ada nanti perlu HTTPS karena Geolocation API menuntut origin aman; `.htaccess` memuat nama folder proyek sehingga harus disesuaikan bila folder dipindah.
- **Alternatif yang dipertimbangkan:** Vercel/Cloudflare (cocok untuk framework JavaScript), Render/Railway, VPS + Docker (butuh pemeliharaan), hosting kampus.

### ADR-006: Strategi pengujian dan level proses

- **Status:** Accepted
- **Tanggal:** 2026-10-25
- **Konteks:** Mahasiswa memilih level **dasar** (C-10), ukuran tim 1 orang (C-13a), dan waktu 1 minggu (C-13b); pengujian memakai PHPUnit untuk unit dan Playwright untuk satu alur E2E (W-09).
- **Keputusan:** Piramida condong ke unit test untuk logika jarak, validasi, dan otorisasi; satu alur E2E untuk jalur utama; gerbang dijalankan lokal sebelum PR lalu diulang CI; level dasar menetapkan pemeriksaan manusia setiap task.
- **Konsekuensi:** Cakupan UI tidak dipaksa 100 persen; cek manual lewat checklist di `docs/TESTING.md`; jumlah task dibatasi 14 sesuai panduan 1 minggu.
- **Alternatif yang dipertimbangkan:** Level menengah (CI wajib dan review rutin, cocok bila durasi 3–6 minggu), level loop (menambah `docs/LOOP.md`, di luar kebutuhan saat ini).

### ADR-007: Tabel `jobs` khusus data loker, antrean dimatikan

- **Status:** Accepted
- **Tanggal:** 2026-10-25
- **Konteks:** `SPEC.json` menetapkan tabel `jobs` untuk 24 loker, sedangkan kerangka Laravel 13 juga membawa migrasi bawaan bernama `jobs` untuk antrean (queue) — keduanya bertabrakan pada nama tabel yang sama. Aplikasi ini tidak memakai pekerjaan latar apa pun.
- **Keputusan:** Menghapus migrasi antrean bawaan (`0001_01_01_000002_create_jobs_table.php`) dan menyetel `QUEUE_CONNECTION=sync` di `.env` serta `.env.example`, sehingga tabel `jobs` seluruhnya dipakai untuk data loker sesuai SPEC.
- **Konsekuensi:** Bila kelak butuh pekerjaan latar, tabel antrean harus dibuat ulang dengan nama berbeda dan `QUEUE_CONNECTION` diubah dari `sync`; tabel `failed_jobs` dan `job_batches` tidak ada.
- **Alternatif yang dipertimbangkan:** Mengganti nama tabel loker menjadi `loker`/`job_listings` (melanggar `SPEC.json` yang sudah dikonfirmasi), memindahkan antrean ke `queue_jobs` (menyimpang dari berkas bawaan tanpa kebutuhan nyata).

### ADR-008: Charset `utf8` untuk MariaDB 10.1 XAMPP

- **Status:** Accepted
- **Tanggal:** 2026-10-25
- **Konteks:** Migrasi pertama gagal dengan galat `1071 Specified key was too long; max key length is 767 bytes`. MariaDB 10.1.32 XAMPP membatasi indeks 767 byte, sedangkan `varchar(255)` utf8mb4 membutuhkan 1020 byte untuk kolom unik `users.email`. Hasil migrasi yang gagal menyisakan tabel `users` setengah jadi tanpa data di basis data `db_loker`.
- **Keputusan:** Membuat basis data baru `db_loker_v2` dengan `CHARACTER SET utf8 COLLATE utf8_general_ci` dan menyetel `DB_CHARSET=utf8` serta `DB_COLLATION=utf8_general_ci` di `.env`/`.env.example`; seluruh kolom berindeks kini memakai 3 byte per karakter sehingga batas 767 byte terpenuhi.
- **Konsekuensi:** Teks dibatasi 3 byte per karakter sehingga emoji dan aksara di luar BMP tidak tersimpan — teks Indonesia pada aplikasi ini aman; nama basis data di seluruh dokumen memakai `db_loker_v2`; basis data lama `db_loker` ditinggalkan apa adanya dan tidak dipakai.
- **Alternatif yang dipertimbangkan:** Membatasi kolom berindeks ke 191 karakter (tetap utf8mb4), mengaktifkan `innodb_large_prefix`/`file_format=Barracuda` di `my.ini` XAMPP (mengubah konfigurasi global dan perlu restart MySQL), memakai nama kolom indeks yang lebih pendek.

### ADR-009: Koordinat pusat Probolinggo disimpan sebagai konfigurasi

- **Status:** Accepted
- **Tanggal:** 2026-10-26
- **Konteks:** PRD meminta urutan cadangan berupa pusat Probolinggo ketika pengguna menolak izin lokasi, dan daftar pertanyaan terbuka di dokumen ini menugaskan pemilihan antara konfigurasi tetap atau data seeder sebelum `T-007` dikerjakan. Dasbor membutuhkan titik pusat ini pada setiap permintaan tanpa izin lokasi.
- **Keputusan:** Menaruh koordinat pusat Kota Probolinggo (lintang -7.7145, bujur 113.2146, alun-alun) di `config/loker.php` pada kunci `lokasi_default`, dibaca lewat `config('loker.lokasi_default.*')` oleh `DashboardController`.
- **Konsekuensi:** Tidak ada query tambahan dan tidak ada tabel baru; mengubah pusat kota cukup mengedit satu berkas konfigurasi lalu `php artisan config:clear`; nilai default ini tidak bisa diubah lewat panel admin.
- **Alternatif yang dipertimbangkan:** Menyimpan di tabel seeder/basis data (butuh skema baru dan query tiap permintaan, berguna hanya bila pusat kota sering berubah), menaruhnya langsung di dalam kode controller (menyulitkan perubahan dan pengujian).

### ADR-010: Jenis dan jumlah lowongan pada tabel `jobs`

- **Status:** Accepted
- **Tanggal:** 2026-11-10
- **Konteks:** Fitur loker populer dan info lengongan lengkap (selaras dengan arsitektur yang dipelajari dari kebiasaan Glints) membutuhkan dua data baru pada tabel `jobs`: jenis pekerjaan (`Full-Time`, `Part-Time`) dan jumlah lowongan yang dibutuhkan.
- **Keputusan:** Menambah kolom `job_type` (string, nullable) dan `positions_needed` (integer, not null, default 1) pada tabel `jobs`.
- **Konsekuensi:** Migrasi baru harus dijalankan lewat `php artisan migrate`; nilai default menjamin loker lama tetap tampil dengan butuh satu orang.
- **Alternatif yang dipertimbangkan:** Memakai teks bebas pada field `requirements` atau `description` untuk menyimpan jenis dan jumlah lowongan, atau membuat tabel terpisah untuk entri lowongan — keduanya kurang sesuai untuk ukuran tugas dan kebutuhan daftar populer yang sederhana.

### ADR-011: Laporan favorit untuk pengelola

- **Status:** Accepted
- **Tanggal:** 2026-11-22
- **Konteks:** F6 semula hanya melayani pencari kerja: favorit dibaca dari id pengguna sesi, sehingga admin tidak punya cara melihat data favorit. Pemilik proyek meminta dua sudut pandang untuk pengelola — loker paling difavoritkan dan rincian favorit per pengguna — tanpa mengubah cara kerja F6 bagi pengguna biasa.
- **Keputusan:** Menambahkan halaman `/admin/favorit` (T-049) yang dibuka hanya oleh peran admin lewat middleware `auth` + `admin`. Halaman ini membaca tabel `favorites` yang sudah ada: peringkat loker dikelompokkan per `job_id` dan diurut dari jumlah favorit terbanyak, sedangkan rincian dikelompokkan per `user_id` dan menampilkan nama, email, serta loker yang disimpan. Laporan bersifat **read-only**: admin tidak bisa menambah, memindah, atau menghapus favorit akun lain, dan tidak ada skema atau kolom baru.
- **Konsekuensi:** Admin menjadi dapat melihat nama dan email pengguna yang menyimpan favorit; hal ini dicatat sebagai perluasan akses di `docs/SECURITY.md` dan sudah disetujui pemilik proyek. Tidak ada data pribadi baru yang dikumpulkan, tidak ada koordinat pengguna yang disimpan, dan daftar favorit pengguna tetap privat terhadap pengguna lain.
- **Alternatif yang dipertimbangkan:** (1) Hanya menampilkan peringkat agregat — ditolak karena pemilik proyek meminta rincian per pengguna juga; (2) menyimpan kolom `favorite_count` pada tabel `jobs` — ditolak karena denormalisasi dan migrasi baru tidak diperlukan untuk pembacaan sesederhana ini; (3) menaruh laporan pada halaman Favorit pengguna — ditolak karena membuka data orang lain di luar prefix `/admin` dan melemahkan pemisahan peran.

### ADR-012: Hosting publik untuk akses lintas perangkat

- **Status:** Accepted
- **Tanggal:** 2026-11-22
- **Konteks:** Hingga T-054 aplikasi hanya berjalan di XAMPP lokal `http://localhost/loker/`, sehingga tidak bisa dibuka dari laptop lain atau HP. Pemilik proyek meminta website bisa diakses publik, dengan anggaran gratis, ringan di laptop, dan tidak mau membagikan kredensial hosting kepada agen.
- **Keputusan:** Memakai **InfinityFree** (gratis selamanya, tanpa kartu kredit, PHP 8.4, MySQL 8.0/MariaDB 11.4, SSL gratis — diverifikasi dari https://infinityfree.net/). Alamat yang direncanakan `https://lokerdekat.rf.gd/loker/`. Struktur jembatan `index.php` + `.htaccess` root dipertahankan dengan syarat folder di `htdocs` diberi nama persis `loker`. Karena hosting gratis tidak menyediakan SSH, deploy dilakukan lewat File Manager (upload zip) dan phpMyAdmin (import SQL); `.env` produksi disiapkan dengan `APP_KEY` yang sudah terisi dan nilai `DB_*` diisi pemilik proyek di panel. SSL wajib aktif agar Geolocation API diterima browser di HP.
- **Konsekuensi:** Aplikasi bergantung pada ketersediaan layanan gratis dan tidak punya jaminan SLA; pembaruan kode berikutnya harus meng-upload ulang file secara manual. Rahasia (`APP_KEY`, `DB_PASSWORD`) tidak pernah masuk repo. Password akun demo harus diganti pemilik segera setelah login pertama lewat halaman `/profil`. Saat deploy, `ZipArchive::extractTo()` di hosting hanya membuat folder tanpa menulis file, jadi ekstraksi dilakukan dengan skrip `file_put_contents()`; ZIP juga harus dibuat dengan separator `/` (bukan `\` dari Windows) agar struktur folder benar di Linux.
- **Alternatif yang dipertimbangkan:** (1) Byet.host — gratis, PHP 8.3, MySQL 8, layak sebagai cadangan; (2) Hostinger — mudah dan ada SSH, tapi berbayar sehingga ditolak karena anggaran gratis; (3) VPS — kontrol penuh tetapi terlalu berat untuk kebutuhan dan keahlian saat ini; (4) mengakses XAMPP lewat IP LAN — gratis, tetapi tidak publik dan Geolocation tetap bermasalah tanpa HTTPS.

### ADR-013: Aset peta Leaflet disimpan lokal

- **Status:** Accepted
- **Tanggal:** 2026-11-26
- **Konteks:** Setelah deploy publik (T-055), pemilik proyek melaporkan peta pada halaman detail tidak tampil dari HP: kotak abu-abu kosong, ubin tanpa gambar, dan peta terpotong. Penyebabnya bukan data loker (memang dummy sesuai aturan proyek), melainkan ketergantungan pada CDN jsDelivr dan ubin OpenStreetMap yang bisa gagal di jaringan seluler, ditambah kode lama yang mengembalikan tanpa pesan saat pustaka tidak termuat.
- **Keputusan:** Menyalin aset Leaflet **1.9.4** (versi yang sudah ter-pin) dari jsDelivr ke `public/vendor/leaflet/` dan memuatnya lewat `asset()` di halaman detail maupun form admin. Halaman detail juga menampilkan pesan galat berbahasa Indonesia, tautan lompat ke peta, tautan permanen ke OpenStreetMap memakai `mlat`/`mlng`, penanganan `tileerror`, serta `invalidateSize()` saat ukuran layar berubah. Aturan `.gitignore` diubah dari `vendor/` menjadi `/vendor/` agar hanya vendor Composer akar yang diabaikan.
- **Konsekuensi:** Peta tidak lagi bergantung pada ketersediaan jsDelivr, sehingga lebih tahan dibuka dari HP; ubin tetap memakai OpenStreetMap tanpa API key atau biaya. Biayanya adalah ~163 KB aset statis di repo dan keharusan meng-upload ulang berkas saat pembaruan berikutnya. Tidak ada dependensi Composer atau paket CDN baru, tidak ada skema data yang berubah, dan koordinat pengguna tetap tidak disimpan.
- **Alternatif yang dipertimbangkan:** (1) Tetap memakai CDN — ditolak karena persis yang gagal di HP; (2) mengganti penyedia ubin berbayar — ditolak karena proyek gratis dan butuh API key; (3) gambar peta statis — ditolak karena menghilangkan interaksi dan tetap membutuhkan sumber gambar eksternal.
- **Tindak lanjut:** ADR ini akhirnya di-merge ke `main` lewat PR #24 pada 2026-11-29, sehingga klaim "CDN di `main`" pada dokumen lain perlu dibaca sebagai kondisi sebelum merge ini.

### ADR-014: Showcase website di halaman GitHub

- **Status:** Accepted
- **Tanggal:** 2026-11-26
- **Konteks:** Dosen pembimbing meminta bagian About repo GitHub memuat tautan website, menampilkan website sebaik-baiknya, dan memberikan cara penggunaannya. Halaman repo saat itu masih menampilkan README versi awal karena *default branch* masih `feat/T-002-migrasi`, dan screenshot lama (T-019) memperlihatkan desain dasbor lama serta peta abu-abu.
- **Keputusan:** Screenshot baru diambil dari branch `fix/T-056-peta-hp` (kode terbaik yang tersedia saat ini) untuk halaman depan, dasbor, detail loker, dan tampilan HP, lalu dipasang di `README.md` bersama tautan demo dan seksi **Cara Penggunaan**. Panduan lengkap ditaruh di `docs/PANDUAN_PENGGUNAAN.md`. Keluaran `tests/e2e/loker-screenshot.spec.ts` dialihkan ke `docs/screenshots/e2e/` supaya menjalankan E2E tidak menimpa gambar showcase. Kolom *Website* pada About dan *default branch* diubah manual oleh pemilik proyek lewat UI GitHub karena `gh` CLI tidak terpasang di mesin pengembangan.
- **Konsekuensi:** Tidak ada dependensi atau layanan baru. Screenshot merepresentasikan kode T-056 yang belum tentu sudah ada di `main` pada saat PR ini dibuka, sehingga T-056 sebaiknya di-merge lebih dulu agar tampilan di repo dan di kode konsisten. Tautan demo bergantung pada ketersediaan hosting gratis.
- **Alternatif yang dipertimbangkan:** (1) GIF demo interaktif — ditolak karena ukuran berkas dan kebutuhan alat rekam; (2) redesign UI lebih lanjut — ditolak karena di luar cakupan permintaan dan F1–F6 sudah lulus evals; (3) memakai screenshot lama — ditolak karena tidak menggambarkan tampilan terkini.
- **Catatan penomoran:** ADR-013 dibuat di branch `fix/T-056-peta-hp`; ADR ini sengaja bernomor 014 agar tidak bentrok. Branch tersebut sudah di-merge ke `main` lewat PR #24.

### ADR-015: Format showcase README meniru repo sejawat

- **Status:** Accepted
- **Tanggal:** 2026-11-26
- **Konteks:** Pemilik proyek menunjukkan repo `oelofficial97-coder/saudara-order` sebagai contoh tampilan GitHub yang baik dan meminta LokerDekat disamakan, bahkan lebih jelas. Masukan dosen sebelumnya sudah menghasilkan 5 screenshot, tetapi README belum mengajarkan cara kerja tiap fitur dan belum punya alur/arsitektur visual.
- **Keputusan:** README ditulis ulang dengan pola: badge + tautan cepat, Ringkasan Proyek, **Tampilan Aplikasi** dalam tabel dua kolom (gambar bisa diklik + nomor + deskripsi + label F1–F6), Cara Penggunaan ringkas, diagram Mermaid untuk **Alur Sistem** dan **Arsitektur Sistem**, tabel fitur, tech stack, pengujian, status, dan dokumentasi. Tambahan 6 screenshot diambil untuk menunjukkan cara kerja F1 (masuk), F4 (panel/form/pemilih titik/laporan), dan F6 (favorit), sehingga total 11 gambar. Screenshot laporan admin sengaja dibatasi pada tabel agregat agar nama/email pengguna tidak tampil di README publik.
- **Konsekuensi:** Tidak ada perubahan stack atau dependensi; diagram Mermaid dan badge memakai fitur GitHub/shields.io bawaan. README lebih panjang tetapi tiap bagian memetakan bukti ke fitur. Setelah gerbang lulus, PR #17 di-merge dan *default branch* diganti ke `main` agar showcase menjadi tampilan permanen; About diisi deskripsi + tautan website.
- **Alternatif yang dipertimbangkan:** (1) Menyalin mentah README teman — ditolak karena stack dan fiturnya berbeda; (2) hanya menambah screenshot tanpa struktur — ditolak karena tidak menjelaskan cara kerja; (3) GIF demo — ditolak karena ukuran dan alat rekam.

### ADR-016: Penyelarasan perintah tes dan penandaan versi dokumentasi

- **Status:** Accepted
- **Tanggal:** 2026-11-29
- **Konteks:** Audit menemukan bahwa `php artisan test` tidak terdaftar pada Laravel 13.38.0 yang terpasang (`Command "test" is not defined`), tetapi perintah itu dipakai di `ci.yml`, `composer.json`, `SPEC.json`, `AGENTS.md`, dan beberapa dokumen. README sudah memakai `vendor/bin/phpunit`. Selain itu, repository belum memiliki tag Git, sehingga nomor versi di CHANGELOG tidak bisa diklaim sebagai tag nyata.
- **Keputusan:** (1) Seluruh gerbang tes diselaraskan ke `vendor/bin/phpunit` pada konfigurasi dan dokumentasi, tanpa melemahkan kriteria lulus. (2) `v1.0.0`, `v1.1.0`, dan `v1.1.1` dipakai sebagai penanda dokumentasi yang dipetakan ke rentang commit nyata, dengan catatan eksplisit bahwa belum ada tag; pembuatan tag menunggu persetujuan terpisah. (3) Prefix branch `feat/*` yang sudah dipakai didokumentasikan sebagai standar aktual, dengan `feature/*` sebagai alternatif untuk task baru. (4) Badge jumlah tes statis dihapus; hasil pengujian dicantumkan hanya setelah dijalankan ulang.
- **Konsekuensi:** CI sekarang menjalankan perintah yang benar-benar tersedia. Tidak ada riwayat commit, branch, atau tag yang diubah. Kata sandi demo dibedakan antara seeder lokal dan produksi. Klaim aset Leaflet lokal dikoreksi menjadi CDN untuk cabang `main`.
- **Alternatif yang dipertimbangkan:** (1) Mempertahankan `php artisan test` — ditolak karena perintahnya tidak ada; (2) membuat tag tanpa persetujuan — ditolak karena menambah ref Git di luar lingkup; (3) mengganti nama seluruh branch ke `feature/*` — ditolak karena merusak riwayat dan tidak diperlukan.
- **Tindak lanjut 2026-11-29:** Pemilik proyek menyetujui pembuatan tag. Tag beranotasi `v1.0.0` (`0a3de96`), `v1.1.0` (`ed57150`), dan `v1.1.1` (`7543b56`) dibuat dan di-push ke `origin`. Pernyataan "belum ada tag" pada Konteks dan Keputusan di atas mencatat keadaan saat keputusan diambil, bukan keadaan akhir repository. Pemilik kemudian memberikan izin pembersihan: 52 branch lokal dan 49 branch remote yang sudah ter-merge dihapus; branch dengan PR terbuka atau commit belum tergabung dipertahankan.

### ADR-017: Turunan warna primer yang memenuhi kontras AA

- **Status:** Accepted
- **Tanggal:** 2026-11-29
- **Konteks:** Pengukuran rasio kontras pada [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) menunjukkan warna merek `#0D9488` hanya 3,74:1 terhadap putih — gagal ambang 4,5:1 WCAG AA untuk teks biasa — sedangkan border `#CBD5E1` hanya 1,48:1, gagal ambang 3:1 untuk elemen UI. Keduanya dipakai pada tombol, tautan, dan kartu loker.
- **Keputusan:** Warna merek di `SPEC.json` tidak diubah. `public/css/app.css` memperkenalkan `--color-primary` `#0F766E` (5,47:1 terhadap putih) untuk teks dan permukaan tombol, `--color-primary-dark` `#115E59` (7,58:1) untuk hover/fokus, serta `--color-primary-accent` `#0D9488` untuk gradien dan aksen dekoratif non-teks. `--color-border` diganti `#7C8CA3` (3,42:1) dan `--color-focus` `#0F766E`.
- **Konsekuensi:** Nuansa merek tetap dikenali melalui aksen terang, sementara teks dan kontrol interaktif memenuhi AA. Tidak ada perubahan struktur atau perilaku aplikasi; perubahan terbatas pada token CSS dan dokumentasi desain. Seluruh pasangan warna yang diuji dihitung ulang dan lulus.
- **Alternatif yang dipertimbangkan:** (1) Mengubah `SPEC.json` menjadi `#0F766E` — ditolak karena mengganti nilai spesifikasi yang sudah disetujui; (2) membiarkan warna apa adanya dan berdalih teks besar — ditolak karena tombol dan tautan memakai teks biasa; (3) menambah garis tepi gelap pada tombol — ditolak karena tidak memperbaiki kontras teks.

## Delegated Choices

Semua pilihan dibuat langsung oleh mahasiswa.

## Assistant Proposals

| Bidang SPEC | Nilai yang diusulkan asisten | Alasan singkat | Disetujui mahasiswa |
|---|---|---|---|
| `meta.one_liner` | Kalimat ringkas ≤ 140 karakter | Tidak ada pertanyaan tersendiri untuk tagline | ya |
| `features.acceptance` | Butir aksi–hasil teramati tiap fitur | C-04b dijawab lewat draf yang disetujui | ya |
| `features.priority` | must: F1, F2, F3, F4; should: F5; could: F6 | C-05 memakai usulan asisten | ya |
| `goals` | Dua tujuan hasil utama | C-20 dijawab lewat draf yang disetujui | ya |
| `metrics` | Dua metrik beserta cara ukur | C-20 dijawab lewat draf yang disetujui | ya |
| `non_goals` | Tanpa lamaran/CV, tanpa pembayaran/notifikasi/chat, tanpa aplikasi mobile | C-20 dijawab lewat draf yang disetujui | ya |
| `users` | Persona pencari kerja dengan kutipan berlabel ilustrasi | C-03b tidak terjawab sehingga dirumuskan asisten | ya |
| `design` | Nada ramah, primer `#0D9488`, font sistem, tanpa mode gelap | W-05 memakai usulan asisten | ya |
| `data.entities` | Tiga tabel `users`, `jobs`, `favorites` beserta field | W-03 memakai draf asisten | ya |
| `risks` | Empat risiko teknis/proyek (koordinat, MariaDB 10.1, GPS origin, durasi) | Risiko teknis diisi asisten | ya |
| `stack.custom_layers` | backend, frontend, database, auth, hosting, testing | Lapisan diuraikan dari pilihan mahasiswa | ya |

**Konflik antar kriteria yang diselesaikan saat penyusunan SPEC:**

- K1: R1 (minimal 3 loker tampil) bentrok dengan F5 (kata kunci tanpa hasil) → R1 hanya berlaku saat tidak ada pencarian atau filter aktif; ditulis ke acceptance F2.
- K2: R2 (koordinat wajib) bentrok dengan F4 (admin menambah loker) → form menolak penyimpanan bila kolom wajib kosong; loker tanpa koordinat tidak ditayangkan.
- K3: Metrics "10 loker muncul semua" bentrok dengan filter radius → dasbor tanpa radius menampilkan seluruh loker aktif; radius hanya menyaring bila dipilih.
- K4: Lokasi GPS dipakai pengurutan bentrok dengan minimisasi data → koordinat hanya dikirim saat sesi dan tidak disimpan.

## Open Questions

| Hal yang belum pasti | Perintah verifikasi | Pemilik | Kapan diputuskan |
|---|---|---|---|
| ~~Versi Laravel terbaru~~ **Terverifikasi 2026-10-25:** `laravel/framework v13.38.0`, PHP 8.3.35, MariaDB 10.1.32 | `composer show laravel/framework`, `php -v`, `mysql --version` | mahasiswa | selesai saat `T-001` |
| ~~Kompatibilitas MariaDB 10.1 dengan Laravel 13 saat menjalankan migrasi~~ **Selesai 2026-10-25 saat `T-002`:** gagal awal karena batas indeks 767 byte, diselesaikan dengan charset `utf8` pada `db_loker_v2` (ADR-008) | `php artisan migrate` pada `db_loker_v2` | mahasiswa | selesai saat `T-002` |
| Batas paket gratis bila kelak butuh hosting publik | cek paket terbaru di situs penyedia | mahasiswa | setelah tugas selesai |
| ~~Penentuan koordinat pusat Probolinggo sebagai konfigurasi atau seeder~~ **Diputuskan 2026-10-26 saat `T-007`:** konfigurasi `config/loker.php` (ADR-009) | baca ADR-009 dan jalankan tes `DashboardOrderTest` | mahasiswa | selesai saat `T-007` |
| Kebutuhan verifikasi email di masa depan | putuskan bersama dosen | dosen | setelah penilaian |
