# Fase 2

CS50P tamat 12 Desember 2026 (arsipnya di folder [`cs50p`](../cs50p)). Folder ini berisi catatan fase 2 roadmap saya.

Jembatan dari CS50P ke sini ada di [`cs50p/setelah-sertifikat.md`](../cs50p/setelah-sertifikat.md), Hari 1 sampai 4. Catatan di folder ini meneruskan hitungannya mulai Hari 5.

## Roadmap fase 2

Target bulan 5 sampai 7. Praktiknya di `aplikasi-apotik` dan TahfidzFlow.

```
0. pengamanan TahfidzFlow    backup, log error, rollback, sslmode     SELESAI 24 Des 2026
   catatan bukti dampak      jumlah guru, santri, sejak kapan dipakai SELESAI 23 Des 2026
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

Diperbarui setiap tutup sesi. Terakhir: 24 Desember 2026, sesudah Hari 11.

```
kuis terakhir         #43, 17/18, salah nomor:
                      14 "-5".isnumeric() False -> "bukan angka", padahal int("-5") bisa
                         (isnumeric juga False untuk " 5 ", int(" 5 ") tetap 5)
                      ulangan #42 semua BENAR: print tanpa return (pertama kali), break di dalam if,
                      titik di regex. Ulangan #41 semua benar, jadwalnya selesai
kuis berikutnya       #44, giliran Week 4 dan Week 9
                      kosakata: 2 dari kosakata CS50P Week 4 dan Week 9,
                      1 dari Hari 11 (diff, pipeline, redeploy, preview, snapshot, certificate,
                      man-in-the-middle, Function Invocations lawan Runtime Logs, suspend, abort)
wajib diulang         dari #43, di #44 dan #45, bentuk berbeda:
                      isnumeric dengan "-5" dan " 5 " (lawan int)
                      dari #42, terakhir kali di #44:
                      print tanpa return (None), break di dalam if, titik di regex (\.)
                      permintaan Azka, di SETIAP kuis/pemanasan/latihan sampai nempel:
                      kutip dua (hidup: $VAR, $(cmd)) lawan kutip satu (beku: date '+%Y ...')
                      lawan tanpa kutip (pola *-pooler*, tahfidzflow-*.dump)
                      "$FILE" bukan $"FILE"; $(date +%Y-%m-%d) bukan $("date ...")
                      arti flag: set -e -u, pg_dump -Fc -d -f, ls -lh, ls -1r, tail -n +8,
                      xargs -r, rm -v, rm -f, --, mkdir -p
                      2>&1 bukan 2&>1 (exec: 2: not found, exit 127)
pemanasan berikutnya  materi Hari 11:
                      angka pipeline = perintah terakhir (ls error tersembunyi di balik xargs,
                      set -e tidak berhenti, jadi log harus dibaca)
                      echo $? cuma angka perintah tepat sebelumnya
                      >> membuat file log sendiri, yang wajib ada cuma foldernya
                      tujuan verify-full (enkripsi + cek sertifikat, man-in-the-middle)
                      kenapa DATABASE_URL harus pooler tapi pg_dump harus direct
                      preview lawan production: variabel disalin saat deployment dibuat
                      ulangan pemanasan pagi yang masih setengah:
                      pooler: sambungan bisa BERGANTI di tengah, potret pg_dump menempel ke satu
                      run after missed = TERLEWAT (laptop mati/sleep), bukan gagal
                      xargs tanpa -r: missing operand -> 123 -> set -e berhenti -> tanpa "selesai"
posisi roadmap        langkah 0 SELESAI (backup otomatis terbukti 24 Des 06.30, bukti dampak,
                      rollback Vercel, sslmode=verify-full di production)
                      berikutnya langkah 1, JavaScript dan cara kerja web
lanjut dari           Jumat 25 Des: sesudah kuis #44 dan pemanasan, DISKUSI ROADMAP langkah 1
                      (JavaScript): apa yang dipelajari, dari mana, praktiknya di mana
                      catatan: pakai link production TahfidzFlow, bukan link preview 17 Des
                      (preview masih alamat lama dan tersambung ke database asli)
murojaah fase 2       yang pertama Sabtu 26 Des 05.20. Calon: backup.sh dari layar kosong di
                      ~/latihan-backup, lalu diff dengan ~/scripts/backup.sh
                      (hari ini yang terlupa cuma rm -f .tmp sisa)
murojaah CS50P        #15, Minggu 27 Des 05.20
```
