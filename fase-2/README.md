# Fase 2

CS50P tamat 12 Desember 2026 (arsipnya di folder [`cs50p`](../cs50p)). Folder ini berisi catatan fase 2 roadmap saya.

Jembatan dari CS50P ke sini ada di [`cs50p/setelah-sertifikat.md`](../cs50p/setelah-sertifikat.md), Hari 1 sampai 4. Catatan di folder ini meneruskan hitungannya mulai Hari 5.

## Roadmap fase 2

Target bulan 5 sampai 7. Praktiknya di `aplikasi-apotik` dan TahfidzFlow.

```
0. pengamanan TahfidzFlow    backup, log error, rollback (tugas fase 0 yang belum dikerjakan)
   catatan bukti dampak      jumlah guru, santri, sejak kapan dipakai
1. JavaScript dan cara kerja web
2. Git lewat terminal
3. TypeScript dan SQL
4. React dan Next.js
```

Tanda lulusnya satu kalimat: *bisa menelusuri satu alur TahfidzFlow dari halaman sampai database.*

Pegangannya: satu jalur utama per fase, tidak menambah kursus baru sebelum yang sekarang selesai.

## Isi folder

```
pengamanan-tahfidzflow.md    backup, restore, log error, rollback, sslmode
murojaah.md                  murojaah fase 2, tiap Sabtu 05.20
```

Satu file per topik, isinya dibagi per Hari. File baru menyusul sesuai urutan roadmap.

## Murojaah mingguan

```
Sabtu 05.20    murojaah fase 2, satu prosedur dari layar kosong    fase-2/murojaah.md
Minggu 05.20   murojaah CS50P, satu soal lama dari layar kosong    cs50p/murojaah.md
```

Keduanya tanpa catatan, tanpa AI, Copilot dimatikan, dokumentasi boleh dibuka. Yang harian (sesudah kuis) namanya pemanasan, bukan murojaah.

## Kuis harian

Sekitar 15 soal, pilihan ganda:

```
~8 soal    materi fase 2 yang baru dipelajari
~4 soal    CS50P lama, dua minggu yang sedang gilirannya
~3 soal    kosakata Inggris dari dokumentasi dan bacaan fase 2
```

Giliran minggu CS50P lama, berputar terus mulai Kuis #38:

```
#38   Week 3 dan Week 8
#39   Week 4 dan Week 9
#40   Week 0 dan Week 5
#41   Week 1 dan Week 6
#42   Week 2 dan Week 7
#43   kembali ke Week 3 dan Week 8, dan seterusnya
```

Soal yang salah muncul lagi di dua kuis berikutnya dengan bentuk berbeda.

## Posisi terakhir

Diperbarui setiap tutup sesi. Terakhir: 21 Desember 2026, sesudah Hari 8.

```
kuis terakhir         #40, 11/16, salah nomor:
                      4  "Student" pakai kutip dua di SQL (Postgres mengecilkan nama tanpa kutip dua)
                      6  generator sekali pakai: sum pertama 6, sum kedua 0 (salah dua kali berturut,
                         sudah dibuktikan di python3, termasuk versi kurung siku = 6 dan 6)
                      10 echo $? sesudah berhasil = 0
                      11 print tanpa return -> 25 lalu None
                      12 print sep="-" end="" -> halo,-parhan!
kuis berikutnya       #41, giliran Week 1 dan Week 6
                      kosakata: 2 dari 3 soal dari kosakata CS50P Week 1 dan Week 6,
                      1 dari bacaan fase 2 (Hari 8: verbose, recursive, operand, hibernate, ...)
wajib diulang         "Student" kutip dua di nama tabel SQL   di #41 dan #42, bentuk berbeda
                      generator sekali pakai / ( ) lawan [ ]  di #41 dan #42
                      echo $? = 0 artinya berhasil            di #41 dan #42
                      print tanpa return -> None              di #41 dan #42
                      sep dan end di print                    di #41 dan #42
                      sekali lagi di #41 (benar di #40):
                      pg_restore --list tanpa database, ${x##*/} lawan ${x%/*},
                      source / bash baru tidak membawa variabel, __name__ saat di-import, lulled
pemanasan berikutnya  materi Hari 8:
                      kenapa pg_dump butuh alamat direct, bukan -pooler
                      blok if -pooler: kenapa harus di bawah source, exit 1 gunanya apa
                      [[ ]] lawan [ ] lawan (( ))
                      ls -1r | tail -n +8: kenapa itu "semua kecuali 7 terbaru"
                      xargs -r (no run if empty, bukan reverse), kenapa tanpa -r skrip gagal
                      $LASTEXITCODE lawan $? di PowerShell
                      kenapa centang AC power di Task Scheduler harus dihapus
                      ulangan yang masih setengah di pemanasan Hari 7:
                      siapa yang mengisi $X di kutip dua lawan kutip satu (bukan kutipnya)
                      unbound = belum pernah diisi, X="" lolos set -u
                      titik koma ; di SQL (query selesai, psql menunggu ;)
posisi roadmap        langkah 0, pengamanan TahfidzFlow:
                      backup.sh lengkap (source, pengaman -pooler, dump bertanggal, simpan 7 terbaru),
                      jalan dari PowerShell lewat wsl.exe -d Ubuntu-24.04
lanjut dari           cek task Backup TahfidzFlow di Task Scheduler (Daily 06:30, run after missed,
                      AC power dihapus, network Any connection): $LASTEXITCODE di baris sendiri,
                      Run manual, Last Run Result 0x0. Langkahnya di fase-2/pengamanan-tahfidzflow.md
                      Hari 8. Lalu cek dump pagi berikutnya muncul sendiri, lalu log ke file.
murojaah fase 2       yang pertama Sabtu 26 Des 05.20, pilih dari daftar di fase-2/murojaah.md
murojaah CS50P        #15, Minggu 27 Des 05.20
```
