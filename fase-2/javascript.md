# JavaScript dan cara kerja web

Langkah 1 roadmap fase 2. Jalur utamanya [javascript.info](https://javascript.info/) Part 1 (bab terpilih) ditambah satu artikel MDN soal cara kerja web. Praktiknya pakai node di Ubuntu (folder `~/belajar-js`), lalu konsep yang sama saya cari di kode TahfidzFlow, cukup dibaca.

Aturan belajarnya ada di [`README.md`](README.md), bagian **Cara belajar JavaScript**.

# Hari 12 - 25 Desember (Jumat)

Sekitar 3 jam. Pagi kuis #44 dan pemanasan, yang isinya masih materi backup Hari 11. Sesudah itu memilih sumber belajar langkah 1, lalu menyepakati 12 aturan belajar JavaScript, dan mulai membaca pengantar javascript.info. Siang sampai sore dipakai merapikan GitHub. Malam menyepakati kuis kosakata yang dipisah dari kuis utama.

## Kuis #44

18 soal: ulangan dari #42 dan #43, materi Hari 11, CS50P Week 4 dan Week 9, 3 kosakata. Hasilnya **16/18**.

Ulangan yang **benar**: isnumeric dengan `" 15 "`, print tanpa return (jadwalnya selesai), titik di regex (selesai). Semua soal kutip, `$`, `$( )`, `2>&1`, `tail -n +8`, `set -u`, dan diff juga benar. Kosakata 3 soal benar semua.

```
nomor 3     break sejajar dengan if di dalam for     SALAH (padahal ini kesempatan terakhir)
nomor 15    type hints                               SALAH
```

**Nomor 3.** Kodenya:

```
for nama in ["Ali", "Budi", "Caca"]:
    if nama == "Budi":
        print("ketemu")
    break
```

`break` yang sejajar dengan `if` itu bukan bagian dari if, jadi dibaca di **setiap** putaran. Putaran pertama Ali, if-nya salah, lalu break langsung menghentikan loop. Hasilnya tidak ada yang tercetak sama sekali. Saya buktikan dengan versi yang ada `print("cek", nama)` di atasnya:

```
cek Ali        (cuma satu baris, loop berhenti di putaran pertama)
```

Kalau break dimasukkan ke dalam if (sejajar dengan `print("ketemu")`), baru loop jalan sampai Budi lalu berhenti. Ibaratnya santri yang setoran: break di dalam if itu "berhenti kalau sudah sampai ayat yang dicari", break sejajar if itu "berhenti sesudah ayat pertama, apa pun ayatnya".

**Nomor 15.** `def dobel(n: int)` lalu `dobel("3")`. Saya kira Python menolak karena bukan int. Ternyata `n: int` cuma catatan, Python **tidak mengeceknya** waktu program jalan. String dikali 2 artinya diulang:

```
python3 -c 'print("3" * 2, 3 * 2)'
33 6
```

Yang bisa menangkap kesalahan seperti ini mypy, bukan Python-nya sendiri.

## Pemanasan (materi Hari 11)

```
1. pipeline dan set -e           setengah
2. pooler lawan direct           setengah (sisi pg_dump BENAR, ulangan Hari 11 selesai)
3. preview 17 Des                hampir benar
4. xargs tanpa -r dan rm -f      belum
5. ls semua dump di $FOLDER      salah
```

**Nomor 1.** Saya bilang "yang dilihat yang sebelumnya". Yang benar kebalikannya: angka sebuah pipeline itu angka perintah **terakhir** (xargs), jadi error ls yang di depan justru tersembunyi. Akibatnya yang belum saya sebut: angka 0 belum tentu aman, jadi log tetap harus dibaca.

**Nomor 2.** Sisi pg_dump sudah benar: lewat pooler sambungannya bisa berganti di tengah jalan, padahal pg_dump butuh satu sambungan utuh. Sisi DATABASE_URL belum saya sebut: di Vercel, setiap guru membuka halaman, banyak server kecil menyala dan masing-masing membuka sambungan sendiri. Tanpa pooler, jumlahnya cepat melewati batas Neon.

**Nomor 3.** "Menyimpan alamat lama" sudah benar. Kata kuncinya yang kurang: variabel disalin **saat deployment dibuat**. Mengganti variabel tidak mengubah deployment yang sudah ada, makanya perlu redeploy. Dan link preview itu tetap tersambung ke database asli.

**Nomor 4.** Rantainya saya lupa:

```
tanpa -r, dump belum lebih dari 7
xargs tetap menjalankan rm tanpa nama file
-> rm: missing operand
-> xargs keluar 123
-> set -e menghentikan skrip
-> "selesai" tidak tercatat, padahal dump-nya jadi
```

`-r` itu `--no-run-if-empty`. `-f` di `rm` membuat rm tidak protes kalau tidak ada .tmp sisa, jadi tidak ada alarm palsu.

**Nomor 5.** Saya tulis `ls -lh "$FILE"`, itu cuma dump hari ini. Yang benar: variabel di dalam kutip, bintang di luar.

```
ls -lh "$FOLDER"/tahfidzflow-*.dump
```

Percobaannya saya jalankan sendiri, semua hasilnya sesuai pembahasan:

```
printf '' | xargs rm -v --; echo $?                    123
printf '' | xargs -r rm -v --; echo $?                 0
rm /tmp/tidak-ada.tmp; echo $?                         1
rm -f /tmp/tidak-ada.tmp; echo $?                      0
ls -lh "$FOLDER/tahfidzflow-*.dump"; echo $?           2   (bintang di dalam kutip jadi huruf biasa)
ls -lh "$FOLDER"/tahfidzflow-*.dump; echo $?           0
```

Bonus: dump 25 Des jam 06:30 ada, 570K. Backup otomatis jalan sendiri lagi. Baru ada 6 dump (18, 19, 21, 23, 24, 25), jadi belum ada yang dihapus.

## Memilih sumber belajar langkah 1

Sebelum memilih, yang paling sering muncul di kode TahfidzFlow dihitung dulu (396 file di `web/src`), supaya yang saya pelajari memang yang nanti saya baca:

```
=>  (arrow function)        1956
import / export             1861 / 941
await / async               1106 / 530
??  dan  ?.                 630 / 429
.map  .filter               435 / 146
... (spread)                348
new Date                    237
const { } (destructuring)   130
try { } catch               68
```

Pilihannya dua:

```
javascript.info Part 1      teks dan tugas kecil, gratis, tanpa video, tanpa sertifikat
freeCodeCamp JavaScript     interaktif, ada kuis dan proyek, tanpa video
```

Saya sempat tanya sertifikatnya. Ternyata halaman freeCodeCamp javascript-v9 sekarang menulis kursus itu **tidak punya ujian dan sertifikat lagi**. Menurut pengumuman freeCodeCamp 22 Des 2026, materi JavaScript digabung ke kursus "Web Design with HTML, CSS, and JavaScript", dan ujiannya satu untuk ketiganya, paling banyak sekali tiap 30 hari. Jadi kalau cuma belajar JavaScript, ujian itu susah lulus.

Keputusan saya: **sertifikat tidak wajib, yang penting sejalan dengan roadmap.** Jalur utamanya javascript.info Part 1, karena bab-babnya pas dengan daftar di atas:

```
bagian 2    Fundamentals (18 bab, sudah termasuk ?? dan arrow function)
bagian 4    Objects
bagian 5    Data types (array methods, Date, JSON)
bagian 10   Error handling
bagian 11   Promises, async/await
bagian 13   Modules (import/export)
```

Ditambah satu artikel MDN "How the web works" untuk sisi web. freeCodeCamp ditunda sampai nanti kalau butuh sertifikat. Node di Ubuntu saya sudah ada: `node --version` keluar `v24.18.0`.

## JavaScript jalan di dua tempat

Hal penting sebelum mulai: JavaScript jalan di **browser** (halaman yang dilihat guru) dan di **server** lewat node (bagian yang mengambil data dari Neon). TahfidzFlow memakai dua-duanya.

```
browser     punya alert, prompt (F12 lalu tab Console)
node        tidak punya alert dan prompt, dipakai di ~/belajar-js
```

Waktu membaca pengantar javascript.info saya ketemu kalimat "a minimum of environment-specific notes". *Environment* di situ maksudnya tempat JavaScript dijalankan tadi, browser atau node. Jadi tutorialnya fokus ke JavaScript yang jalan di mana saja, dan hal yang khusus satu tempat dibuat sesedikit mungkin.

## Aturan belajar JavaScript

Di CS50P ada Duck yang tidak langsung memberi jawaban, cuma memancing dengan pertanyaan. Di javascript.info tidak ada Duck, dan jawaban tiap latihan bisa dibuka sekali klik "solution". Jadi aturannya disepakati dulu. Lengkapnya 12 nomor di README, intinya:

```
saat buntu          Claude jadi Duck: petunjuk bertahap, tanpa kode jawaban
lama mencoba        istilah 5 menit cari di MDN, sintaks/error 30 menit sendiri dulu
tombol solution     baru dibuka sesudah kode saya jalan; kalau terpaksa, besok diulang dari layar kosong
komentar dulu       tidak wajib; wajib cuma kalau buntu dan dibawa ke Claude
Copilot             mati di ~/belajar-js
target              hari biasa 2 subbab, hari padat minimal 1 subbab
mencatat bantuan    satu baris per latihan yang pakai petunjuk, latihan itu diulang besok
```

Ibaratnya setoran hafalan: ustadz tidak membacakan ayatnya, cuma memberi kata pertamanya kalau santrinya macet. Petunjuk bertahap itu sama: pertanyaan pancingan dulu, lalu nama konsepnya, lalu contoh kecil yang beda dari soalnya.

Untuk komentar sebelum kode, saya tanya apakah wajib, karena di CS50P kalau alurnya sudah kebayang saya langsung menulis kode. Jawabannya tidak wajib. Patokannya: sesudah kodenya jalan, saya harus bisa menjelaskan **setiap barisnya**. Kalau ada satu baris yang tidak bisa saya jelaskan, berarti soal itu seharusnya dikomentari dulu.

Untuk mencari konsep di kode TahfidzFlow, saya tidak perlu mencari sendiri di 400 file. Claude yang memilihkan satu file kecil dengan barisnya, saya tinggal menjawab baris mana yang memakai konsep hari ini dan apa kerjanya. Contoh untuk 2.4 (variabel): `web/src/lib/database-url.ts`, 9 baris, baris 2-nya

```
const connectionString = process.env.DATABASE_URL;
```

yaitu `const` yang menyimpan DATABASE_URL yang kemarin saya ganti di Vercel.

Soal fase 0: waktu jurnal diperbarui jadi peta perjalanan fase 0 sampai 4, fase 0 (pengamanan TahfidzFlow) tercatat lewat target, karena perkiraan awalnya sekitar 1 jam tapi jadinya 10 hari (15 sampai 24 Des), isinya jauh lebih dalam. Fase 1 CS50P lebih cepat 35 hari dari target.

## Merapikan GitHub

Sampingan hari ini, tapi banyak istilah yang baru saya tahu:

```
README profil        GitHub cuma menampilkan README dari repo yang namanya PERSIS username.
                     Repo catatan ini dulu azkaparhanm (P), username saya azkafarhanm (F),
                     jadi README-nya tidak pernah tampil. Sekarang repo ini diganti nama
                     jadi azkafarhanm, alamat lama dialihkan otomatis.
                     Jangan pernah membuat repo baru bernama azkaparhanm, supaya pengalihannya
                     tidak putus.
repo publik          membuka SELURUH riwayat commit, bukan cuma isi file sekarang.
                     File yang sudah dihapus pun tetap bisa dibaca. Makanya TahfidzFlow
                     (data santri asli) dan ALEDOTCOM (nomor HP panitia) tetap private,
                     cukup ditampilkan lewat link dan penjelasan di README profil
pin                  etalase profil, maksimal 6 repo yang saya pilih sendiri
deskripsi repo       kalimat di kotak About (ikon gerigi), muncul juga di kartu pin
cookie sesi          "tanda sudah login" yang dititipkan aplikasi di browser saya, makanya
                     di laptop saya link TahfidzFlow langsung masuk admin. Orang lain tidak
                     punya cookie itu, jadi berhenti di halaman login (cek: Ctrl+Shift+N)
lisensi MIT          orang boleh memakai dan mengubah kode asal mencantumkan nama saya.
                     Tanpa lisensi, secara hukum orang tidak boleh memakainya
.venv                virtual environment, salinan Python dan pip yang dibuat otomatis.
                     Tidak perlu di GitHub (bisa dibuat ulang), cukup masuk .gitignore
```

Karena link TahfidzFlow sekarang ada di README profil yang publik, password admin TahfidzFlow sudah saya ganti.

## Kuis kosakata dipisah

Kalau kosakata cuma 3 soal per kuis, kata baru menumpuk lebih cepat daripada yang sempat diulang. Jadi mulai 26 Des kosakata punya kuis sendiri dengan **pengulangan berjarak**: kata diulang besok, lalu 3 hari, 7 hari, 14 hari. Salah kembali ke awal, benar di 14 hari dianggap hafal. Daftarnya di [`kosakata.md`](kosakata.md), awalnya 34 kata dari kuis #36 sampai #44 ditambah tiga kata hari ini. Kuis utama sekarang sekitar 14 soal tanpa kosakata.

## Kosakata

```
thematic                 berdasarkan tema atau topik tertentu   thematic articles (javascript.info Part 3)
concentrate              memusatkan perhatian, fokus            we concentrate on the language itself
environment-specific     khusus satu tempat jalan (browser      a minimum of environment-specific notes
                         atau node)
```

Ketiganya sudah masuk `kosakata.md`, muncul di kuis kosakata besok.

## Yang mau dicoba

```
bab 2.1 sampai 2.4 javascript.info       Hello world, Code structure, "use strict", Variables,
                                         plus latihannya. Yang sudah dibaca baru pengantar tutorialnya
variabel.js di ~/belajar-js              tebak dulu sebelum node variabel.js: apa yang tercetak,
                                         dan apakah "sampai sini?" ikut muncul sesudah juz = 29
const di TahfidzFlow                     web/src/lib/database-url.ts baris 2, cukup dibaca
murojaah fase 2 pertama                  Sabtu 26 Des 05.20, backup.sh dari layar kosong di
                                         ~/latihan-backup, lalu diff dengan ~/scripts/backup.sh
kutip, $, flag sampai nempel             tiap kuis dan pemanasan
MDN "How the web works"                  usulan: sesudah bagian 2 selesai, sebelum bagian 4
regex lawan wildcard                     kecil, sambil lalu waktu pakai grep
cek angka Compute Neon                   sebulan sekali
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027
```

# Hari 13 - 26 Desember (Sabtu)

Sekitar 2 jam. Pagi kuis #45, kuis kosakata pertama, pemanasan, dan percobaan riwayat git. Bab 2.1 sampai 2.4 belum sempat, karena siangnya dipakai merapikan VS Code di laptop (sisi Windows) lewat Claude di extension VS Code.

## Kuis #45

16 soal: 3 ulangan, 10 fase 2, 3 CS50P Week 0 dan Week 5. Hasilnya **12/16**.

Ulangan yang **benar**: letak break (ulangan pertama dari #44), isnumeric dengan `"-5"` (jadwalnya **selesai**). Soal kutip satu di date, bintang di dalam kutip, arti `--`, pooler di Vercel, deployment menyalin variabel, run after missed, verify-full, README profil, dan pytest juga benar.

```
nomor 2     type hints, dobel(4) dengan n: str      SALAH (kedua kalinya, sesudah #44)
nomor 6     echo $"TANGGAL"                         SALAH
nomor 11    >> kalau file log belum ada             SALAH
nomor 14    Week 0, print dengan sep dan end        SALAH
```

Koreksinya saya buktikan sendiri, tebak dulu baru jalankan:

```
python3 -c 'def dobel(n: str): return n * 2
print(dobel(4))'                                            8
T=2026; echo $"T"; echo "$T"                                T
                                                            2026
rm -f /tmp/coba.log; echo hai >> /tmp/coba.log; cat /tmp/coba.log
                                                            hai
python3 -c 'print("a", "b", sep="-", end="!"); print("c")'  a-b!c
```

| Nomor | Yang saya kira | Yang benar |
|---|---|---|
| 2 | ditolak karena bukan str | `n: str` cuma catatan, tidak dicek. 4 * 2 = 8 |
| 6 | keluar 2026 | `$` menempel ke kutip, bukan ke nama, jadi keluar tulisan T. Yang benar `"$T"` |
| 11 | error karena file belum ada | `>>` membuat file log sendiri. Yang tidak dibuat otomatis cuma foldernya, makanya ada `mkdir -p` |
| 14 | a-b lalu c di baris baru | end mengganti enter jadi `!`, jadi print berikutnya menempel: `a-b!c` |

Ibaratnya nomor 2: tulisan "juz 30" di sampul buku mutaba'ah tidak membuat santri otomatis hafal juz 30. Itu cuma label, isinya tetap apa yang disetor.

## Kuis kosakata pertama

Kuis kosakata yang dipisah dari kuis utama, 10 kata yang jatuh tempo hari ini. Hasilnya **9/10**. Yang salah cuma **off by one** (meleset satu angka), jadi kembali ke "besok". Sembilan lainnya naik satu langkah di [`kosakata.md`](kosakata.md).

## Pemanasan (materi Hari 12)

```
1. JavaScript dua tempat, alert, environment-specific    setengah
2. kenapa TahfidzFlow tetap private                      setengah, lalu paham lewat percobaan
3. cookie sesi, cek pakai mode samar                     BENAR
4. ls /tidak-ada | wc -l; echo $?                        BENAR (ulangan pipeline selesai)
5. xargs tanpa -r                                        setengah, diulang lagi
```

**Nomor 1.** Browser dan server benar, alasan alert juga benar. Yang keliru arti *environment-specific*. Saya baca "lingkungan yang sesedikit mungkin". Yang benar: hal yang **cuma berlaku di satu tempat jalan**, misalnya alert yang cuma ada di browser. "Sesedikit mungkin" itu dari kata *a minimum*: tutorialnya membuat hal seperti itu sesedikit mungkin.

**Nomor 4.** Hasilnya 0, karena angka pipeline diambil dari perintah terakhir (wc). Kegagalan ls tersembunyi. Akibatnya angka 0 belum tentu aman, log backup tetap harus dibaca.

**Nomor 5.** Missing operand lalu 123 sudah benar. Dua hal yang saya keliru:

```
yang saya bilang                        yang benar
backup-nya nggak jalan                  dump-nya JADI, yang hilang cuma baris "selesai" di log
                                        (set -e yang menghentikan skrip sesudah 123)
-r supaya walaupun kosong tetap jalan   kebalikannya: -r membuat rm TIDAK dijalankan kalau
                                        daftarnya kosong, jadi SKRIPNYA yang tetap jalan sampai "selesai"
```

## Riwayat git: file yang dihapus tetap terbaca

Pemanasan nomor 2 saya jawab "karena isinya data asli sekolah". Itu benar, tapi kurang satu hal: repo publik membuka **seluruh riwayat commit**. Saya buktikan di folder percobaan (password-nya palsu):

```
rm -rf /tmp/coba-git && mkdir /tmp/coba-git && cd /tmp/coba-git && git init -q
echo "password=rahasia123" > .env
git add .env && git -c user.name=coba -c user.email=coba@coba commit -qm "tambah env"
git rm -q .env && git -c user.name=coba -c user.email=coba@coba commit -qm "hapus env"
ls -a
git show HEAD~1:.env
```

Hasilnya:

```
.  ..  .git                 .env sudah tidak ada di folder
password=rahasia123         tapi isinya keluar lagi dari riwayat
```

Ibaratnya buku mutaba'ah yang ditulis pakai pulpen. Setiap commit itu satu halaman baru, dan halaman lama tidak pernah dirobek.

| Baris | Artinya |
|---|---|
| `git init -q` | membuat buku riwayat baru (folder .git). `-q` artinya diam, tanpa pesan |
| `echo ... > .env` | membuat file .env berisi password palsu |
| `git add` lalu `commit` | halaman 1: ada .env dengan password itu. `-c user.name=...` cuma nama penulis sementara supaya git tidak menolak |
| `git rm` lalu `commit` | halaman 2: .env dihapus. Halaman 1 tetap ada |
| `ls -a` | isi folder sekarang: .env tidak ada, tinggal .git |
| `git show HEAD~1:.env` | HEAD = halaman terbaru, `~1` = mundur satu halaman. Tampilkan .env seperti di halaman 1 |

Pelajarannya untuk TahfidzFlow: kalau rahasia pernah ter-commit di repo publik, menghapus filenya saja **tidak cukup**, password-nya harus diganti. Itu sebabnya kemarin password admin TahfidzFlow saya ganti.

## Merapikan VS Code (sisi Windows)

Workspace VS Code saya kelihatan berantakan, jadi dirapikan lewat Claude di extension VS Code. Claude Duet bisa mengirim pesan ke sesi itu sesudah saya ketik `/remote-control` di sesi extension-nya (laptop dan VS Code harus tetap menyala).

Penyebab berantakannya:

```
Untitled (Workspace)    workspace belum disimpan jadi file .code-workspace
folder azkaparhanm      salinan repo profil dengan nama lama (P), username saya azkafarhanm (F)
file lepas              data.js, halo.js, main.js, student.py, students.csv dan lain-lain
                        bercampur di akar D:\azkacoding, sejajar dengan folder proyek
Antigravity 1,22 GB     salinan installer lama (April 2026) ikut di D:\azkacoding,
                        padahal yang terpasang ada di C: (Juli 2026)
```

Susunan barunya:

```
D:\dev                  kode: tahfidz-tracker, aurum-motors, aledotcom, kuliah, latihan
D:\dev\workspaces       satu file .code-workspace per kelompok (tahfidz-tracker, kuliah,
                        aledotcom, latihan)
D:\dev\latihan\js-parkir  file JS lepas diparkir dulu sampai ~/belajar-js di WSL dibuat
D:\arsip                dokumen kuliah, installer lama, file workspace lama
D:\backup-tahfidzflow   TIDAK dipindah, karena backup.sh jam 06.30 menulis ke situ
Amanah Cash             semuanya di WSL ~/projects/amanah-cash, bukan di Windows
```

Hampir terlewat: rencana awalnya ikut memindahkan `D:\backup-tahfidzflow`. Kalau jadi, backup otomatis besok pagi bisa gagal karena skripnya menulis ke `/mnt/d/backup-tahfidzflow`. Langkah itu dicoret.

Istilah baru:

| Istilah | Artinya |
|---|---|
| workspace | kumpulan folder yang sedang dibuka di panel Explorer kiri |
| `.code-workspace` | file yang menyimpan susunan workspace, dibuka lewat File > Open Workspace from File |
| dua alam | VS Code tetap satu aplikasi, bedanya jendela itu "berdiri" di Windows (D:\...) atau di dalam Linux WSL (~/...) |
| `code .` | dari terminal Ubuntu, membuka VS Code di alam WSL. Pojok kiri bawah tertulis **WSL: Ubuntu**, terminalnya otomatis Linux |
| tombol `><` biru | cara lain tanpa terminal: Connect to WSL, lalu File > Open Folder |
| extension di WSL | dipasang terpisah. Extension yang ada di Windows kadang perlu "Install in WSL" |

Untuk belajar JavaScript, workspace-nya di WSL (`~/belajar-js`), karena node v24 cuma terpasang di WSL, bukan di Windows. Alam WSL sendiri sudah rapi: projects, scripts, latihan-backup, amanah-cash-backups, shotbox.

Sisa yang harus saya kerjakan sendiri: hapus `D:\amanah-cash` (isinya sudah disalin ke WSL) dan `D:\azkacoding` (sudah kosong) lewat File Explorer, buka workspace baru di VS Code, arahkan keempat repo di GitHub Desktop ke lokasi barunya. Folder Antigravity di arsip boleh dihapus kalau beberapa minggu jalan normal.

## Kosakata

```
workspace                kumpulan folder yang dibuka di VS Code  Untitled (Workspace)
```

Sudah masuk `kosakata.md`, muncul di kuis kosakata besok bersama off by one.

## Yang mau dicoba

```
buka ~/belajar-js di alam WSL            mkdir -p ~/belajar-js, cd ke situ, code . (pojok kiri bawah
                                         harus WSL: Ubuntu). File JS di D:\dev\latihan\js-parkir boleh
                                         dipindah ke sana
bab 2.1 sampai 2.4 javascript.info       Hello world, Code structure, "use strict", Variables,
                                         plus latihannya. Belum dibaca sama sekali
variabel.js                              tebak dulu sebelum node variabel.js: apa yang tercetak,
                                         dan apakah "sampai sini?" ikut muncul sesudah juz = 29
const di TahfidzFlow                     web/src/lib/database-url.ts baris 2, cukup dibaca
sisa rapikan Windows                     hapus D:\amanah-cash dan D:\azkacoding sendiri, buka workspace
                                         baru, arahkan GitHub Desktop ke lokasi baru
murojaah fase 2 pertama                  belum ada laporan 26 Des; backup.sh dari layar kosong di
                                         ~/latihan-backup, lalu diff dengan ~/scripts/backup.sh
kutip, $, flag sampai nempel             tiap kuis dan pemanasan
MDN "How the web works"                  usulan: sesudah bagian 2 selesai, sebelum bagian 4
regex lawan wildcard                     kecil, sambil lalu waktu pakai grep
cek angka Compute Neon                   sebulan sekali
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027
```
