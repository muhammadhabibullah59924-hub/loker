# Alur Kerja Git LokerDekat

Standar branch, commit, pull request, dan penandaan rilis. Aturan ini merangkum praktik yang sudah terlihat di riwayat repository dan rinciannya ada di [WORKFLOW.md](WORKFLOW.md), [CODE_STYLE.md](CODE_STYLE.md), dan [AGENTS.md](../AGENTS.md).

## Branch

`main` adalah cabang stabil dan default. Cabang ini dilindungi: tidak menerima commit langsung, hanya menerima PR yang CI-nya hijau dan sudah ditinjau manusia.

| Prefix | Kegunaan | Contoh nyata di repository |
|---|---|---|
| `feat/` | Pengembangan fitur | `feat/T-006-jarak`, `feat/T-053-paginasi-dasbor` |
| `fix/` | Perbaikan bug | `fix/T-016-akses-website`, `fix/T-056-peta-hp` |
| `docs/` | Perubahan dokumentasi/deploy | `docs/T-057-tampil-github`, `docs/T-054-deploy-lokal` |
| `test/` | Pengujian | `test/T-012-e2e` |
| `dependabot/` | Pembaruan dependensi otomatis | `dependabot/composer/laravel/framework-13.42.0` |

Repository ini memakai `feat/*`, bukan `feature/*`. Prefix `feature/*` dapat dipakai sebagai alternatif untuk task baru, tetapi branch lama **tidak diganti namanya**. Satu cabang hanya menampung satu task `T-nnn`; cabang dihapus setelah merge dan review.

Sebelum membuka PR, perbarui cabang tugas dengan **merge `main` ke cabang**, bukan rebase. Riwayat lama tidak ditulis ulang.

## Commit

Format Conventional Commits: `tipe(ruang-lingkup): ringkasan imperatif`, maksimal 72 karakter, satu perubahan logis, dengan rujukan task di badan commit atau PR.

| Tipe | Penggunaan | Contoh dari riwayat |
|---|---|---|
| `feat` | Fitur baru | `feat(T-006): DistanceService Haversine beserta unit test` |
| `fix` | Perbaikan bug | `fix(T-051): pin actions/checkout ke v7.0.1 (node24)` |
| `docs` | Dokumentasi | `docs(T-057): tulis ulang README bergaya showcase dengan 11 screenshot` |
| `test` | Pengujian | `test(T-057): simpan screenshot E2E terpisah dari showcase README` |
| `refactor` | Perbaikan struktur tanpa ubah perilaku | `refactor(service): pindahkan logika urutan ke DistanceService` |
| `chore` | Pemeliharaan | `chore(setup): inisialisasi Laravel 13 dan paket dokumen proyek (T-001)` |
| `build` / `ci` | Dependensi dan CI | `build(deps): bump laravel/framework` |

Dilarang: commit langsung ke `main`, force push, `git reset --hard`, dan penghapusan branch tanpa persetujuan.

## Pull request

1. Buka PR dari cabang task ke `main` memakai `.github/pull_request_template.md`.
2. Isi ringkasan, ID task (`T-nnn`), ID fitur (`F1`–`F6`), cara menguji, dan hasil gerbang [EVALS.md](EVALS.md).
3. Cantumkan bukti bila tampilan berubah — screenshot showcase tersedia di [`docs/screenshots/`](screenshots/).
4. Pastikan tidak ada rahasia, data pribadi nyata, atau perubahan di luar lingkup task.
5. CI wajib hijau; **manusia wajib meninjau** sebelum merge. Agen berhenti di titik ini.
6. Setelah merge, perbarui [PROGRESS.md](PROGRESS.md), [TASKS.md](TASKS.md), dan [DECISIONS.md](DECISIONS.md) bila ada keputusan baru.

## Gerbang sebelum PR

```bash
vendor/bin/pint --test
vendor/bin/phpunit
npx playwright test
composer install --no-dev --optimize-autoloader
```

`php artisan test` tidak tersedia pada Laravel 13.38.0 yang terpasang. Detail dan kriteria lulus ada di [EVALS.md](EVALS.md).

## Penandaan rilis

Saat ini **belum ada tag Git**. [CHANGELOG.md](CHANGELOG.md) memakai `v1.0.0`, `v1.1.0`, dan `v1.1.1` sebagai penanda dokumentasi yang dipetakan ke commit nyata. Bila pemilik proyek menyetujui pembuatan tag, tag dibuat pada commit yang tercantum di CHANGELOG tanpa menulis ulang riwayat. Dependabot dan CI sudah dikonfigurasi di `.github/`.

## Riwayat yang sudah ada

- 107 commit pada `main` saat audit 2026-11-29, dengan dua identitas penulis (`habil` dan `muhammadhabibullah59924-hub`).
- Task `T-001` sampai `T-057`, PR hingga #19, dan cabang Dependabot untuk Composer serta GitHub Actions.
- `actions/checkout` di CI di-pin ke SHA v7.0.1 sejak T-051 untuk menghilangkan peringatan runtime Node 20.
