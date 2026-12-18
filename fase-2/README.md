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

Diperbarui setiap tutup sesi. Terakhir: 18 Desember 2026, sesudah Hari 5.

```
kuis terakhir         #37, 15/16, salah nomor 7 (pg_restore --list cuma menampilkan daftar isi,
                      database tidak disentuh)
kuis berikutnya       #38, giliran Week 3 dan Week 8
                      kosakata: 2 dari 3 soal diambil dari kosakata CS50P Week 3 dan Week 8,
                      1 dari bacaan fase 2 (aturan baru mulai #38, berlaku seterusnya
                      ikut giliran minggu)
wajib diulang         pg_restore --list                  di #38 dan #39, bentuk berbeda
                      pytest.raises / DID NOT RAISE      sekali lagi di #38
                      (shuffle sudah selesai, benar di #37)
pemanasan berikutnya  materi Hari 5:
                      ${x#*/} lawan ${x##*/} (dan % %%), wildcard bukan regex, * nol atau lebih
                      kutip satu membungkus semua di psql: kenapa jadi role "azka" does not exist
                      arti --no-owner dan --no-privileges
                      printf "NEON_URL='%s'\n" dan > yang butuh nama file
                      arti -rw------- dan chmod 600
                      ulangan: tiga cek isi NEON_URL (yang kemarin lupa: cek panjang)
posisi roadmap        langkah 0, pengamanan TahfidzFlow:
                      pg_dump berhasil, restore ke database percobaan terbukti (255 = 255),
                      backup otomatis langkah 2 dari 3 (file rahasia backup.env sudah dibuat,
                      tinggal tes source)
lanjut dari           tes source backup.env, lalu backup.sh, lalu Task Scheduler
                      (fase-2/pengamanan-tahfidzflow.md, Hari 5, Yang mau dicoba)
murojaah fase 2       pertama Sabtu 19 Des 05.20, pilih dari daftar di fase-2/murojaah.md
murojaah CS50P        berikutnya #14, Minggu 20 Des 05.20
```
