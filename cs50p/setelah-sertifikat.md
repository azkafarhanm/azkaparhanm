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
sesi pengamanan TahfidzFlow              15 Desember jam 7 pagi: Neon backup,
                                         Vercel log error, rollback percobaan
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027, simpan sendiri
catatan bukti dampak TahfidzFlow         jumlah guru, santri, sejak kapan dipakai
```

# Hari 2 - 15 Desember

Hari ini sesi pengamanan TahfidzFlow yang dijadwalkan kemarin, mulai jam 7 pagi. Ternyata sebelum membuka dashboard saya malah berhenti lama di pertanyaan dasar: server itu sebenarnya bentuknya seperti apa. Sisanya diisi Neon: history window, branch, dan connection pooling. Vercel (log error dan rollback) belum tersentuh.

## Server itu bentuknya seperti apa

Saya sering dengar kata server tapi belum kebayang wujud nyatanya. Ternyata:

- **Server itu komputer biasa**, isinya prosesor, RAM, penyimpanan, sama dengan laptop. Bedanya bentuknya pipih supaya bisa ditumpuk di rak, dan dirancang hidup 24 jam tanpa dimatikan.
- **Tidak ada layar, keyboard, mouse.** Satu-satunya cara bicara dengannya lewat terminal dari jarak jauh. Itu sebabnya mentor saya menyuruh belajar Linux: di mesin seperti itu memang tidak ada yang bisa diklik.
- Tempatnya di **data center**, gedung berisi ratusan rak, dingin dan berisik.
- Kata server dipakai untuk dua hal: **mesinnya**, dan **program** yang melayani permintaan di dalam mesin itu.

Yang mengejutkan: saya sudah memakai server tiap hari selama tiga bulan. Codespace itu bukan di laptop saya, tapi mesin milik GitHub di salah satu rak itu. Waktu saya mengetik `cd ../test_plates`, saya menyuruh mesin asing itu pindah folder.

## Salah kira saya: Linux itu perusahaan

Saya sempat cerita panjang bahwa Linux punya data center, menyewakan server, dan dibayar per bulan. Itu salah total. **Linux itu sistem operasi**, sejenis Windows di laptop ASUS saya atau Android di HP, dan gratis.

```
gedung dan mesinnya       milik Amazon, Google, Microsoft, dan perusahaan hosting
sistem operasi di mesin   Linux, gratis
yang saya pakai           Vercel dan Neon, menyewa kapasitas dari pemilik mesin
```

Analoginya laptop saya: yang membuat ASUS, sistem operasinya Windows. ASUS tidak membuat Windows, Windows tidak punya pabrik laptop.

Kenapa server kebanyakan Linux. Saya kira cuma karena open source, ternyata alasan praktisnya lebih menentukan:

```
gratis        tidak ada lisensi per mesin, ribuan server berarti uang besar
ringan        tidak membawa tampilan grafis, tenaga habis untuk kerja
tahan lama    bisa hidup berbulan-bulan tanpa restart
ekosistem     perangkat lunak server dibuat untuk Linux lebih dulu
```

Windows tetap dipakai di server (namanya Windows Server), cuma kalah banyak.

Koreksi kedua: **Linux tidak melayani request.** Yang melayani program yang jalan di atas Linux, dan program itu kode TahfidzFlow saya sendiri. Linux cuma mengurus mesinnya (memori, file, jaringan). Jalurnya waktu guru membuka TahfidzFlow:

```
HP guru
  -> internet
  -> mesin Vercel (Linux), KODE TAHFIDZFLOW yang menjawab
  -> kalau butuh data, kode bertanya ke mesin Neon
  -> di mesin Neon, program database yang menjawab
  -> jawaban balik ke HP guru
```

Jadi nanti yang saya baca di log error Vercel itu keluhan **program saya sendiri**, bentuknya mirip traceback Python, bukan keluhan Linux.

## Terminal saya ternyata Ubuntu

PR kemarin `cat /etc/os-release` akhirnya dijalankan:

```
azka@AZKA123:~$ cat /etc/os-release
PRETTY_NAME="Ubuntu 24.04.4 LTS"
VERSION="24.04.4 LTS (Noble Numbat)"
ID=ubuntu
ID_LIKE=debian
```

Bukan Linux Mint. Ini **Ubuntu 24.04 LTS lewat WSL**, Ubuntu yang jalan di dalam Windows di laptop yang sama, makanya cuma ada terminalnya tanpa desktop Linux. LTS artinya Long Term Support, versi yang didukung pembaruan bertahun-tahun, makanya disukai server. Noble Numbat cuma nama kode versinya.

## Dashboard Neon: apa yang saya lihat

Di akun saya ada dua project: `tahfidzflow` dan `amanah-cash`. Satu project di Neon itu satu database beserta mesinnya.

| Yang tertulis | Artinya |
|---|---|
| Region AWS Asia Pacific 1 (Singapore) | data santri ada di data center Singapura, gedung dan mesinnya milik Amazon, Neon menyewa lalu menyewakan sepotong ke saya |
| Storage 43,2 MB | seluruh catatan hafalan sejak delapan bulan lalu, seukuran satu lagu MP3 |
| Compute last active an hour ago | ada guru yang memakai aplikasi sejam lalu |

## Temuan paling penting: jaring pengaman saya cuma 6 jam

Di Neon, memutar balik database namanya **instant restore**, dan jangkauannya ditentukan **history window**, yaitu berapa lama Neon menyimpan catatan perubahan.

```
Free plan     6 jam
Paid plan     1 hari
Launch        sampai 7 hari
Scale         sampai 30 hari
```

Di Settings, Postgres saya pastikan: punya saya **6 jam, sudah maksimal untuk plan gratis**. Tidak ada yang perlu diubah.

Artinya kalau guru salah menghapus data santri Jumat sore dan baru lapor Sabtu pagi, sudah lewat, tidak bisa dikembalikan. Seperti CCTV yang cuma menyimpan rekaman 6 jam lalu menimpa yang lama.

## Scale to zero dan CU

**Scale to zero 5 minutes:** kalau 5 menit tidak ada yang memakai, mesin database "tidur" supaya hemat. Itu sebabnya guru yang pertama membuka TahfidzFlow pagi-pagi kadang merasa agak lambat, mesinnya sedang dibangunkan. Di daftar branch statusnya terlihat **Idle**.

**CU (compute unit)** itu ukuran tenaga mesin. Kira-kira 1 CU setara RAM 4 GB plus prosesornya. Mesin saya bergerak dari **0,25 CU** (sekitar 1 GB RAM, lebih kecil dari HP) sampai **2 CU** (sekitar 8 GB, seperti laptop). Membesar-mengecil sendiri ini namanya **autoscaling**.

Analogi halaqah setoran:

| Keadaan | Di halaqah | Di mesin |
|---|---|---|
| Hari biasa | beberapa santri setor, cukup 1 ustadz menyimak | 0,25 CU |
| Menjelang rapor | semua guru input nilai bersamaan | membesar sampai 2 CU |
| Malam hari | halaqah ditutup | scale to zero, mesin tidur |

Terlalu kecil bikin aplikasi lambat atau gagal menyimpan (timeout). Terlalu besar bikin argonya cepat habis.

**CU-jam (CU-h)** = ukuran mesin dikali lama menyala, mirip kWh di tagihan listrik. Pemakaian saya tercatat 2,94 CU-h.

## Latihan restore di branch

Branch itu salinan database dari titik waktu tertentu, terpisah dari data asli (**production**). Konsepnya sama dengan branch di Git: cabang dari satu titik, diotak-atik bebas, cabang utama tetap aman. Neon tidak benar-benar menggandakan 43,2 MB, dia cuma mencatat bagian yang berubah setelah branch dibuat (**copy-on-write**), makanya pembuatannya beberapa detik dan hampir tidak memakan kuota.

Di form Create branch ada dua istilah dulu:

- **Schema:** struktur tabelnya, nama tabel dan kolom. Seperti buku setoran kosong yang sudah ada kolom nama, surah, ayat, nilai.
- **Data:** isinya, catatan setoran yang sudah ditulis di buku itu.

Empat pilihannya:

```
Data and schema           salinan buku persis seperti sekarang
From a past point in time salinan buku seperti keadaannya di jam tertentu  <- dipakai
Schema only               buku kosongnya saja, untuk mencoba fitur tanpa data asli
Anonymize data            disalin tapi nama santri disamarkan, kalau minta orang lain mengetes
```

Yang saya buat: nama **latihan-restore**, parent **production**, dari titik sekitar jam 08.00 pagi (masih di dalam jendela 6 jam), **auto-delete after 1 day** sebagai jaring pengaman. Branch-nya akan terhapus sendiri 16 Desember jam 09.16 walaupun saya lupa.

Dua hal lain di panel kanan:

- **LSN** (Log Sequence Number): nomor urut catatan perubahan, "titik waktu" yang saya pilih dalam bahasa mesin.
- **Reset from parent:** menimpa branch dengan keadaan production sekarang. Belum ditekan.

## Connection string

Setelah branch jadi, muncul **connection string**, alamat lengkap untuk menyambung ke database. Pemahaman saya: kalau Vercel mau menyambung ke database saya, dia butuh string ini. Itu benar.

```
postgresql://      jenis database (Postgres)
neondb_owner       nama pengguna
*********          password, sengaja disembunyikan
ep-muddy-night...  alamat mesinnya
-pooler            lewat loket antrean (connection pooling)
neondb             nama database di dalam mesin itu
sslmode=require    jalurnya wajib dienkripsi
```

Aturan keras: **jangan pernah tekan Show password lalu screenshot atau kirim ke siapa pun.** Siapa pun yang memegang string lengkap dengan password bisa membaca dan menghapus seluruh data santri.

Di Vercel, string ini disimpan sebagai **environment variable**, biasanya bernama `DATABASE_URL`: catatan rahasia yang dibaca aplikasi saat jalan, supaya password tidak tertulis di kode dan tidak ikut naik ke GitHub.

## Connection pooling, bagian paling lama hari ini

Satu sambungan ke database bukan sekadar kirim pesan. Tiap kali dibuka ada prosesnya: mengetuk pintu mesin, memeriksa nama dan password, menyepakati enkripsi, lalu database menyiapkan memori khusus untuk tamu ini. Baru sesudah itu "simpan setoran Fulan" bisa dikirim. Langkah-langkah itu makan waktu dan memori, padahal permintaannya sendiri sekejap.

Dua salah kira saya yang dikoreksi:

**1. Yang menyambung ke database itu Vercel, bukan HP guru.** HP guru cuma bicara ke Vercel.

```
HP guru -> Vercel -> (pooler) -> database
```

**2. Serverless justru TIDAK satu per satu.** Saya kira serverless artinya komputernya nyala per permintaan, jadi 15 permintaan dieksekusi satu-satu. Kebalikannya: kalau 15 guru menekan Simpan bersamaan, Vercel langsung menyalakan **15 salinan kode** yang jalan paralel. Tapi tiap salinan berdiri sendiri, tidak saling kenal, jadi masing-masing membuka sambungan baru sendiri ke database. Hasilnya 15 tamu datang ke kantor TU bersamaan.

Bandingannya server 24 jam: satu program yang terus menyala, membuka misalnya 5 sambungan **sekali di awal**, lalu 15 permintaan dilayani bergiliran lewat 5 sambungan itu. Saya sempat salah lagi di sini, saya kira jadinya "5, 5, 5 sambungan". Bukan. Sambungannya cuma dibuka sekali, 5 buah, dibiarkan terbuka sepanjang hari. **Yang bergiliran itu permintaannya, bukan sambungannya.**

```
1. pagi, program menyala      buka 5 sambungan, satu-satunya saat sambungan dibuat
2. 15 guru tekan Simpan       permintaan 1-5 langsung lewat
3. permintaan 6-15 menunggu   begitu satu sambungan selesai, dipakai berikutnya
4. selesai semua              5 sambungan tidak ditutup, siap untuk sore nanti
```

Analogi yang saya susun sendiri, dan ternyata pas: **loket tol**. Ada 5 pintu tol, di belakangnya 10 mobil. 5 mobil pertama masuk duluan, siapa yang selesai duluan pintunya langsung dipakai mobil berikutnya. Kalau serverless tanpa pooler, tiap mobil dibangunkan satu pintu tol sendiri, 10 mobil jadi 10 pintu, dan sesudah lewat pintunya dibongkar lagi.

Tambahan supaya lengkap: **lahan di gerbang tol itu terbatas, itulah tenaga mesin database.** Kalau datang 100 mobil, serverless mau membangun 100 pintu padahal lahannya tidak cukup, jadi sebagian ditolak.

**Connection pooling** itu petugas di depan gerbang: "Pintunya tetap segini, semua antre di sini." Jadi walaupun Vercel datang dengan 100 mobil sekaligus, di gerbang tetap pintu yang sama dipakai bergiliran. Dengan pooler permintaan **menunggu sebentar**, tidak ditolak. Yang berisiko ditolak itu kalau tanpa pooler.

Siapa mengerjakan apa, ini yang sempat tercampur:

```
SERVERLESS (TahfidzFlow sekarang)

 15 HP guru tekan Simpan
          |
 VERCEL: buat 15 salinan kode
          | 15 sambungan
 NEON POOLER (loket), 15 permintaan antre di sini
          | pintu terbatas
 MESIN DATABASE (0,25 CU)
```

```
SERVER 24 JAM

 15 HP guru tekan Simpan
          |
 SERVER: 1 program terus nyala, + loket sendiri
          | pintu terbatas
 MESIN DATABASE
```

| Jenis | Letak loketnya |
|---|---|
| Server 24 jam | di dalam program server itu sendiri |
| Vercel (serverless) | tidak punya loket, tiap salinan buka sambungan sendiri |
| Neon -pooler | loket di sisi database, tersedia juga di plan gratis |

Yang membuat salinan per permintaan itu **Vercel**, yang mengatur antrean pintunya **pooler milik Neon**. Kenapa 15 sambungan dari Vercel ke pooler tidak masalah? Karena pooler itu ringan, cuma menerima dan mengantrekan, tidak menyimpan atau mencari data. Yang berat dan dilindungi itu mesin database-nya.

Istilah resminya: loket di dalam program namanya **connection pool**. Yang di Neon juga connection pool, cuma letaknya di luar aplikasi, dan alatnya bernama **PgBouncer**.

Kalau suatu saat pakai server 24 jam, masih cocok dengan Neon:

- **Pakai -pooler:** tetap jalan, Neon sendiri menyarankan ini sebagai default.
- **Tanpa -pooler (direct):** juga aman, karena server 24 jam sudah punya loket sendiri.

Sambungan direct tetap dibutuhkan untuk **migration**, yaitu mengubah struktur tabel (schema). Makanya proyek Prisma atau Drizzle kadang punya dua alamat: satu pakai -pooler untuk aplikasi, satu tanpa -pooler untuk migration.

## Angka 5 itu cuma contoh

Saya kira batas pintunya memang 5, dan itu bikin khawatir walaupun gurunya cuma belasan. Ternyata itu cuma angka contoh. Angka aslinya menurut dokumentasi Neon:

```
pintu ke mesin database (max_connections)   sekitar 100 untuk mesin kecil, sampai 4.000 mesin besar
antrean di pooler                           sampai 10.000 sambungan sekaligus
```

Belasan guru masih sangat jauh dari batasnya.

## Batas plan gratis dihitung dari apa

Saya tanya bagaimana hitung-hitungannya sampai mentok batas plan free: dari jumlah pengguna, data, atau request? Jawabannya **bukan dari jumlah pengguna**, tapi dari tiga batas per project:

| Batas | Jatahnya | Posisi saya |
|---|---|---|
| Compute | 100 CU-jam per bulan | 2,94 CU-jam, sekitar 3 persen |
| Storage | 1 GB | 43,2 MB, sekitar 4 persen |
| Egress | 5 GB data keluar per bulan | kecil, input nilai biasa ringan |

Compute yang paling mungkin habis duluan. Di 0,25 CU, 100 CU-jam setara 400 jam menyala per bulan, kira-kira 13 jam sehari. Karena ada scale to zero, yang dihitung bukan banyaknya guru, tapi **berapa jam dalam sehari selalu ada yang sedang memakai**.

Hitungan terburuk: guru memakai terus jam 7 pagi sampai 5 sore tanpa jeda, 22 hari sekolah.

```
10 jam x 0,25 CU x 22 hari = 55 CU-jam     masih di bawah 100
```

Yang perlu diwaspadai **autoscaling**: kalau mesin sering membesar ke 2 CU, argonya jalan 8 kali lebih cepat, 100 CU-jam cuma cukup 50 jam.

**Egress** itu data yang dikirim database ke Vercel. Baru terasa kalau aplikasi sering menarik data besar sekaligus, misalnya mengunduh rekap seluruh santri berulang-ulang.

Kalau batasnya tercapai:

```
compute atau egress habis   database dihentikan sampai bulan depan, aplikasi mati sementara
storage penuh               tidak bisa menyimpan data baru, data lama tetap bisa dibaca
```

Untuk satu sekolah plan gratis ini aman. Cara memantaunya: cek angka Compute di Neon sebulan sekali.

## Kosakata

```
data center          gedung berisi rak-rak server
LTS                  Long Term Support, versi yang didukung bertahun-tahun
region               lokasi data center tempat data disimpan
instant restore      memutar balik database ke titik waktu tertentu
history window       berapa lama catatan perubahan disimpan, penentu jangkauan restore
scale to zero        mesin tidur kalau tidak dipakai beberapa menit
idle                 menganggur, sedang tidur
compute unit (CU)    satuan tenaga mesin database
autoscaling          mesin membesar dan mengecil sendiri sesuai keramaian
CU-hour              ukuran mesin dikali lama menyala
branch               salinan database dari titik waktu tertentu
production           database asli yang dipakai guru-guru
copy-on-write        cuma mencatat yang berubah, tidak menggandakan semuanya
schema               struktur tabel (nama tabel dan kolom)
anonymize            menyamarkan data pribadi
LSN                  Log Sequence Number, nomor urut catatan perubahan
connection string    alamat lengkap untuk menyambung ke database
environment variable catatan rahasia yang dibaca aplikasi saat jalan
serverless           kode dijalankan per permintaan, bisa banyak salinan sekaligus
connection pool      kumpulan sambungan terbuka yang dipakai bergiliran
pooler               loket yang mengantrekan sambungan
PgBouncer            nama alat pooler yang dipakai Neon
max_connections      batas jumlah sambungan ke mesin database
migration            perubahan struktur tabel
egress               data yang keluar dari database
timeout              permintaan gagal karena kelamaan menunggu
```

## Yang mau dicoba

```
buka Tables di branch latihan-restore   pastikan data santri ada, lalu hapus branch-nya
                                         (kalau lupa, terhapus sendiri 16 Desember 09.16)
Vercel log error                         buka halamannya, baca satu entri
Vercel rollback percobaan                ke versi sebelumnya, lalu kembalikan lagi
cek angka Compute Neon                   sebulan sekali
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027
catatan bukti dampak TahfidzFlow         jumlah guru, santri, sejak kapan dipakai
```

# Hari 3 - 16 Desember

Pagi pertama memakai format kuis campur (#35). Sesudah itu lanjut daftar pengamanan TahfidzFlow yang kemarin belum tersentuh: membuktikan restore di branch, membaca log error Vercel, melihat tombol rollback, lalu mulai bikin backup sungguhan pakai pg_dump. Yang terakhir ini belum berhasil, malah jadi pelajaran terminal paling banyak hari ini.

## Kuis #35 dan pemanasan

Kuis #35 isinya 15 soal: 8 soal materi Neon dan Vercel kemarin, 4 soal CS50P (giliran Week 0 dan Week 4), 3 soal kosakata. Hasilnya **14/15**, salah nomor 12, soal `shuffle` lagi.

Patokannya tetap sama: `random.shuffle(kartu)` mengacak list **aslinya di tempat** dan dirinya sendiri menyerahkan `None`.

```
hasil = random.shuffle(kartu)
print(hasil)    None
print(kartu)    sudah teracak
```

Ibaratnya musyrif yang mengacak urutan setoran langsung di daftar absen: daftarnya berubah, tapi dia tidak menyerahkan daftar baru ke siapa pun. Soal ini akan muncul lagi di dua kuis berikutnya dengan bentuk lain.

Pemanasan 4 soal, benar 3. Yang tertukar nomor 2, soal letak loket sambungan. Saya jawab loketnya ada di dalam Vercel karena Vercel itu server 24 jam. Salah, Vercel itu **serverless**:

```
server 24 jam    loket di dalam program server itu sendiri
TahfidzFlow      Vercel (serverless), loketnya di Neon (-pooler)
```

Saya buktikan sendiri: di Neon klik **Connect**, nyalakan Connection pooling, alamatnya memang mengandung kata `-pooler`. Tombol itu cuma mengubah alamat yang **ditampilkan**, tidak mengubah apa pun di aplikasi. Yang benar-benar dipakai TahfidzFlow itu isi `DATABASE_URL` di Vercel.

Satu tambahan untuk nomor 4: autoscaling dipicu oleh **banyaknya permintaan atau pekerjaan berat sekaligus**, bukan oleh data yang menumpuk. Data menumpuk itu urusan storage.

## Restore di branch terbukti

Branch `latihan-restore` yang kemarin dibuat dari jam 08.00 saya buka (Tables ternyata tersembunyi di dalam menu **Postgres database**). Tabel **Student** isinya **255 baris** data santri, lengkap. Jadi kalau suatu hari data asli rusak, cara ini memang bisa menyelamatkan.

Dari layar itu ada istilah baru, **foreign key**. Kolom `teacherId`, `classGroupId`, `academicClassId` di tabel Student bukan data santri, tapi "alamat" yang menunjuk ke baris di tabel lain: `teacherId` ke guru pengampunya, `classGroupId` ke halaqahnya. Begitulah tabel-tabel saling tersambung.

Branch-nya tidak saya hapus manual, dibiarkan terhapus sendiri jam 09.16. Membiarkannya lebih aman daripada menekan Delete dan salah pilih branch.

## Restore dan branch itu belum backup

Saya kira urusan backup sudah selesai kemarin, tinggal salin branch. Ternyata belum:

| | Isinya | Kelemahannya |
|---|---|---|
| Restore 6 jam | memutar balik database | lewat 6 jam, titik lamanya hilang |
| Branch | salinan di project Neon yang sama | kalau akun atau project Neon bermasalah, ikut hilang |
| Backup sungguhan | file di luar Neon (laptop, Google Drive), dibuat rutin | harus dibuat sendiri |

Ibarat hafalan santri: restore itu ingatan murojaah kemarin, branch itu catatan di buku yang sama, backup itu **fotokopi buku setoran yang disimpan di kantor TU**.

## Log error Vercel

Log itu buku catatan harian server: setiap permintaan dan setiap kesalahan dicatat lengkap dengan jamnya. Kalau ada guru bilang "tadi gagal simpan", tempat pertama yang dibuka halaman ini.

Yang perlu saya pegang:

- **Plan gratis (Hobby) cuma menyimpan log 1 jam terakhir.** Laporan "kemarin gagal simpan" jejaknya sudah hilang. Log harus dibuka segera, paling lambat sejam.
- **Merah (Error)** itu status 5xx, kesalahan di sisi server (kode atau database). **Kuning (Warning)** itu 4xx, biasanya kesalahan di sisi permintaan (halaman tidak ada, belum login).
- Jam di halaman log ternyata **sudah jam lokal** (09.44), tidak perlu ditambah 7 jam.

Satu-satunya entri merah ternyata bukan kesalahan, cuma **peringatan** dari library database: mode SSL `require` sekarang diperlakukan sama dengan mode paling ketat, di versi berikutnya perlakuannya berubah.

- **SSL:** gembok di jalur antara Vercel dan Neon, supaya data santri yang lewat tidak bisa diintip di tengah jalan.
- **sslmode:** tingkat ketatnya gembok itu, tertulis di ujung `DATABASE_URL`.

Saya tanya: kenapa harus diberi tahu, bukannya memang kewajibannya diperketat? Jawabannya ada dua tingkat gembok:

```
tingkat 1, enkripsi        isi paket digembok, tidak bisa diintip di jalan
tingkat 2, cek identitas   memastikan penerimanya benar-benar Neon, bukan penyamar
```

Secara standar `require` itu cuma tingkat 1. Yang dua-duanya namanya `verify-full`. Library-nya sekarang "berbaik hati" memperlakukan `require` seketat `verify-full`, tapi nanti ikut standar. Ibarat kurir yang selama ini selalu mengecek KTP penerima walau saya cuma minta "paketnya disegel", lalu bilang "mulai bulan depan aku cuma menyegel, kalau mau KTP dicek tulis di formulirnya". Jadi peringatannya justru membela keamanan saya.

Kenapa merah padahal cuma peringatan? Pesannya dicetak pakai `console.warn` oleh library-nya sendiri, dan di Vercel itu ikut ditandai Error. **Merah tidak selalu berarti ada yang rusak.**

```
console.log     cetak biasa, seperti print() di Python
console.warn    cetak sebagai peringatan
console.error   cetak sebagai kesalahan
```

Perbaikannya nanti cukup mengganti `sslmode=require` jadi `sslmode=verify-full` di `DATABASE_URL`. Tapi itu mengubah pengaturan aplikasi yang dipakai guru, jadi dikerjakan terpisah dengan hati-hati.

## Rollback: dilihat dulu, belum ditekan

Rollback itu mengembalikan aplikasi ke **versi kode** sebelumnya, dipakai kalau baru push perubahan dan ternyata bikin rusak. Tiga hal sebelum mencoba:

- **Plan gratis cuma bisa mundur satu versi**, yaitu deployment tepat sebelum yang sekarang.
- **Yang mundur cuma kodenya.** Database dan environment variable tidak ikut. Kalau yang rusak datanya, obatnya restore di Neon, bukan rollback.
- **Setelah rollback, push baru tidak otomatis tayang.** Vercel menahannya sampai saya klik **Manage** lalu mempromosikan deployment terbaru.

Karena jam sekolah, saya cuma membuka dialog **Instant Rollback** lalu **Cancel**. Tujuan mundurnya commit `ba4b549` "docs(raport)" dari 24 November, berawalan `docs` artinya cuma dokumentasi, jadi selisih dua versinya kecil dan risiko latihannya rendah. Latihan sungguhannya malam, saat tidak ada guru yang memakai:

```
1. Instant Rollback, isi alasan "latihan", Continue, Confirm
2. buka aplikasinya, pastikan masih jalan
3. Manage di kotak Production Deployment, promosikan deployment terbaru
```

## DATABASE_URL di Vercel terkunci

Di Environment Variables tidak ada ikon mata, yang ada ikon gembok. Artinya variabel itu ditandai **sensitive**: setelah disimpan, isinya tidak bisa dibuka lagi oleh siapa pun, termasuk saya. Itu pengaturan yang aman.

Temuan bagusnya: ada **DATABASE_URL** dan **DATABASE_URL_DIRECT**. Itu persis pola dua alamat yang kemarin dibahas, satu lewat pooler untuk aplikasi, satu direct untuk migration. Jadi hampir pasti TahfidzFlow sudah memakai `-pooler`.

Saya coba cari salinannya di laptop. Satu pelurusan dulu: folder proyek di laptop itu bukan server, yang menjalankan TahfidzFlow untuk guru-guru itu Vercel. Di laptop cuma ada kode sumbernya. Foldernya di drive D Windows, dan dari Ubuntu (WSL) drive Windows dibuka lewat `/mnt`:

```
C:\    /mnt/c
D:\    /mnt/d
```

Isinya cuma `.env.example`, tidak ada `.env`:

- **.env:** file berisi rahasia asli, tidak boleh naik ke GitHub, makanya didaftarkan di `.gitignore`.
- **.env.example:** contekan formatnya saja, isinya tulisan pengganti seperti `HOST`, boleh naik ke GitHub supaya orang tahu variabel apa yang perlu diisi.

Jadi rahasia aslinya cuma ada di Vercel (terkunci) dan di Neon. Kalau butuh connection string, misalnya untuk pg_dump, ambilnya dari tombol **Connect** di Neon.

## Membaca perintah terminal

Saya bingung sintaks seperti `ls -a`. Ternyata polanya sama di semua perintah:

```
perintah   opsi     sasaran
ls         -a
grep       -o       "@[^/]*"   .env*
cd                  /mnt/d
```

- **Perintah:** apa yang dikerjakan. `ls` tampilkan isi folder, `grep` cari teks, `cd` pindah folder.
- **Opsi (flag):** diawali tanda minus, mengubah cara kerjanya. `-a` = all, termasuk file tersembunyi (nama diawali titik seperti `.env`). `-o` = only, tampilkan cuma bagian yang cocok.
- **Sasaran:** dikerjakan pada apa. Tanda `*` artinya "apa saja", jadi `.env*` mencakup `.env`, `.env.local`, dan seterusnya.

Ini sama dengan argparse di CS50P. `-n 3` di `python train.py -n 3` itu flag buatan saya sendiri; `ls -a` persis begitu, cuma flag-nya buatan pembuat `ls`. Kalau lupa arti flag, tanya terminalnya: `ls --help`.

Pola grep tadi dibaca per potong:

```
@        mulai dari tanda @
[^/]     satu huruf apa saja, asal bukan /
*        boleh berulang sebanyak apa pun
```

Jadi grep mengambil teks dari `@` sampai `/` pertama, yaitu alamat servernya, dan password sebelum `@` tidak ikut terambil. Ini regex yang sama dengan Week 7.

Pesan `pagefile.sys: Permission denied` waktu `ls /mnt/d` diabaikan saja, itu file sistem Windows untuk memori cadangan yang memang dikunci.

## pg_dump: backup sungguhan

`pg_dump` itu alat yang memotret seluruh isi database jadi **satu file** di laptop, jadi tetap aman walaupun project Neon rusak atau terhapus.

Syaratnya: versi pg_dump di laptop harus **sama atau lebih baru** dari Postgres di Neon.

```
pg_dump di Ubuntu    18.6
Postgres di Neon     17      aman, laptop lebih baru
```

Saya tanya, kenapa yang ini tidak boleh lewat pooler? Alasannya sama dengan migration: pg_dump butuh **satu sambungan utuh dari awal sampai akhir**. Saat mulai, dia "membekukan pandangan" ke database (namanya **snapshot**) supaya semua tabel terpotret pada detik yang sama. Snapshot itu menempel pada satu sambungan. Pooler itu seperti teller bank: tiap urusan kecil boleh dilayani teller yang berbeda. Bagus untuk klik-klik guru, tapi kalau sambungan pg_dump ditukar di tengah jalan, potretnya campur aduk.

Pemahaman saya: kalau lewat pooler, tabel nilai bisa ambil data jam 13.05 sementara tabel lain dari jam 13.00, jadi rancu dan bisa bertabrakan. Tanpa pooler semuanya terpotret pada detik yang sama.

Kenapa bertabrakan itu bahaya, nyambung ke foreign key tadi pagi: tabel Student dipotret 13.00, jam 13.01 guru menambah santri baru dan langsung mengisi nilainya, tabel nilai dipotret 13.02. Di file backup ada nilai milik santri yang tidak ada di tabel Student. Waktu di-restore, foreign key menolaknya, dan backupnya gagal dipakai tepat ketika dibutuhkan. Aturannya: **urusan panjang lewat direct, klik-klik singkat lewat pooler.** (Dalam praktiknya pg_dump lewat pooler biasanya malah langsung error.)

Perintahnya, satu per satu:

```
read -s NEON_URL
mkdir -p /mnt/d/backup-tahfidzflow
pg_dump -Fc -v -d "$NEON_URL" -f /mnt/d/backup-tahfidzflow/tahfidzflow-2026-12-16.dump
ls -lh /mnt/d/backup-tahfidzflow
```

| Bagian | Artinya |
|---|---|
| `read` | tunggu ketikan lalu simpan ke variabel, mirip `x = input()` |
| `-s` | silent, ketikan tidak tampil dan tidak tercatat di riwayat terminal |
| `NEON_URL` | nama variabelnya, bebas saya yang menentukan |
| `mkdir -p` | buat folder; `-p` = parents, induknya ikut dibuat dan tidak error kalau sudah ada |
| `-Fc` | format custom, file dipadatkan, dibuka nanti dengan pg_restore |
| `-v` | verbose, laporkan proses baris per baris |
| `-d "$NEON_URL"` | database mana; `$` artinya ambil isi variabel, kutip supaya `&` dan `?` di dalamnya tidak diartikan terminal |
| `-f` | file tempat hasilnya disimpan |
| `ls -lh` | `-l` detail (ukuran, tanggal), `-h` ukuran dibaca manusia (2.1M); dua flag satu huruf boleh digabung |

Folder backup sengaja di **luar** folder proyek: file dump berisi data santri asli, kalau ikut ter-commit ke GitHub bisa bocor.

Ada format lain, `-Fp` (plain), isinya perintah SQL yang bisa dibaca manusia. Tapi untuk backup custom lebih disarankan: lebih kecil dan restore-nya fleksibel, bisa mengembalikan satu tabel saja.

Saya kira nama `pg_restore` itu buatan kita. Ternyata program kedua, pasangan pg_dump, dua-duanya dari tim PostgreSQL dan ikut terpasang dalam paket yang sama:

```
pg_         singkatan PostgreSQL, semua alat resminya berawalan ini (pg_dump, pg_restore, psql)
dump        tumpahkan, keluarkan isi database jadi file
restore     pulihkan, masukkan isi file kembali ke database
```

Itu **tools** (program yang dijalankan dari terminal seperti `ls`), bukan **keyword**. Keyword itu kata perintah di dalam bahasa SQL: `SELECT` ambil data, `INSERT` tambah, `DELETE` hapus. Tiap database punya alatnya sendiri (MySQL punya `mysqldump`, saudara kembarnya pg_dump), tapi keyword SQL-nya hampir sama di semua database.

## Error berantai di terminal

Belum ada dump yang berhasil hari ini. Yang ada tiga kesalahan berurutan.

**1. Relative lawan absolute path.** Saya mengetik `mkdir -p backup-tahfidzflow` tanpa `/mnt/d/` di depannya, sambil berdiri di dalam `tahfidz-tracker`. Foldernya jadi terbuat di dalam proyek.

```
relative   tanpa / di depan    dihitung dari folder tempat saya berdiri sekarang
absolute   diawali /            selalu menunjuk tempat yang sama dari mana pun
```

Lalu pg_dump gagal dua kali: `-f tahfidzflow/...` mencari subfolder yang tidak ada, dan `-f /mnt/d/backup-tahfidzflow/...` sudah benar caranya tapi foldernya belum pernah dibuat di situ. **pg_dump tidak membuat folder sendiri**, cuma membuat file di folder yang sudah ada.

Ide saya sendiri: mundur pakai `cd ..` lalu bikin foldernya di situ. Benar, cuma perlu mundur **dua kali** (dari `backup-tahfidzflow` ke `tahfidz-tracker`, lalu ke `/mnt/d`). Folder yang salah tempat dihapus pakai `rmdir`, yang aman karena cuma mau menghapus folder kosong. Sebelum `mkdir` dengan relative path, cek dulu posisi pakai `pwd` (print working directory). Untuk perintah penting seperti backup, absolute lebih aman.

**2. Variabelnya kosong.** Error berikutnya `role "azka" does not exist`. Kalau tidak diberi alamat, pg_dump mencari database Postgres **di laptop ini sendiri** (socket `/var/run/postgresql`) memakai nama user Linux saya. Di laptop tidak ada database itu. Penyebabnya, di terminal **Ctrl+V tidak menempel**, yang benar klik kanan atau Ctrl+Shift+V. Karena `read -s` tidak menampilkan apa-apa, saya tidak sadar tempelannya tidak masuk.

Cara mengecek isi variabel tanpa membuka password:

```
echo ${#NEON_URL}       panjangnya saja (# = panjang), harusnya 100 lebih
echo ${NEON_URL:0:5}    5 huruf pertama, mulai dari huruf ke-0
```

**3. Yang tersimpan perintahnya sendiri.** Panjangnya 16, dan 5 huruf pertamanya `read `. Isi variabelnya ternyata tulisan `read -s NEON_URL` itu sendiri, pas 16 huruf. Setelah Enter pada `read -s`, terminal diam menunggu tempelan. Karena layarnya kosong, kelihatan seperti belum jalan, jadi perintahnya saya ketik lagi, dan ketikan kedua itulah yang tersimpan sebagai alamat.

Cara benarnya: salin dari Neon dulu (tampilan Connection string, pooling mati, pakai tombol copy), jalankan `read -s NEON_URL`, **terminal diam itu normal**, langsung klik kanan lalu Enter. Cek panjang dan awalannya harus `postgresql://`. Variabel lama tidak perlu dihapus karena `read` menimpanya, tapi kalau mau bersih ada `unset NEON_URL`.

Sesi berhenti di sini, dump-nya belum diulang.

## Kosakata

```
argo                 penghitung biaya yang jalan selama mesin menyala (CU-jam)
foreign key          kolom yang menunjuk ke baris di tabel lain
log                  catatan harian server: tiap permintaan dan kesalahan
runtime log          log saat aplikasi sedang jalan
SSL                  gembok di jalur antara aplikasi dan database
sslmode              tingkat ketat gembok itu (require, verify-full)
verify-full          enkripsi plus cek identitas server
console.warn         perintah JavaScript untuk mencetak peringatan
rollback             mundur ke versi kode sebelumnya
promote              menjadikan deployment tertentu sebagai yang tayang
deployment           satu versi aplikasi yang sudah dipasang di Vercel
sensitive            variabel yang isinya tidak bisa dibuka lagi setelah disimpan
.env.example         contekan format variabel, tanpa rahasia asli
hidden file          file yang namanya diawali titik
wildcard (*)         tanda "apa saja" di nama file
dump                 menumpahkan isi database jadi file
snapshot             pandangan beku ke database pada satu detik
direct connection    sambungan langsung tanpa pooler
verbose              melaporkan proses baris per baris
relative path        jalur dihitung dari folder tempat berdiri
absolute path        jalur dihitung dari akar, diawali /
working directory    folder tempat saya sedang berdiri
socket               pintu sambungan ke program di komputer yang sama
role                 nama pengguna di dalam database
unset                menghapus variabel dari terminal
```

## Yang mau dicoba

```
pg_dump ulang                            isi NEON_URL dengan benar, cek panjang dan awalannya
pg_restore --list                        intip isi file dump, buktikan backupnya lengkap
backup rutin                             nanti, setelah dump pertama berhasil
Vercel rollback percobaan                malam saat tidak ada guru, lalu Manage dan promote lagi
sslmode=verify-full                      ganti di DATABASE_URL, terpisah dan hati-hati
cek angka Compute Neon                   sebulan sekali
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027
catatan bukti dampak TahfidzFlow         jumlah guru, santri, sejak kapan dipakai
```

# Hari 4 - 17 Desember

Sesi pendek. Isinya kuis #36, membahas nomor yang salah, lalu pemanasan dari materi Hari 3. pg_dump ulang sudah disiapkan langkahnya tapi belum saya jalankan, dilanjut besok.

## Kuis #36

15 soal: 8 kosakata dari Hari 3, 7 soal konsep (giliran Week 1 dan Week 5, ditambah ulangan `shuffle` dan `argv[1:]` dengan bentuk baru). Hasilnya **14/15**. `shuffle` dan `argv[1:]` kali ini benar. Yang salah nomor 13.

Soalnya: `square` masih bug, isinya `return n + n`. Lalu ada tes ini:

```
def test_str():
    with pytest.raises(TypeError):
        square("cat")
```

Saya kira hasilnya TypeError, karena "cat" itu bukan angka. Ternyata `"cat" + "cat"` sama sekali tidak error, hasilnya `catcat`:

```
python3 -c 'print("cat" + "cat")'      catcat
python3 -c 'print("cat" * "cat")'      TypeError
```

String boleh **ditambah** string (disambung), yang tidak boleh string **dikali** string. Karena bug-nya pakai `+`, TypeError yang ditunggu tes tidak pernah muncul, jadi pytest bilang:

```
FAILED  DID NOT RAISE TypeError
```

| Yang saya kira | Yang sebenarnya |
|---|---|
| "cat" bukan angka, pasti error | `+` pada string itu menyambung, tidak error |
| tes hijau kalau tidak ada error | tes hijau kalau semuanya **sesuai harapan**; di sini harapannya justru ada error |

Ibaratnya alarm kebakaran yang diuji pakai asap, tapi alarmnya diam. Tesnya gagal bukan karena ada error, tapi karena error yang diharapkan tidak berbunyi. Soal ini akan muncul lagi di dua kuis berikutnya dengan bentuk lain.

## Pemanasan materi Hari 3

Lima soal, dijawab dari ingatan. Nomor 1, 2, 5 benar, nomor 3 dan 4 baru setengah.

**1. Kenapa pg_dump lewat direct, bukan pooler?** Jawaban saya: pg_dump itu snapshot, menangkap gambaran satu detik langsung semuanya dari database. Kalau pakai pooler takutnya bertabrakan, misalnya data hafalan diambil jam sekian, lalu ada guru menambah data baru jam sekian, jadinya tidak sinkron.

Tambahannya: bahayanya bukan cuma tidak sinkron. Waktu di-restore, **foreign key menolak** nilai hafalan milik santri yang tidak ada di tabel Student. Jadi backupnya gagal dipakai tepat ketika dibutuhkan.

**2. Restore 6 jam, branch, dan backup.** Jawaban saya: restore 6 jam bisa memperbaiki kesalahan asal belum lewat 6 jam. Branch itu salinan yang cuma menulis perubahannya saja. Backup itu di luar Neon, disimpan dalam file di komputer. Branch belum dihitung backup karena kalau akun Neon-nya bermasalah, branch ikut hilang.

Istilah yang saya lupa ("read on write atau write on read") yang benar **copy-on-write**: disalin baru saat ada yang ditulis. Jadi branch tidak menyalin seluruh database, cuma mencatat perubahannya. Seperti santri yang tidak menulis ulang seluruh mushaf, cukup menandai ayat yang dikoreksi.

**3. Kenapa isi NEON_URL cuma 16 huruf?** Jawaban saya: salah input, saya copy lalu paste ke situ dan ternyata salah.

Yang lebih tepat: salahnya bukan di tempelannya. Setelah Enter pada `read -s`, terminal **diam karena sedang menunggu**. Saya kira perintahnya belum jalan, lalu mengetik `read -s NEON_URL` lagi, dan ketikan kedua itulah yang tersimpan sebagai isi variabel. Pas 16 huruf.

```
read -s NEON_URL       terminal diam, itu normal, sedang menunggu
(klik kanan, Enter)    yang ditempel masuk ke NEON_URL
```

**4. Rollback di Vercel.** Jawaban saya: yang mundur itu kodenya, bukan datanya. Lalu klik Manage, dan habis itu bisa push lagi.

Bagian pertama benar, data dan environment variable tidak ikut mundur. Tapi setelah rollback, push baru **ditahan**, tidak langsung tayang walaupun sudah di-push. Harus klik **Manage**, lalu **promote** deployment terbaru supaya versi baru tayang lagi untuk guru-guru.

**5. Loket pooler di TahfidzFlow letaknya di mana?** Jawaban saya: di dalam Neon, bukan di Vercel, karena Vercel itu serverless. Benar, dan alamatnya mengandung `-pooler`.

## pg_dump ulang: langkahnya sudah siap

Belum dijalankan, dicatat supaya besok tinggal ikuti:

```
1. Neon > Connect, matikan Connection pooling, salin pakai tombol copy
2. read -s NEON_URL       (terminal diam, langsung klik kanan, Enter)
3. echo ${#NEON_URL}      harus lebih dari 100
   echo ${NEON_URL:0:13}  harus postgresql://
   echo "$NEON_URL" | grep -o "@[^/]*"   alamat server, tidak boleh ada -pooler
4. mkdir -p /mnt/d/backup-tahfidzflow
   pg_dump -Fc -v -d "$NEON_URL" -f /mnt/d/backup-tahfidzflow/tahfidzflow-2026-12-17.dump
   ls -lh /mnt/d/backup-tahfidzflow
```

Sebelum itu ada latihan kecil supaya tidak terulang salah yang kemarin: `read -s COBA`, ketik `halo` saat terminal diam, Enter, lalu tebak dulu angka dari `echo ${#COBA}` sebelum menjalankannya.

## Kosakata

```
DID NOT RAISE        pytest menunggu error tertentu, tapi error itu tidak muncul
raise                memunculkan error dengan sengaja
copy-on-write        disalin baru saat ada yang ditulis, cuma perubahannya yang dicatat
promote              menjadikan deployment tertentu sebagai yang tayang
```

## Yang mau dicoba

```
read -s COBA                             latihan variabel, tebak dulu panjangnya
pg_dump ulang                            ikuti langkah di atas, kirim hasil cek panjang dan ls
pg_restore --list                        intip isi file dump, buktikan backupnya lengkap
backup rutin                             nanti, setelah dump pertama berhasil
Vercel rollback percobaan                malam saat tidak ada guru, lalu Manage dan promote lagi
sslmode=verify-full                      ganti di DATABASE_URL, terpisah dan hati-hati
cek angka Compute Neon                   sebulan sekali
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027
catatan bukti dampak TahfidzFlow         jumlah guru, santri, sejak kapan dipakai
```
