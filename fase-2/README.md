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

Diperbarui setiap tutup sesi. Terakhir: 20 Desember 2026, sesudah Hari 7.

```
kuis terakhir         #39, 9/15, salah nomor:
                      1  pg_restore --list tidak menyambung ke database (salah tiga kali berturut-turut,
                         sudah dibuktikan dengan WiFi mati)
                      2  ${x##*/} lawan ${x%/*} (salah dua kali, sudah dicoba di terminal)
                      4  bash baru tidak membawa variabel terminal, makanya backup.sh pakai source
                      10 __name__ di file yang di-import = nama filenya ("sayings")
                      11 generator sekali pakai ([0, 1, 2] lalu [])
                      14 lulled into a false sense of security
kuis berikutnya       #40, giliran Week 0 dan Week 5
                      kosakata: 2 dari 3 soal dari kosakata CS50P Week 0 dan Week 5,
                      1 dari bacaan fase 2
wajib diulang         pg_restore --list                   di #40 dan #41, bentuk berbeda
                      ${x##*/} lawan ${x%/*}              di #40 dan #41
                      source / bash baru dan variabel     di #40 dan #41
                      __name__ saat di-import             di #40 dan #41
                      generator sekali pakai              di #40 dan #41
                      lulled into a false sense of ...    di #40 dan #41
                      kutip dua di nama tabel SQL         sekali lagi di #40 (benar di #39)
pemanasan berikutnya  materi Hari 7:
                      kutip dua lawan kutip satu di bash -c (X=luar, siapa yang mengisi $X)
                      export: gunanya, kenapa NEON_URL sengaja tidak di-export
                      set -u: u = unset, nounset, kenapa muncul unbound variable
                      ##*/ lawan %/* (yang mana menyisakan nama file)
                      ulangan yang masih keliru di pemanasan Hari 6:
                      -rwxrwxrwx di /mnt/d (chmod tidak berlaku di drive Windows, rwx = baca tulis jalankan)
                      arti --no-privileges (keliru tiga kali: GRANT tidak disalin, bukan hak admin)
                      titik koma ; di SQL
                      kutip satu membungkus $LATIHAN_URL -> psql tanpa alamat -> role "azka"
posisi roadmap        langkah 0, pengamanan TahfidzFlow:
                      backup otomatis: file rahasia selesai (source 145),
                      backup.sh versi pertama jalan (dump bertanggal otomatis, 570K)
lanjut dari           dua tes bash -c pengaman -pooler (tebak dulu kena / aman, langkahnya di
                      fase-2/pengamanan-tahfidzflow.md Hari 7), lalu pasang blok if di bawah source
                      dan echo $? harus 0, lalu hapus dump lama, lalu Task Scheduler
murojaah fase 2       yang pertama Sabtu 26 Des 05.20, pilih dari daftar di fase-2/murojaah.md
murojaah CS50P        #14 selesai Minggu 20 Des, berikutnya #15, Minggu 27 Des 05.20
```
