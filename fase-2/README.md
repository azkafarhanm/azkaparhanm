# Fase 2

CS50P tamat 12 Desember 2026 (arsipnya di folder [`cs50p`](../cs50p)). Folder ini berisi catatan fase 2 roadmap saya.

Jembatan dari CS50P ke sini ada di [`cs50p/setelah-sertifikat.md`](../cs50p/setelah-sertifikat.md), Hari 1 sampai 4. Catatan di folder ini meneruskan hitungannya mulai Hari 5.

## Roadmap fase 2

Target bulan 5 sampai 7. Praktiknya di `aplikasi-apotik` dan TahfidzFlow.

```
0. pengamanan TahfidzFlow    backup, log error, rollback, sslmode     SELESAI 24 Des 2026
   catatan bukti dampak      jumlah guru, santri, sejak kapan dipakai SELESAI 23 Des 2026
1. JavaScript dan cara kerja web                                     SEDANG JALAN mulai 25 Des 2026
2. Git lewat terminal
3. TypeScript dan SQL
4. React dan Next.js
```

Tanda lulusnya satu kalimat: *bisa menelusuri satu alur TahfidzFlow dari halaman sampai database.*

Pegangannya: satu jalur utama per fase, tidak menambah kursus baru sebelum yang sekarang selesai.

## Cara belajar JavaScript

Disepakati 25 Des 2026, berlaku untuk langkah 1 roadmap.

```
jalur utama          javascript.info Part 1: bagian 2 Fundamentals (termasuk ?? dan arrow function),
                     4 Objects, 5 Data types, 10 Error handling, 11 Promises async/await, 13 Modules
cara kerja web       satu artikel MDN "How the web works" (usulan: dibaca sesudah bagian 2, sebelum bagian 4)
tempat praktik       node di Ubuntu, folder ~/belajar-js
freeCodeCamp         ditunda, diambil nanti kalau butuh sertifikat
```

Aturannya:

1. **Saat buntu:** Claude seperti Duck, cuma memberi petunjuk bertahap (pertanyaan pancingan, lalu nama konsep atau bagian bab, lalu contoh kecil yang berbeda dari soalnya), tanpa kode jawaban.
2. **Lama mencoba sendiri:** istilah yang tidak dipahami, cari 5 menit di MDN lalu boleh tanya. Maksud soal boleh langsung didiskusikan. Sintaks atau error, 30 menit sendiri dulu. Alur yang buntu, tulis langkahnya sebagai komentar, lalu bawa sesudah 30 menit.
3. **Tombol "solution":** baru dibuka sesudah kode saya sendiri jalan di node, untuk membandingkan. Kalau terpaksa dibuka karena buntu, soal itu dikerjakan ulang dari layar kosong besoknya.
4. **Komentar sebelum kode:** tidak wajib. Tulis komentar dulu kalau ragu lebih dari semenit dua menit, atau soalnya lebih dari 3 langkah. Wajib cuma kalau buntu dan dibawa ke Claude. Patokannya: sesudah kodenya jalan, saya harus bisa menjelaskan setiap barisnya.
5. **Copilot di ~/belajar-js:** dimatikan, seperti saat murojaah. Autocomplete bawaan VS Code tetap boleh.
6. **Sesudah latihan:** kode yang sudah jalan dikirim ke Claude untuk dibahas, dan bagian yang keliru masuk ke kuis berikutnya.
7. **Urutan satu sesi:** kuis, kuis kosakata, pemanasan, baca satu subbab, ketik ulang contohnya di node tanpa copy paste, kerjakan latihannya, cari konsep yang sama di kode TahfidzFlow (cukup dibaca), lalu tutup sesi. Untuk langkah TahfidzFlow, Claude yang memilihkan satu file kecil dengan baris persisnya (5 sampai 15 baris), tugas saya menjawab baris mana yang memakai konsep hari ini dan apa yang dikerjakannya. Kalau tidak ada contohnya (misalnya alert), langkah ini dilewati.
8. **Target per sesi:** hari biasa 2 subbab beserta semua latihannya, hari padat minimal 1 subbab. Kalau target terlampaui, saya yang lapor.
9. **Latihan yang dikerjakan:** semuanya.
10. **Mencatat bantuan:** satu baris per latihan yang memakai petunjuk atau tombol solution, misalnya "2.3 no.2: petunjuk tingkat 2". Latihan itu diulang besok dan masuk kuis.
11. **Kata Inggris baru:** dicatat di [`kosakata.md`](kosakata.md) beserta arti dan contoh kalimat dari tempat ditemukan, lalu diulang lewat kuis kosakata dengan pengulangan berjarak (aturan di bawah).
12. **Tempat aturan ini:** bagian ini, dibaca buka-sesi tiap pagi.

### Kuis kosakata (pengulangan berjarak)

Disepakati 25 Des 2026, mulai 26 Des. Kuis utama tidak berisi soal kosakata lagi.

```
jadwal ulang     besok, lalu 3 hari, 7 hari, 14 hari
salah            kembali ke "besok"
benar di 14 hari dianggap hafal, jarang muncul (sekitar sebulan sekali)
kuisnya          pilihan ganda, sekitar 10 soal (kira-kira 5 menit), sesudah kuis utama
arah soal        campur: arti dari kata Inggris, dan memilih kata yang pas di kalimat
yang diambil     kata yang jatuh tempo hari ini atau sudah lewat, paling lama duluan;
                 lebih dari 10 pindah ke besok, kurang dari 10 kuisnya lebih pendek
```

Daftar kata dan jadwalnya ada di [`kosakata.md`](kosakata.md), diperbarui saat tutup sesi.

## Isi folder

```
pengamanan-tahfidzflow.md    backup, restore, log error, rollback, sslmode
javascript.md                langkah 1: JavaScript dan cara kerja web (mulai Hari 12)
murojaah.md                  murojaah fase 2, tiap Sabtu 05.20
kosakata.md                  kata Inggris baru dan jadwal ulangnya
```

Satu file per topik, isinya dibagi per Hari. File baru menyusul sesuai urutan roadmap.

## Murojaah mingguan

```
Sabtu 05.20    murojaah fase 2, satu prosedur dari layar kosong    fase-2/murojaah.md
Minggu 05.20   murojaah CS50P, satu soal lama dari layar kosong    cs50p/murojaah.md
```

Keduanya tanpa catatan, tanpa AI, Copilot dimatikan, dokumentasi boleh dibuka. Yang harian (sesudah kuis) namanya pemanasan, bukan murojaah.

## Kuis harian

Sekitar 14 soal, pilihan ganda:

```
~10 soal   materi fase 2 yang baru dipelajari
~4 soal    CS50P lama, dua minggu yang sedang gilirannya
```

Kosakata tidak lagi masuk kuis ini. Mulai 26 Des ada kuis kosakata terpisah sesudahnya (lihat Cara belajar JavaScript).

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

Diperbarui setiap tutup sesi. Terakhir: 26 Desember 2026, sesudah Hari 13.

```
kuis terakhir         #45, 12/16, salah nomor:
                      2  type hints: def dobel(n: str), dobel(4) -> 8 (n: str cuma catatan,
                         tidak dicek; ini salah kedua kali sesudah #44 no.15)
                      6  echo $"TANGGAL" -> keluar tulisan TANGGAL ($ menempel ke kutip,
                         bukan ke nama). Yang benar "$TANGGAL"
                      11 >> membuat file log SENDIRI kalau belum ada; yang tidak dibuat
                         otomatis cuma foldernya (makanya mkdir -p)
                      14 Week 0: print("a", "b", sep="-", end="!"); print("c") -> a-b!c
                      ulangan BENAR: break (ulangan pertama dari #44), isnumeric "-5" (SELESAI)
                      benar juga: kutip satu date, bintang di dalam kutip, --, pooler Vercel,
                      deployment menyalin variabel, run after missed, verify-full, README
                      profil, pytest.raises
kuis berikutnya       #46, giliran Week 1 dan Week 6
                      komposisi: ~10 fase 2 + ~4 CS50P, tanpa kosakata
kuis kosakata         Minggu 27 Des, sesudah kuis utama. Jatuh tempo 27 Des ada 12 kata
                      (off by one dan workspace dulu), jadi 2 yang paling akhir pindah ke 28 Des.
                      Hasil 26 Des: 9/10, off by one salah (kembali ke besok)
wajib diulang         dari #45, di #46 dan #47, bentuk berbeda:
                      type hints cuma catatan (salah dua kali, beri bentuk baru)
                      $"VAR" lawan "$VAR"
                      >> membuat file sendiri, folder tidak
                      sep dan end di print (Week 0)
                      dari #44, terakhir kali di #46:
                      break sejajar if lawan break di dalam if
                      permintaan Azka, di SETIAP kuis/pemanasan/latihan sampai nempel:
                      kutip dua (hidup: $VAR, $(cmd)) lawan kutip satu (beku: date '+%Y ...')
                      lawan tanpa kutip (pola *-pooler*, tahfidzflow-*.dump)
                      "$FILE" bukan $"FILE"; $(date +%Y-%m-%d) bukan $("date ...")
                      arti flag: set -e -u, pg_dump -Fc -d -f, ls -lh, ls -1r, tail -n +8,
                      xargs -r, rm -v, rm -f, --, mkdir -p
                      2>&1 bukan 2&>1 (exec: 2: not found, exit 127)
pemanasan berikutnya  materi Hari 13:
                      repo publik membuka SELURUH riwayat: git show HEAD~1:.env (HEAD, ~1),
                      kenapa password harus diganti, bukan cuma filenya dihapus
                      VS Code "dua alam": jendela di Windows (D:\...) lawan di WSL (~/...),
                      cara masuk WSL (code . dari Ubuntu, atau tombol >< Connect to WSL),
                      kenapa JavaScript di WSL (node cuma ada di WSL), extension dipasang terpisah
                      workspace dan file .code-workspace
                      kenapa D:\backup-tahfidzflow tidak boleh dipindah (backup.sh 06.30)
                      ulangan yang masih keliru 26 Des:
                      xargs tanpa -r: missing operand -> 123 -> set -e -> dump JADI tapi tanpa
                      "selesai"; -r membuat rm TIDAK jalan saat kosong, skripnya yang lanjut
                      environment-specific = khusus satu tempat jalan (bukan "sesedikit mungkin")
                      belum sempat ditanya: ls -lh "$FOLDER"/tahfidzflow-*.dump, guna rm -f di
                      .tmp sisa
posisi roadmap        langkah 1 JavaScript dan cara kerja web SEDANG JALAN (mulai 25 Des):
                      javascript.info Part 1, aturan di bagian Cara belajar JavaScript
lanjut dari           buat dan buka ~/belajar-js di alam WSL (mkdir -p, cd, code .; pojok kiri
                      bawah WSL: Ubuntu), file JS lama ada di D:\dev\latihan\js-parkir.
                      Lalu bab 2.1 sampai 2.4 (Hello world, Code structure, "use strict",
                      Variables) beserta latihannya, BELUM dibaca. Percobaan variabel.js belum
                      dijalankan (tebak dulu; isinya di javascript.md Hari 12 dan 13).
                      Lalu cari const di web/src/lib/database-url.ts baris 2
murojaah fase 2       26 Des 05.20: tidak ada laporan di sesi, belum tercatat. Tanyakan dulu
                      apakah sudah dikerjakan; kalau belum, Sabtu 2 Jan 05.20: backup.sh dari
                      layar kosong di ~/latihan-backup, lalu diff dengan ~/scripts/backup.sh
murojaah CS50P        #15, Minggu 27 Des 05.20
```
