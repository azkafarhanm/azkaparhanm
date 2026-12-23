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

Diperbarui setiap tutup sesi. Terakhir: 23 Desember 2026, sesudah Hari 10.

```
kuis terakhir         #42, 15/18, salah nomor:
                      3  is_hafal cuma print tanpa return -> if menerima None -> "belum"
                         (salah ke-4 kali: #40 no 11, #41 no 4, #42 no 3)
                      12 break sejajar if -> jalan di putaran pertama, cuma sekali tanya
                      14 regex .+@.+.edu meloloskan harvardXedu, titik = huruf apa saja -> \.edu
                      "Student" kutip dua BENAR, pertama kali sesudah 3 kali salah
kuis berikutnya       #43, giliran Week 3 dan Week 8
                      kosakata: 2 dari 3 soal dari kosakata CS50P Week 3 dan Week 8,
                      1 dari bacaan fase 2 (Hari 10: hash, rollback, promote, regression, revert,
                      tag, recursive, force, atomic, terminated)
wajib diulang         dari #42, di #43 dan #44, bentuk berbeda:
                      print tanpa return (None), break sejajar if, titik di regex (\.)
                      dari #41, terakhir kali di #43 (benar di #42):
                      "Student" kutip dua, echo $? sesudah perintah gagal (bukan 0),
                      export supaya bash -c kenal NEON_URL, * di dalam kutip, operand
                      generator sekali pakai dan sep/end sudah selesai jadwalnya
pemanasan berikutnya  ulangan yang belum benar:
                      arti pooler (sedikit sambungan dipakai bergantian, bisa ganti di tengah)
                      centang AC power = cuma jalan kalau laptop dicas (beda dengan run after missed)
                      xargs tanpa -r: keluar 123, set -e berhenti, tanpa "selesai"
                      materi Hari 10:
                      kenapa .tmp lalu mv (gagal = mv tidak jalan, dump bagus selamat)
                      rm -f lawan rm (tidak ada file: 0 lawan 1 = alarm palsu)
                      $? cuma angka perintah terakhir (tanpa set -e: gagal diam-diam)
                      0xC000013A artinya apa, 130 artinya apa
                      rollback: push ditahan sampai promote, yang di-promote versi perbaikan C,
                      error tetap di main (revert lewat Git)
posisi roadmap        langkah 0, pengamanan TahfidzFlow:
                      backup otomatis lengkap + diperbaiki (.tmp lalu mv, dites dua arah),
                      catatan bukti dampak SELESAI, rollback Vercel percobaan SELESAI
                      sisa langkah 0: sslmode=verify-full, bukti jalan sendiri (Kamis 06.30);
                      sesudah itu langkah 1 JavaScript
lanjut dari           Kamis 24 Des: cek backup 06.30 (jendela hitam dibiarkan):
                      ls -lh /mnt/d/backup-tahfidzflow/ ada dump 24 sekitar 570K,
                      grep 2026-12-24 /mnt/d/backup-tahfidzflow/backup.log ada mulai dan selesai,
                      Last Run Result 0x0 jam 06.30
                      lalu latihan backup dari nol, bertangga:
                      1) tulis alur dengan kata sendiri dari ingatan
                      2) cocokkan dengan ringkasan di atas pengamanan-tahfidzflow.md, tandai yang lupa
                      3) kerangka backup.sh dengan isian kosong
                      4) layar kosong di ~/latihan-backup (backup.sh asli dan /mnt/d tidak disentuh)
                      bacaan: Claude Doc "Alur backup TahfidzFlow dari nol"
                      https://claude.ai/artifact/XiGpbRkcSRv8m1hSuT22qc
                      sesudahnya sslmode=verify-full
murojaah fase 2       yang pertama Sabtu 26 Des 05.20, pilih dari daftar di fase-2/murojaah.md
                      (cocokkan sesudahnya dengan ringkasan "urutan backup dari nol")
murojaah CS50P        #15, Minggu 27 Des 05.20
```
