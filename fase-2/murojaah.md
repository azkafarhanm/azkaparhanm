# Murojaah Fase 2

Mengulang satu prosedur fase 2 dari layar kosong, supaya saya bukan cuma paham waktu dibimbing, tapi bisa menjalankannya sendiri.

Murojaah CS50P yang lama tetap jalan tiap Minggu di [`cs50p/murojaah.md`](../cs50p/murojaah.md), supaya kode Python-nya tidak hilang.

## Aturan

```
jadwal        setiap Sabtu jam 05.20
tanpa         catatan, AI, Copilot
boleh         membuka dokumentasi resmi
aman          hanya prosedur yang cuma membaca data, atau dikerjakan di branch latihan
              data TahfidzFlow yang sedang dipakai guru tidak disentuh
ukurannya     hasil yang bisa dicek sendiri, misalnya file dump ada dan daftar tabelnya lengkap
```

Begitu masuk JavaScript nanti, bentuknya kembali seperti murojaah CS50P: menulis program kecil dari layar kosong.

## Prosedur yang siap dimurojaah

Hanya yang sudah pernah berhasil saya jalankan. Daftarnya bertambah setiap ada prosedur yang berhasil pertama kali.

```
restore ke branch latihan di Neon    berhasil Hari 3, 16 Desember (tabel Student 255 baris)
pg_dump                              berhasil Hari 5, 18 Desember (file 570K, semua tabel)
pg_restore --list                    berhasil Hari 5, 18 Desember (264 entri, 28 tabel + isinya)
restore dump ke database percobaan   berhasil Hari 5, 18 Desember (branch latihan, database
                                     restore_test, Student 255 sama dengan production)
backup.sh versi pertama              berhasil Hari 6, 19 Desember (dump bertanggal otomatis
                                     tahfidzflow-2026-12-19.dump, 570K)
pengaman -pooler di backup.sh        berhasil Hari 8, 21 Desember (alamat asli: dump 570K, $? 0;
                                     alamat contoh pooler: berhenti, $? 1)
daftar dump lama (tanpa hapus)       berhasil Hari 8, 21 Desember (ls -1r | tail -n +8 kosong,
                                     tail -n +2 tampil 19 dan 18)
backup.sh dari PowerShell            berhasil Hari 8, 21 Desember (wsl.exe -d Ubuntu-24.04 --
                                     bash /home/azka/scripts/backup.sh, dump 570K)
task Backup TahfidzFlow              berhasil Hari 9, 22 Desember (Create Task Daily 06:30,
                                     Run manual, Last Run Result 0x0, dump 570K jam 07:04)
log di backup.sh                     berhasil Hari 9, 22 Desember (exec >> "$LOG" 2>&1, mulai dan
                                     selesai; WiFi mati: $? 1, error tercatat, tanpa selesai)
membaca log dengan grep              berhasil Hari 9, 22 Desember (grep selesai, -c mulai 4,
                                     -i error, -v mulai)
backup.sh dengan .tmp lalu mv        berhasil Hari 10, 23 Desember (manual 570K; WiFi mati: $? 1,
                                     dump 23 tetap 570K, .tmp kosong tertinggal; WiFi nyala: .tmp
                                     tersapu rm -f)
rollback Vercel lalu promote         berhasil Hari 10, 23 Desember (Instant Rollback 5315866 ke
                                     91ad5a8, lalu Promote 5315866 lagi). Cek dulu isi perbedaannya,
                                     dan cuma saat tidak ada guru yang memakai
backup otomatis jalan sendiri        berhasil Hari 11, 24 Desember (06.30, jendela hitam dibiarkan:
                                     dump 570K, mulai 06:30:09 selesai 06:30:17, 0x0)
backup.sh dari layar kosong          berhasil Hari 11, 24 Desember (~/latihan-backup, LOG dan FOLDER
                                     di situ: dump 570K, $? 0, log bersih; diff dengan aslinya,
                                     yang terlupa cuma rm -f .tmp sisa)
diff dua skrip                       berhasil Hari 11, 24 Desember (< file pertama, > file kedua,
                                     kosong = sama persis)
sslmode=verify-full di Vercel        berhasil Hari 11, 24 Desember (alamat pooled baru dari Neon,
                                     Edit DATABASE_URL, Redeploy, Runtime Logs production kosong).
                                     Mengubah production: cuma saat tidak ada guru, rollback siap
```

Satu yang tidak boleh dimurojaah sembarangan: restore **selalu** ke database percobaan di branch latihan, tidak pernah ke database production.

## Daftar murojaah

Belum ada. Sabtu 19 Desember terlewat (kuis dikerjakan duluan, lalu langsung pemanasan). Yang pertama jadi Sabtu 26 Desember 05.20.
