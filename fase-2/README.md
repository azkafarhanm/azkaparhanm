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

Diperbarui setiap tutup sesi. Terakhir: 19 Desember 2026, sesudah Hari 6 (ditulis 20 Desember).

```
kuis terakhir         #38, 12/16, salah nomor:
                      1  pg_restore --list ... | grep Student (salah dua kali berturut-turut)
                      2  ${x%/*} (hasilnya foldernya, bukan nama file)
                      5  FROM Student tanpa kutip dua (relation "student" does not exist)
                      16 source (membaca file lalu menjalankan isinya)
kuis berikutnya       #39, giliran Week 4 dan Week 9
                      kosakata: 2 dari 3 soal dari kosakata CS50P Week 4 dan Week 9,
                      1 dari bacaan fase 2
wajib diulang         pg_restore --list | grep           di #39 dan #40, bentuk berbeda
                      ${x%/*} (dan # ## %%)               di #39 dan #40
                      kutip dua di nama tabel SQL         di #39 dan #40
                      source                              di #39 dan #40
                      (pytest.raises sudah selesai, benar di #38)
pemanasan berikutnya  materi Hari 6:
                      bash -c (c = command) dan kutip satu yang sengaja di tes source
                      titik koma ; di bash lawan di SQL
                      date +%Y-%m-%d: gunanya +, %Y lawan %y, %M itu menit
                      set -eu, kenapa -u penting (NEON_URL kosong)
                      source terpisah dua baris -> filename argument required
                      -rwxrwxrwx di /mnt/d (chmod tidak berlaku di drive Windows)
                      ulangan yang masih setengah di pemanasan Hari 6:
                      kutip satu membungkus $LATIHAN_URL -> role "azka" does not exist
                      arti --no-privileges
                      > tanpa tujuan -> syntax error near unexpected token newline
posisi roadmap        langkah 0, pengamanan TahfidzFlow:
                      backup otomatis: file rahasia selesai (source 145),
                      backup.sh versi pertama jalan (dump bertanggal otomatis, 570K)
lanjut dari           pengaman -pooler di backup.sh (langkahnya sudah ditulis), lalu hapus dump lama,
                      lalu Task Scheduler (fase-2/pengamanan-tahfidzflow.md, Hari 6, Yang mau dicoba)
murojaah fase 2       19 Des terlewat (kuis duluan), yang pertama jadi Sabtu 26 Des 05.20,
                      pilih dari daftar di fase-2/murojaah.md
murojaah CS50P        #14 selesai Minggu 20 Des, berikutnya #15, Minggu 27 Des 05.20
```
