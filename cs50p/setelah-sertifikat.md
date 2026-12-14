# Setelah Sertifikat: menutup CS50P, menuju fase 2

Catatan hari-hari sesudah CS50P tuntas. Isinya bukan materi lecture lagi, tapi peta: di mana jejak belajar saya tersimpan, kursus apa saja yang ada sesudah ini, dan apa yang dikerjakan berikutnya di roadmap.

# Hari 1 - 14 Desember

Pagi diisi menyelesaikan PR Murojaah 13 (pengecekan spasi yang tidak pernah jalan, sudah dicatat di `murojaah.md`). Sisanya hari ini diskusi: sertifikat, akun CS50, daftar kursus, lalu mulai serius membahas roadmap.

## Sertifikatnya ternyata ada dua

Saya kira cuma satu. Ternyata:

```
CS50 Certificate    gratis, dari CS50 sendiri    SUDAH saya ambil 12 Desember
edX Verified        berbayar, dari edX           belum, sifatnya pilihan
```

Isi pelajarannya sama persis, yang berbayar cuma menambah verifikasi identitas dari edX. Punya yang berbayar juga tidak menghapus yang gratis.

Yang perlu saya ingat:

- **File sertifikatnya harus diunduh sebelum 30 Juni 2027.** Jangan cuma mengandalkan linknya.
- Tahun yang tercetak itu tahun saat sertifikat diklaim, makanya tidak ada tanggalnya, cuma tahun.
- CS50P **tidak masuk daftar ACE**, jadi tidak bisa dipakai konversi SKS. Yang masuk cuma CS50x, CS50 AI, dan CS50 Web.

Jadi buat tujuan saya (kerja remote, portofolio), yang gratis sudah cukup, apalagi ada QR code dan URL yang bisa dicek siapa pun. Yang berbayar baru masuk akal kalau ada pihak yang memintanya secara spesifik.

## Akun CS50 saya ternyata empat tempat

Saya tanya "akun CS50 saya masuknya lewat mana", supaya bisa lihat perjalanan belajar saya. Ternyata tidak ada satu halaman yang berisi semuanya. Ada empat tempat terpisah, dan semuanya masuk **lewat GitHub `azkafarhanm`**, bukan pakai password sendiri:

| Tempat | Isinya |
|---|---|
| `cs50.me/cs50p` | gradebook, daftar pset dan final project plus centang hijaunya |
| `submit.cs50.io` | riwayat setiap kali saya menjalankan `submit50`, lengkap dengan waktunya |
| `github.com/me50/azkafarhanm` | kodenya sendiri, satu branch untuk tiap soal yang pernah disubmit |
| `certificates.cs50.io` | sertifikatnya |

Tapi keempatnya cuma menyimpan **hasil**: file apa, kapan, nilainya berapa. Tidak ada yang menyimpan kenapa saya bingung di `@property` dua hari, atau kenapa `shuffle` menipu saya tiga kali.

Perjalanan belajar yang sebenarnya ada di dua tempat yang saya bangun sendiri: folder `cs50p` di repo ini, dan jurnal setoran.

## CS50 ternyata banyak kursusnya

Di `cs50.me` saya cuma muncul "CS50 Python", karena halaman itu cuma menampilkan kursus yang **pernah saya submit**, bukan semua yang tersedia. Yang ada sekarang sepuluh:

| Kelompok | Kursus |
|---|---|
| Pengantar | CS50x, CS50 Python, CS50 SQL, CS50 R, CS50 Scratch |
| Lanjutan dari CS50x | CS50 AI, CS50 Web, CS50 2D |
| Non-teknis | CS50 Cybersecurity, CS50 Business, CS50 for Lawyers |

Yang sudah ditutup: CS50 Mobile dan CS50 Technology.

Yang paling dekat dengan arah saya: **CS50 SQL, CS50 Web, CS50 AI**. Tapi catatan pentingnya, AI dan Web itu tertulis sebagai lanjutan **CS50x**, bukan lanjutan CS50P. Jadi ada urutan yang harus dipikirkan dulu, bukan langsung loncat.

## Posisi saya di roadmap

Fase 1 targetnya bulan 1 sampai 4. Kenyataannya mulai 17 September, tuntas 12 Desember, kurang dari tiga bulan. Jadi saya punya kelonggaran waktu, bukan utang.

Tapi ada dua tugas dari Fase 0 yang ternyata **belum pernah dikerjakan**, padahal dijadwalkan sebagai tugas akhir pekan selama fase 1:

```
pengamanan TahfidzFlow (backup, log error, rollback)    belum
catatan bukti dampak (jumlah guru, santri, sejak kapan)  belum
```

Ini harus duluan, karena Fase 2 menjadikan TahfidzFlow bahan belajar: menelusuri alurnya, lalu mengubah 2-3 hal dengan tangan sendiri tanpa agent. Aplikasinya sedang dipakai guru beneran. Belajar mengutak-atik aplikasi yang hidup tanpa tahu cara mengembalikannya kalau rusak itu urutannya terbalik.

Isi Fase 2 (target bulan 5-7): JavaScript, cara kerja web, Git lewat terminal, lalu TypeScript dan SQL, lalu React dan Next.js. Praktiknya di `aplikasi-apotik` dan TahfidzFlow. Tanda lulusnya satu kalimat: *bisa menelusuri satu alur TahfidzFlow dari halaman sampai database.*

## Murojaah harian dihidupkan lagi

Kuis terakhir #34 tanggal 5 Desember, sesudah itu berhenti karena semua tenaga ke final project. Sudah sembilan hari kelewat, dan menurut saya ini penting supaya ilmunya menetap, tidak hilang begitu saja.

Masalahnya lecture CS50P sudah habis, jadi isi kuisnya harus diputuskan. Pilihan saya: **dicampur**, yang baru lebih banyak, tapi yang lama tetap diulang.

```
~8 soal    materi fase 2 yang baru dipelajari
~4 soal    CS50P lama (putaran minggu lama diteruskan)
~3 soal    kosakata Inggris dari dokumentasi dan bacaan fase 2
```

Selama fase 2 belum benar-benar mulai, kuisnya masih 100% CS50P, karena belum ada materi baru untuk ditanyakan. Mulai lagi dari **#35**, lalu komposisinya bergeser sendiri begitu fase 2 jalan.

## Tiga istilah yang belum saya pahami: log error, backup, rollback

Saya terus terang belum paham sama sekali istilah ini, karena yang saya pelajari baru struktur logika kode dari CS50P.

**Log error.** Server mencatat setiap kali ada yang gagal: jam berapa, di halaman mana, pesan errornya apa. Bentuknya mirip traceback yang sudah ratusan kali saya baca di terminal, cuma tempatnya di Vercel. Gunanya: kalau ada guru bilang "nilainya nggak bisa disimpan", saya tidak perlu menebak, tinggal buka log dan baca apa yang terjadi jam segitu.

**Backup.** Salinan isi database yang disimpan terpisah. Yang diselamatkan **datanya**: nama santri, nilai hafalan, semua yang guru-guru sudah masukkan berbulan-bulan.

**Rollback.** Mengembalikan aplikasi ke versi sebelumnya. Vercel menyimpan setiap versi yang pernah di-deploy, jadi kalau versi baru rusak, tunjuk versi lama dan dia hidup lagi.

Bedanya yang paling penting, jangan sampai tertukar:

```
rollback   mengembalikan KODE    versi aplikasinya mundur, datanya tidak tersentuh
backup     mengembalikan DATA    isinya kembali, kodenya tidak tersentuh
```

Salah mengubah kode, obatnya rollback. Data guru terhapus, obatnya backup. Dua masalah beda, dua obat beda, dan yang satu tidak bisa menggantikan yang lain.

Saya sempat tanya apakah ini proses panjang, dua-tiga hari. Ternyata **cukup sekali duduk, sekitar sejam**, karena bukan pekerjaan menulis kode. Isinya membuka dua dashboard dan mencoba tombolnya sekali:

```
Neon     cek cadangan databasenya ada atau tidak, dan di mana tombol pulihkannya
Vercel   buka halaman log error, baca satu entri, supaya tahu bentuknya
Vercel   rollback percobaan ke versi sebelumnya, lalu kembalikan lagi
```

Yang ketiga paling penting. Mencobanya waktu tidak ada masalah jauh lebih baik daripada belajar caranya waktu guru-guru sedang menunggu.

## Daftar kekhawatiran saya, disortir

Saya sempat menyebut banyak hal yang menurut saya masih bolong: VS Code cuma bisa yang basic, GitHub baru paham commit, push, pull, bikin repository, belum paham cara "scroll" dan baca perkembangan orang di GitHub, sosmed baru GitHub (LinkedIn belum ada, Discord jarang dipakai), dan DevOps belum paham.

Ternyata daftar itu perlu disortir, bukan dikerjakan semua:

| Kelompok | Isinya |
|---|---|
| Memang materi berikutnya | Git dan GitHub lewat terminal, VS Code lebih dalam, cara kerja web. Ini isi fase 2 bulan 5, jadi yang saya rasa lubang sebenarnya jadwal |
| Belum waktunya | LinkedIn, ada di fase 4 bersama CV dan latihan wawancara |
| Tidak perlu | membaca feed dan mengikuti orang di GitHub. Itu kebiasaan sosial, bukan keterampilan |
| Bukan jalur saya | DevOps. Untuk AI engineer tingkat aplikasi cuma butuh secuil, dan secuil itu persis sesi sejam pengamanan TahfidzFlow |

Pegangannya aturan nomor 2 di roadmap saya sendiri: **satu jalur utama per fase, tidak menambah kursus baru sebelum yang sekarang selesai.**

## Soal belajar Linux

Mentor saya selalu menyarankan belajar Linux, karena katanya semua perusahaan pakai Linux. Faktanya memang benar: hampir semua server itu Linux, termasuk server Vercel tempat TahfidzFlow jalan, dan Codespace yang saya pakai tiap hari juga Linux.

Tapi "belajar Linux" itu ternyata dua hal yang jaraknya jauh:

```
1. fasih memakai terminal       shell, perintah, path, file, permission dasar
2. mengurus sistem Linux        distro, paket, service, jaringan, server
```

Nomor 1 wajib, dan ternyata saya tidak mulai dari nol. Tiga bulan ini saya sudah mengetik perintah Linux tiap hari tanpa menyebutnya begitu:

```
cd ../test_plates        pindah folder, dan check50 baru hijau setelahnya
touch requirements.txt   bikin file kosong untuk final project
mkdir, ls -l             waktu menemukan shirt.png 0 byte
cat                      catatan saya 15 Oktober: "cat ternyata perintah Linux"
python, pytest, git
```

Yang kurang bukan pengetahuannya tapi kedalamannya, dan itu bagian "Git lewat terminal" di fase 2 bulan 5.

Nomor 2 itu wilayah DevOps, jadi bukan jalur saya sekarang.

Satu yang perlu disaring: "semua perusahaan pakai Linux" itu benar untuk **servernya**, bukan berarti laptop saya harus diganti Linux. Banyak developer kerja dari Windows dengan WSL atau dari Mac, hasilnya tetap jalan di server Linux. Ganti sistem operasi sekarang malah bikin dua minggu habis mengurus driver.

Saya juga lupa sebenarnya terminal yang saya pakai itu Linux apa (Linux Mint atau apa). Tidak perlu menebak, ada perintahnya:

```
cat /etc/os-release
```

## Kosakata

```
log            catatan otomatis kejadian di server, termasuk error
backup         salinan data yang disimpan terpisah
rollback       mundur ke versi aplikasi sebelumnya
deploy         menaikkan versi aplikasi ke server supaya bisa dipakai
DevOps         bidang yang mengurus server, deploy, dan operasional aplikasi
distro         distribution, jenis-jenis Linux (Ubuntu, Mint, dan lain-lain)
shell          program di terminal yang membaca perintah yang saya ketik
permission     izin baca, tulis, jalankan pada file
verified       sudah diverifikasi identitasnya
WSL            Windows Subsystem for Linux, Linux yang jalan di dalam Windows
```

## Yang mau dicoba

```
cat /etc/os-release                      cari tahu terminal saya ini Linux apa
sesi pengamanan TahfidzFlow              15 Desember jam 7 pagi: Neon backup,
                                         Vercel log error, rollback percobaan
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027, simpan sendiri
catatan bukti dampak TahfidzFlow         jumlah guru, santri, sejak kapan dipakai
```
