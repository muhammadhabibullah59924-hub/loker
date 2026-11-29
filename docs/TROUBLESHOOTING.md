# Pemecahan Masalah LokerDekat

Gejala, penyebab yang pernah terjadi, dan langkah perbaikan. Rujukan tambahan: [DEPLOY.md](../DEPLOY.md), [LESSONS.md](LESSONS.md), dan [EVALS.md](EVALS.md).

## Lingkungan lokal

| Gejala | Penyebab umum | Langkah perbaikan |
|---|---|---|
| Website `http://localhost/loker/` tidak bisa dibuka / 500 | Apache atau MySQL XAMPP belum aktif | Aktifkan kedua layanan, lalu cek log akses Apache dan `storage/logs/laravel.log`. Ini pernah terjadi pada T-016 |
| E2E Playwright gagal dengan halaman `500 Server Error` | MySQL lokal mati sehingga query dasbor gagal | Nyalakan MySQL, pastikan port 3306 aktif dan database `db_loker_v2` ada, lalu ulang `npx playwright test` |
| `Command "test" is not defined` saat menjalankan `php artisan test` | Laravel 13.38.0 tidak menyediakan perintah tersebut | Gunakan `vendor/bin/phpunit`; perintah ini sudah dipakai di CI dan seluruh dokumen |
| `vendor/bin/phpunit: No such file or directory` | Dependency dev belum terpasang | Jalankan `composer install` (tanpa `--no-dev`) lalu ulangi |
| `Class "PHPUnit\TextUI\Application" not found` | Proses `composer install` terpotong saat *dump autoload* | Jalankan `composer dump-autoload --no-scripts`, atau ulangi `composer install` dengan batas waktu lebih lama; jangan hapus `vendor/` atau ubah `composer.lock` |
| `composer install --no-dev --optimize-autoloader` terpotong timeout | Proses uninstall + autoload belum selesai | Ulangi perintah yang sama dengan timeout lebih lama (T-051/LESSONS.md) |

## Database dan migrasi

| Gejala | Penyebab umum | Langkah perbaikan |
|---|---|---|
| `Unknown column 'is_premium' in 'field list'` saat simpan/ubah loker | Migrasi `2026_11_18_000000_add_is_premium_to_jobs_table` masih `Pending` | Jalankan `php artisan migrate:status`; bila ada yang pending, jalankan `php artisan migrate` (non-destruktif). Toleransi saat membaca tidak menggantikan migrasi saat menulis (ADR/T-054) |
| Seeder gagal karena kolom baru belum ada | Database lokal tertinggal migrasi | Periksa kolom aktif; `LokerSeeder` sudah dilewati kolom yang belum ada, tetapi jalur tulis admin tetap memerlukan migrasi |
| Tes memakai database nyata / hasil tidak konsisten setelah deploy | `config:cache` membekukan konfigurasi sehingga `phpunit.xml` tidak dipakai | Jalankan `php artisan optimize:clear` sebelum `vendor/bin/phpunit`, lalu bangun ulang cache setelah seluruh gerbang lulus |
| Dasbor kosong padahal seeder sudah jalan | Data tidak ter-import atau semua loker berstatus nonaktif/kadaluarsa/ tanpa koordinat | Cek `php artisan db:seed --force` (dengan izin) atau import ulang SQL; dasbor sengaja menyembunyikan loker tanpa koordinat dan yang sudah lewat batas lamaran (R2, T-015) |

## Tampilan dan fitur

| Gejala | Penyebab umum | Langkah perbaikan |
|---|---|---|
| Filter tipe/divisi tidak memengaruhi bagian "Loker Populer" | Regresi lama karena query populer terpisah | Sudah diperbaiki di T-052; pastikan kode memakai filter yang sama dan jalankan `SearchFilterTest` |
| Peta tidak tampil di HP | Aset Leaflet CDN terblokir atau perangkat tidak mendukung | Cabang `fix/T-056-peta-hp` memakai aset self-host dan sudah dipasang di hosting; alamat teks tetap ditampilkan sebagai cadangan |
| Permintaan lokasi ditolak browser | Origin bukan `localhost` atau HTTPS | Akses lewat `http://localhost/loker/` atau HTTPS; bila tetap ditolak, aplikasi memakai urutan default pusat Probolinggo dan menampilkan peringatan |
| Tata letak rusak / gaya Bootstrap tidak muncul | CDN jsDelivr tidak reachable | Periksa koneksi jaringan dan versi 5.3.8 pada `resources/views/layouts/app.blade.php` |
| Statistik tidak tampil dengan pesan variabel undefined | Key data view tidak sama dengan variabel Blade | Pastikan key `jumlahLokerAktif`, `jumlahLokerPopuler`, dll. persis dengan nama variabel di view (LESSONS.md, 2026-11-18) |

## Hosting produksi

| Gejala | Penyebab umum | Langkah perbaikan |
|---|---|---|
| Halaman 500 di hosting | `DB_*` salah atau folder `storage/` belum writable | Baca `storage/logs/laravel.log`, perbaiki `.env` atau permission folder |
| Halaman putih kosong | `APP_KEY` kosong / `.env` tidak terbaca | Pastikan `.env` ada di `htdocs/loker/` dan `APP_KEY=base64:...` terisi |
| Semua halaman 404 | `.htaccess` tidak ter-upload atau struktur folder salah | Upload ulang `.htaccess`; pastikan `public/index.php` ada di `htdocs/loker/public/` |
| Tautan masih mengarah `localhost` | `APP_URL` belum diganti | Set `APP_URL=https://lokerdekat.rf.gd/loker` di `.env` produksi |
| Izin lokasi ditolak di HP | SSL belum aktif | Aktifkan SSL gratis dan buka dengan `https://` |
| Kata sandi demo tidak berhasil di website live | Password produksi sudah diganti pemilik 2026-11-26 | Gunakan kata sandi yang ditetapkan pemilik; jangan menganggap `password` berlaku di produksi |
| Tautan live tidak merespons dari lingkungan pengembangan | Kendala jaringan/hosting dari lingkungan pengembangan | Catat hasil pengecekan; keputusan pemilik tetap memasang tautan di README (lihat `PROGRESS.md`, T-057) |

## Kualitas kode

| Gejala | Penyebab umum | Langkah perbaikan |
|---|---|---|
| `vendor/bin/pint --test` gagal | Format kode belum sesuai aturan Pint | Jalankan `vendor/bin/pint` untuk memperbaiki, lalu ulangi `--test`; jangan menonaktifkan lint |
| Tes gagal setelah perubahan | Perilaku baru belum mendapat tes atau ekspektasi usang | Perbaiki kode penyebab; perubahan tes wajib dijelaskan di PR dan dicatat di [DECISIONS.md](DECISIONS.md) |
| CI merah sementara lokal hijau | Versi runtime/action atau perintah gerbang berbeda | Pastikan CI memakai perintah yang sama dengan [EVALS.md](EVALS.md); versi `actions/checkout` sudah di-pin ke SHA v7.0.1 sejak T-051 |

## Escalation

Bila satu masalah tidak selesai setelah tiga pendekatan, catat di [PROGRESS.md](PROGRESS.md), tandai task sebagai `blocked` di [TASKS.md](TASKS.md), lalu minta bantuan manusia sesuai [WORKFLOW.md](WORKFLOW.md). Jangan mematikan tes, menurunkan standar keamanan, atau mengarang hasil pengujian.
