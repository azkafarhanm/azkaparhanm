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

Diperbarui setiap tutup sesi. Terakhir: 22 Desember 2026, sesudah Hari 9.

```
kuis terakhir         #41, 11/17, salah nomor:
                      1  FROM "Student" pakai kutip dua (salah ke-3 kali, sudah dibuktikan: tanpa kutip
                         -> relation "student" does not exist, dengan kutip -> 255)
                      3  echo $? sesudah ls gagal = 2 (bukan 0; 0 cuma untuk berhasil)
                      4  is_even cuma print tanpa return -> if menerima None -> True lalu ganjil
                      9  source lalu bash -c '...' -> 0 (bash baru bersih, NEON_URL tidak di-export)
                      14 bintang di dalam kutip tidak diganti bash ("$FOLDER"/*.dump yang benar)
                      15 operand = bahan yang dikerjakan perintah
kuis berikutnya       #42, giliran Week 2 dan Week 7
                      kosakata: 2 dari 3 soal dari kosakata CS50P Week 2 dan Week 7,
                      1 dari bacaan fase 2 (Hari 9: append, redirect, stderr, name resolution, invert, ...)
wajib diulang         dari #41, di #42 dan #43, bentuk berbeda:
                      "Student" kutip dua, echo $? sesudah perintah gagal (bukan 0),
                      print tanpa return di dalam if (None = false), source tidak ikut ke bash -c,
                      * di dalam kutip, operand
                      dari #40, terakhir kali di #42 (benar di #41 tapi jadwalnya sampai #42):
                      generator sekali pakai / ( ) lawan [ ], sep dan end di print
pemanasan berikutnya  ulangan Hari 8 yang belum benar:
                      kenapa pg_dump butuh alamat direct (satu sambungan utuh), bukan -pooler
                      if -pooler di bawah source (set -u), exit 1 = tanda GAGAL, bukan berhasil
                      ls -1r | tail -n +8 (mulai baris 8 sampai habis), xargs tanpa -r -> missing operand,
                      keluar 123, set -e menghentikan skrip
                      kenapa centang AC power harus dihapus
                      materi Hari 9:
                      > lawan >>, jalur 1 lawan jalur 2, arti 2>&1
                      exec >> "$LOG" 2>&1: kenapa berlaku ke semua baris, kenapa ditaruh di atas source
                      log ada "mulai" tanpa "selesai" artinya apa
                      grep -c, -i, -v
                      "Temporary failure in name resolution" artinya apa
posisi roadmap        langkah 0, pengamanan TahfidzFlow:
                      backup otomatis lengkap: backup.sh (log, source, pengaman -pooler, dump bertanggal,
                      simpan 7 terbaru) + task "Backup TahfidzFlow" Daily 06:30 (Run manual 0x0)
                      ringkasan satu halaman ada di atas fase-2/pengamanan-tahfidzflow.md
                      sisa langkah 0: bukti jalan sendiri, rollback Vercel percobaan, sslmode,
                      catatan bukti dampak; sesudah itu langkah 1 JavaScript
lanjut dari           cek backup jalan sendiri Rabu 23 Des sesudah 06.30:
                      ls -lh /mnt/d/backup-tahfidzflow/ ada dump tanggal 23,
                      grep 2026-12-23 /mnt/d/backup-tahfidzflow/backup.log ada mulai dan selesai,
                      Last Run Result 0x0 jam 06.30. Lalu poin berikutnya di "Yang mau dicoba" Hari 9
murojaah fase 2       yang pertama Sabtu 26 Des 05.20, pilih dari daftar di fase-2/murojaah.md
                      (cocokkan sesudahnya dengan ringkasan "urutan backup dari nol")
murojaah CS50P        #15, Minggu 27 Des 05.20
```
