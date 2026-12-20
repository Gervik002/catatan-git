# Catatan Git

Perintah Git yang paling sering dipakai, dalam bahasa Indonesia.

## Memulai

| Perintah | Kegunaan |
|---|---|
| `git clone <url>` | Menyalin repositori ke komputer |
| `git init` | Membuat repositori baru di folder ini |
| `git status` | Melihat berkas yang berubah |

## Menyimpan perubahan

| Perintah | Kegunaan |
|---|---|
| `git add <berkas>` | Memilih berkas untuk commit berikutnya |
| `git commit -m "pesan"` | Menyimpan perubahan yang dipilih |
| `git push` | Mengirim commit ke GitHub |
| `git pull` | Mengambil perubahan terbaru dari GitHub |

## Membatalkan

| Perintah | Kegunaan |
|---|---|
| `git restore <berkas>` | Membuang perubahan yang belum di-commit (tidak bisa dikembalikan) |
| `git restore --staged <berkas>` | Mengeluarkan berkas dari commit berikutnya tanpa membuang isinya |
| `git commit --amend` | Memperbaiki commit terakhir yang belum di-push |
| `git revert <commit>` | Membuat commit baru yang membatalkan commit lama; aman untuk yang sudah di-push |

## Melihat riwayat

| Perintah | Kegunaan |
|---|---|
| `git log --oneline` | Melihat daftar commit secara ringkas |
| `git diff` | Melihat perubahan yang belum dipilih untuk commit |
| `git diff --staged` | Melihat perubahan yang akan masuk commit berikutnya |
