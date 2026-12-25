# Pengamanan TahfidzFlow

TahfidzFlow sedang dipakai guru beneran. Sebelum belajar mengutak-atiknya di fase 2, saya harus tahu dulu cara mengembalikannya kalau rusak: backup, log error, dan rollback.

Awal ceritanya (server dan Neon, restore di branch, log Vercel, rollback, pg_dump pertama yang gagal) ada di [`cs50p/setelah-sertifikat.md`](../cs50p/setelah-sertifikat.md) Hari 2 sampai 4. Catatan di sini mulai Hari 5, dari pg_dump ulang.

# Ringkasan: urutan backup dari nol

Satu halaman untuk dicocokkan sesudah murojaah. Waktu murojaah, tulis dulu urutan yang saya ingat, tandai yang lupa, baru buka halaman ini dan `cat ~/scripts/backup.sh`. Penjelasan lengkap tiap langkah ada di Hari 5 sampai 10 di bawah.

```
1. file rahasia       ~/.config/tahfidzflow/backup.env, isinya satu baris NEON_URL='postgresql://...'
                      (alamat direct, tanpa -pooler), chmod 600, cek: -rw------- 157 byte
                      di folder rumah Linux, bukan di /mnt/d (di sana chmod tidak berlaku)
2. skrip              ~/scripts/backup.sh, urutan isinya:
                        #!/bin/bash
                        set -eu
                        LOG=... ; exec >> "$LOG" 2>&1 ; echo mulai     (log, Hari 9)
                        source backup.env
                        blok if -pooler -> exit 1                        (Hari 8)
                        FOLDER, TANGGAL, FILE
                        pg_dump -Fc -d "$NEON_URL" -f "$FILE.tmp"       (tulis ke .tmp dulu, Hari 10)
                        mv "$FILE.tmp" "$FILE"                           (gagal = mv tidak jalan)
                        rm -f "$FOLDER"/tahfidzflow-*.dump.tmp           (sapu .tmp sisa hari gagal)
                        ls -lh "$FILE"
                        ls -1r ... | tail -n +8 | xargs -r rm -v --      (simpan 7 terbaru, Hari 8)
                        echo selesai
3. tes manual         bash ~/scripts/backup.sh, lalu echo $? harus 0, cat backup.log ada mulai dan selesai
4. dari Windows       PowerShell: wsl.exe -d Ubuntu-24.04 -- bash /home/azka/scripts/backup.sh
                      $LASTEXITCODE di baris sendiri harus 0
5. jadwal             Task Scheduler, Create Task "Backup TahfidzFlow": Daily 06:30, Actions wsl.exe
                      + arguments di atas, hapus centang AC power, network Any connection,
                      run task as soon as possible after a scheduled start is missed
                      tes: klik kanan Run, F5, Last Run Result 0x0
                      jendela hitam jam 06.30 JANGAN DITUTUP (ditutup = 0xC000013A, Hari 10)
6. cek tiap pagi      ls -lh /mnt/d/backup-tahfidzflow/ ada dump tanggal hari ini
                      grep <tanggal hari ini> backup.log ada mulai dan selesai
                      mulai tanpa selesai = gagal, error-nya ada di baris bawahnya
                      mulai tanpa selesai dan tanpa error = dihentikan paksa di tengah (0xC000013A)
7. bukti bisa pulih   pg_restore --list file.dump (tanpa database, cuma membaca isi)
                      restore SELALU ke database percobaan di branch latihan Neon, tidak pernah
                      ke production: pg_restore -v --no-owner --no-privileges -d "$LATIHAN_URL" file.dump
                      lalu SELECT count(*) FROM "Student"; harus sama dengan production
```

Dump dan backup.log tetap di laptop, tidak pernah diunggah ke GitHub.

# Hari 5 - 18 Desember

Hari paling panjang sejauh ini, sekitar 4 jam. Pagi kuis #37 dan pemanasan, lalu pg_dump ulang yang akhirnya **berhasil**. Siangnya backup itu saya buktikan bisa dipulihkan ke database percobaan. Sore mulai langkah backup otomatis: alamat database disimpan di file rahasia. Tes terakhir untuk membuktikan file itu dilanjut besok.

## Kuis #37

16 soal: 7 soal pengamanan TahfidzFlow (read -s, `${#}`, -pooler, mkdir relative, restore lawan rollback, log Vercel, pg_restore --list), 6 soal CS50P giliran Week 2 dan Week 6 (termasuk ulangan `pytest.raises` dan `shuffle` dengan bentuk baru), 3 kosakata. Hasilnya **15/16**. `pytest.raises` dan `shuffle` kali ini benar. Yang salah nomor 7.

Jawaban yang benar: `pg_restore --list` **cuma menampilkan daftar isi file dump**. Database tidak disentuh, Neon juga tidak disambung sama sekali.

Ibaratnya membuka halaman daftar surat di mushaf tanpa membaca seluruh isinya. Karena tidak menyentuh apa-apa, perintah ini aman dipakai untuk membuktikan backup-nya lengkap. Soal ini muncul lagi di dua kuis berikutnya.

Ada keputusan juga soal kosakata CS50P yang sudah tidak diulang lagi. Saya tidak pakai Duocards (kata-katanya harus diketik satu per satu, padahal catatan CS50P saya punya sekitar 600 baris kosakata). Mulai kuis #38, dari 3 soal kosakata, 2 diambil dari kosakata CS50P minggu yang sedang gilirannya.

## Pemanasan materi Hari 4

Empat soal, nomor 1, 2, 3 benar, nomor 4 setengah.

```
1. "cat" + "cat" tidak error, "cat" * "cat" error, DID NOT RAISE    benar
2. copy-on-write di branch Neon                                     benar
3. sesudah rollback, push ditahan sampai Manage lalu promote        benar (kemarin masih setengah)
4. tiga cek isi NEON_URL sebelum pg_dump                            setengah
```

Nomor 4, saya ingat "matikan pooling" dan "pastikan isinya connection string". Tapi matikan pooling itu langkah **sebelum menyalin**, bukan pengecekan. Yang saya lupa cek panjangnya, padahal cek panjang itulah yang kemarin membongkar isi 16 huruf. Tiga ceknya:

```
echo ${#NEON_URL}                      panjang, harus lebih dari 100
echo ${NEON_URL:0:13}                  awalan, harus postgresql://
echo "$NEON_URL" | grep -o "@[^/]*"    alamat server, tidak boleh ada -pooler
```

## Latihan read -s COBA

Sebelum pg_dump, latihan dulu supaya salah yang kemarin tidak terulang. `read -s COBA`, terminal diam (itu normal, sedang menunggu), saya ketik `halo`, Enter. Tebakan saya `echo ${#COBA}` hasilnya 4, dan memang **4**. Jadi sekarang saya yakin: yang tersimpan itu yang diketik atau ditempel waktu terminal diam.

## pg_dump ulang: tiga cek dulu

Cek pertama langsung ketahuan dua masalah.

**1. Salah kurung di grep.** Pola `@[^/]*` saya ketik pakai `}` bukan `]`, keluar `grep: Unmatched [`. Kurung siku itu bagian dari pola: `[^/]` artinya "huruf apa saja selain garis miring". Ini sama dengan regex di CS50P Week 7.

**2. Alamatnya tertempel dua kali.** Panjangnya **290** dan awalannya benar, tapi alamat server tercetak **dua kali**. 290 itu kira-kira dua alamat. Saya isi ulang `read -s NEON_URL` dengan satu tempelan, hasilnya:

```
panjang          145
awalan           postgresql://
alamat server    satu baris, tanpa -pooler
```

Di sela-sela itu saya latihan sendiri dan ketemu salah sintaks:

```
${NEON_URL :0:13}    spasi di dalam ${}           bad substitution
${NEON_URL 0:13}     sama, ada spasi              bad substitution
$"NEON_URL"          $ di luar tanda kutip        yang di-echo tulisan NEON_URL, bukan isinya
"$NEON_URL"          yang benar, $ di dalam kutip
```

## pg_dump berhasil

Jam 12.33 dump-nya jadi:

```
tahfidzflow-2026-12-18.dump    570K, semua tabel ikut
```

Dump tanggal 16 ternyata **0 byte** alias kosong (sisa percobaan yang gagal), jadi saya hapus pakai `rm`. Waktu saya iseng `pg_restore --list` ke file yang sudah dihapus itu, keluarnya `No such file or directory`.

Lalu file yang baru saya intip isinya:

```
pg_restore --list tahfidzflow-2026-12-18.dump | head -30
```

Hasilnya:

```
dibuat            18 Des, 12.33 WIB
dari              Postgres 17.12 di Neon
alat              pg_dump 18.6
format            CUSTOM, dikompres gzip
daftar isi        264 entri
isinya            28 TABLE + 28 TABLE DATA, primary key, index,
                  foreign key (FK CONSTRAINT), extension pg_trgm, tipe enum
```

`TABLE` itu bentuk tabelnya (kolom-kolomnya), `TABLE DATA` itu isinya. Dua-duanya 28, jadi bentuk dan isi semua tabel ikut ter-backup.

File dump ini isinya data santri asli. Jadi **tetap di laptop**, tidak pernah masuk GitHub.

## Membaca perintah terminal (lanjutan Hari 3)

Kepanjangan Inggris tiap perintah yang hari ini dipakai:

```
ls -lh       list, -l long (rinci), -h human-readable (570K, bukan 583680)
cd           change directory
pwd          print working directory
mkdir -p     make directory, -p parents (sekalian folder induknya)
rm           remove
read -s      read, -s silent (yang ditempel tidak tampil)
grep -o      cari pola, -o only matching (cuma bagian yang cocok)
head -30     30 baris pertama
pg_dump -Fc -v -d -f    -F format c custom, -v verbose, -d database, -f file
```

Opsi pendek dan panjang itu sama saja: `-l` sama dengan `--list`. Dan `--list` di pg_restore **bukan** `ls`, cuma kebetulan artinya sama-sama "daftar".

Tanda `|` (pipe) artinya hasil perintah kiri dioper ke perintah kanan. `pg_restore --list` mengeluarkan 264 baris, lalu `head -30` cuma mengambil 30 yang pertama.

Shortcut Windows Terminal: tempel pakai klik kanan atau Ctrl+Shift+V. Ctrl+V tidak menempel.

## Latihan restore ke database percobaan

pg_restore --list itu baru membuktikan isinya **terdaftar**. Backup yang belum pernah dicoba dipulihkan belum terbukti. Jadi saya coba pulihkan beneran, tapi ke tempat percobaan, bukan ke database yang dipakai guru.

Kenapa backup penting: Neon cuma bisa mundur **6 jam**. Lewat dari itu, yang bisa menyelamatkan cuma file backup.

Langkahnya:

```
1. Neon: buat branch latihan_restore dari production, auto-hapus sesudah 1 hari
2. Di branch itu: Postgres database > Databases > New database
   nama restore_test, owner neondb_owner
3. read -s LATIHAN_URL    (alamat direct database restore_test, variabel terpisah)
4. Cek sebelum restore
5. pg_restore ke LATIHAN_URL
6. Hitung santri di dua database, bandingkan
```

Variabelnya sengaja dibedakan dari NEON_URL supaya tidak tertukar. Cek di langkah 4:

```
echo ${#LATIHAN_URL}                      150
echo ${LATIHAN_URL:0:13}                  postgresql://
echo "$LATIHAN_URL" | grep -o "@[^/]*"    ep-dry-heart-...  (bukan ep-lucky-hill-... milik production)
echo "${LATIHAN_URL##*/}"                 restore_test?sslmode=require&channel_binding=require
```

Bagian sesudah `?` itu pengaturan supaya sambungannya lewat jalur terenkripsi. Karena ada `&` dan `?`, alamatnya wajib di dalam tanda kutip.

## ${x##*/}: bukan regex, tapi wildcard

Saya kira `##*/` itu regex. Ternyata itu pola sederhana bawaan bash yang namanya **wildcard** (glob), mirip mencari `*.txt` di folder.

```
x="a/b/c"
echo "${x#*/}"     b/c    buang dari depan, sesingkat mungkin (sampai / pertama)
echo "${x##*/}"    c      buang dari depan, sepanjang mungkin (sampai / terakhir)
echo "${x%/*}"     a/b    buang dari belakang, sesingkat mungkin
echo "${x%%/*}"    a      buang dari belakang, sepanjang mungkin
```

Koreksi tebakan saya: `*` artinya **nol atau lebih** huruf, bukan minimal satu. Sama dengan regex CS50P: `*` nol atau lebih, `+` satu atau lebih.

Letak `#` juga mengubah arti:

```
${#X}         # di depan nama     panjang isi X
${X##pola}    # sesudah nama      buang bagian depan yang cocok dengan pola
```

Di LATIHAN_URL, yang tersisa sesudah `/` terakhir itu nama database, jadi `##*/` dipakai untuk memastikan tujuannya `restore_test`.

## pg_restore berhasil tanpa error

Percobaan pertama saya salah ketik:

```
pg_restore -v --no-owner --no-privilages -d "$LATIHAN_URL" tahfidzflow-2026-12-18.dump
unrecognized option '--no-privilages'
```

pg_restore langsung menolak dan menyarankan `--help`, tidak ada yang tersentuh. Diulang dengan `--no-privileges`, jalan sampai selesai tanpa error. Urutannya kelihatan di layar (karena `-v` verbose):

```
schema public > extension pg_trgm > 14 tipe enum > 28 tabel
> isi data 28 tabel > primary key > index > foreign key paling akhir
```

Foreign key dipasang paling akhir karena dia menunjuk ke baris tabel lain. Kalau dipasang duluan, data yang masuk bisa ditolak karena baris yang ditunjuk belum ada.

Arti opsinya:

```
--no-owner         jangan pakai pemilik asli dari backup, pakai akun yang sedang login
--no-privileges    jangan salin pengaturan hak akses (GRANT), ada aturan milik cloud_admin
-d "$LATIHAN_URL"  tujuannya database percobaan, pastikan bukan NEON_URL
```

## Membuktikan isinya sama: SQL pertama saya

Untuk membuktikan backup bisa dipulihkan, saya hitung jumlah santri di dua database:

```
psql "$LATIHAN_URL" -c 'SELECT count(*) FROM "Student";'
psql "$NEON_URL" -c 'SELECT count(*) FROM "Student";'
```

Ternyata ini **query SQL**, bahasa untuk "bertanya" ke database:

```
SELECT            ambil atau baca data
count(*)          hitung jumlah baris, * di sini artinya semua baris (bukan wildcard bash)
FROM "Student"    dari tabel mana
;                 akhir satu perintah SQL
```

`SELECT` cuma membaca, jadi aman juga ke database utama. Yang mengubah data itu `INSERT`, `UPDATE`, `DELETE`. Kutip dua di `"Student"` wajib, karena nama tabelnya diawali huruf besar. Tanpa kutip, Postgres membacanya `student` dan tidak ketemu. Selama ini saya sebenarnya sudah pakai SQL lewat Prisma, cuma Prisma yang menulis query-nya di belakang layar.

Dua kesalahan sebelum berhasil:

**1. Kutip satu salah tempat.** Saya mengetik:

```
psql '"$LATIHAN_URL" -c SELECT count (*) FROM "Student";'
```

Kutip satu membungkus semuanya, dan di dalam kutip satu bash **tidak mengganti** `$LATIHAN_URL` dengan isinya. psql tidak dapat alamat, lalu mencari database di laptop sendiri dengan nama user Linux saya, keluarlah `role "azka" does not exist`. Error yang sama persis dengan Hari 3, penyebabnya juga sama: psql tidak menerima alamat.

```
"$LATIHAN_URL"     kutip dua, variabelnya diganti isinya
'SELECT ... ;'     kutip satu, cuma untuk query-nya
```

**2. Huruf besar kecil.** `-C` ditolak (`invalid option -- 'C'`), yang benar `-c` (command). Opsi terminal membedakan huruf besar dan kecil.

Hasilnya:

```
restore_test (branch latihan_restore)    255
production                                255
```

**Backup saya terbukti bisa dipulihkan**, bukan cuma bisa dibaca daftar isinya. Branch `latihan_restore` dibiarkan terhapus sendiri besok, database `restore_test` ikut hilang bersamanya.

## Kenapa backup harus dijadwal

Saya kira backup harus dijadwal karena filenya tersimpan terbatas, kena limit. Ternyata bukan. File `.dump` di laptop tersimpan selamanya. Masalahnya file itu **potret hari ini**: nilai yang guru masukkan besok tidak ada di dalamnya. Kalau minggu depan ada masalah dan saya pulihkan dari dump tanggal 18, data seminggu hilang. Yang kena limit itu Neon, cuma bisa mundur 6 jam. Jadi backup harus diulang terus supaya selalu ada potret yang masih baru.

Rencananya tiga langkah:

```
1. backup.sh               pg_dump dengan nama file bertanggal otomatis,
                           cuma menyimpan beberapa file terakhir supaya laptop tidak penuh
2. file rahasia            alamat database disimpan di file, karena jadwal tidak bisa mengetik read -s
3. jalan otomatis          Windows Task Scheduler, jalan setiap login
                           (laptop dimatikan tiap malam, jadwal jam 2 pagi bisa terlewat)
```

**`.sh` itu shell script**: kumpulan perintah terminal di satu file, dijalankan sekaligus dengan `bash backup.sh`. Mirip `.py` yang dijalankan `python`. Akhiran `.sh` cuma penanda untuk manusia.

Skrip sendiri tidak bisa membuat jadwal, dia cuma daftar perintah. Yang mengatur jamnya program terpisah, **penjadwal** (scheduler): di Linux `cron`, di Windows **Task Scheduler**. Seperti alarm: "jam sekian, jalankan file ini". Dulu waktu saya pakai Linux, shutdown otomatis juga cara kerjanya begitu. Ide saya: shutdown otomatis bisa sekalian dipakai, backup dulu baru laptop mati sendiri. Sarannya, backup-nya dibuat jalan dulu, shutdown tinggal ditambah di akhir (dengan peringatan beberapa menit sebelumnya supaya bisa dibatalkan).

## Langkah 2: file rahasia backup.env

```
mkdir -p ~/.config/tahfidzflow
printf "NEON_URL='%s'\n" "$NEON_URL" > ~/.config/tahfidzflow/backup.env
chmod 600 ~/.config/tahfidzflow/backup.env
ls -l ~/.config/tahfidzflow/backup.env
```

Arti tiap bagian:

```
~                 folder rumah akun Linux saya (/home/azka)
.config           titik di depan = folder tersembunyi, tempat biasa menyimpan pengaturan
printf            menyusun satu baris teks dari cetakan (template)
%s                lubang untuk teks (s = string), diisi isi $NEON_URL apa adanya
\n                ganti baris (newline)
>                 kirim hasilnya ke file, bukan ke layar, jadi alamat rahasia tidak tampil
chmod 600         cuma akun saya yang boleh membaca dan mengubah
```

Kenapa tidak di `/mnt/d`? Itu drive Windows, di sana `chmod` tidak benar-benar berlaku. Folder rumah Linux bisa dikunci dengan benar.

`printf` itu mirip f-string di CS50P: `f"NEON_URL='{x}'"`. Bedanya, lubangnya ditulis `%s` dan isinya diberikan terpisah di belakang. Saya coba dulu dengan contoh aman:

```
X="abc?d&e"
printf "NEON_URL='%s'\n" "$X"      NEON_URL='abc?d&e'
```

Kenapa ada dua "NEON_URL"? Lihat tanda `$`-nya:

```
NEON_URL='%s'    tanpa $, tulisan biasa, jadi label atau nama di dalam file
"$NEON_URL"      pakai $, variabelnya, diganti alamat database yang mengisi %s
```

Labelnya perlu karena nanti `backup.sh` membaca file ini dengan `source`. Bash membaca baris itu seperti perintah biasa: "buat variabel bernama NEON_URL, isinya alamat ini". Tanpa label, bash cuma menemukan alamat tanpa nama. Kutip satu di sekeliling alamat supaya `&` dan `?` tidak dibaca bash sebagai perintah.

Waktu menjalankannya saya sempat kena error:

```
printf "NEON_URL='%s'\n" "$NEON_URL" >
syntax error near unexpected token `newline'
```

Perintahnya berhenti di `>`, padahal `>` butuh tujuan, mau dikirim ke file apa. Bash ketemu akhir baris tepat sesudah `>`. Karena error, tidak ada yang tertulis. Percobaan pertama saya juga `$"NEON_URL"` ($ di luar kutip), itu salah, sama seperti pagi tadi. Saya lengkapi dengan nama filenya (`> backup.env`, karena saya sudah berdiri di folder `tahfidzflow`; alamat lengkap tetap lebih aman). Saya sempat jalan-jalan ke foldernya pakai `cd` dan tombol Tab, dan mengetik nama folder tanpa `cd` keluar `Is a directory`.

Hasilnya:

```
-rw------- 1 azka azka 157 Dec 18 17:50 /home/azka/.config/tahfidzflow/backup.env
```

```
-          file biasa (kalau folder, d)
rw-        pemiliknya (azka) boleh read dan write
------     grup dan orang lain tidak boleh apa-apa
157        ukuran file dalam byte (1 byte = 1 huruf)
```

157 itu pas: `NEON_URL='` 10 huruf, alamatnya 145, kutip penutup 1, ganti baris 1. Alamatnya masuk utuh, tidak terpotong dan tidak dobel.

Tes terakhir, membuktikan file ini bisa dibaca seperti nanti di skrip, dilanjut besok.

## Kosakata

```
TOC (table of contents)    daftar isi file dump
TABLE DATA                 isi tabel, beda dengan TABLE yang cuma bentuknya
gzip                       cara kompres file supaya kecil
human-readable             angka yang enak dibaca manusia (570K)
pipe                       mengoper hasil perintah kiri ke perintah kanan
wildcard (glob)            pola sederhana bash, * apa saja, beda dengan regex
substitution               penggantian variabel dengan isinya
bad substitution           bash tidak paham isi ${} (biasanya ada spasi)
unrecognized option        opsi yang salah ketik atau tidak dikenal
privileges                 hak akses (GRANT) di database
owner                      pemilik objek di database
query                      pertanyaan ke database dalam bahasa SQL
case-sensitive             membedakan huruf besar dan kecil
shell script (.sh)         kumpulan perintah terminal di satu file
scheduler                  penjadwal, cron di Linux, Task Scheduler di Windows
template                   cetakan teks yang ada lubangnya
newline (\n)               ganti baris
redirect (>)               mengirim hasil perintah ke file
permission                 izin file, siapa boleh baca dan tulis
source                     membaca file lalu menjalankan isinya di bash yang sedang jalan
```

## Yang mau dicoba

```
tes source backup.env                    bash -c 'source ~/.config/tahfidzflow/backup.env; echo ${#NEON_URL}'
                                         harus 145, kalau benar langkah 2 selesai
backup.sh                                pg_dump bertanggal otomatis, simpan beberapa file terakhir
jadwal otomatis                          Windows Task Scheduler saat login,
                                         ide shutdown otomatis menyusul (tentukan jam biasanya laptop dimatikan)
pelajaran khusus sintaks terminal        variabel, ${}, kutip satu dan dua, pipe, grep, regex lawan wildcard
Vercel rollback percobaan                malam saat tidak ada guru, lalu Manage dan promote lagi
sslmode=verify-full                      ganti di DATABASE_URL, terpisah dan hati-hati
cek angka Compute Neon                   sebulan sekali
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027
catatan bukti dampak TahfidzFlow         jumlah guru, santri, sejak kapan dipakai
```

# Hari 6 - 19 Desember (Sabtu)

Sesi pagi. Kuis #38 dan pemanasan, lalu lanjut langkah backup otomatis: tes `source backup.env` berhasil (145), dan **backup.sh versi pertama jalan**, dump-nya sekarang bertanggal sendiri. Langkah pengaman -pooler sudah dikirim tapi belum saya coba.

## Murojaah fase 2 pertama: terlewat

Sabtu ini harusnya murojaah fase 2 yang pertama. Sarannya murojaah dulu baru kuis, karena soal kuisnya memuat perintah pg_restore, jadi kalau kuis duluan murojaahnya sudah tidak dari layar kosong lagi. Saya kerjakan kuis dulu. Sesudah kuis masih ditawari murojaah pg_dump (perintahnya tidak muncul di kuis), tapi saya pilih langsung pemanasan. Jadi murojaah fase 2 pertama pindah ke **Sabtu 26 Desember 05.20**.

## Kuis #38

16 soal: 8 soal fase 2 (pg_restore, `${x%/*}`, urutan foreign key, SELECT lawan DELETE, kutip dua di nama tabel, `--no-privilages`, kenapa backup dijadwal, kenapa backup.env tidak di `/mnt/d`), ulangan `pytest.raises`, CS50P Week 3 dan Week 8, 2 kosakata CS50P (aturan baru mulai kuis ini) dan 1 kosakata fase 2. Hasilnya **12/16**. `pytest.raises` kali ini benar, jadi ulangannya selesai.

Yang salah semuanya materi Hari 5 yang baru kemarin:

```
1.  pg_restore --list ... | grep Student     salah dua kali berturut-turut (kemarin juga)
    --list cuma membaca daftar isi file dump di laptop, Neon tidak disambung sama sekali,
    lalu grep menyaring baris yang ada kata Student

2.  echo "${x%/*}"                            hasilnya /mnt/d/backup-tahfidzflow
    % membuang dari belakang sesingkat mungkin, cuma /nama-file.dump yang terbuang,
    yang tersisa foldernya. Yang menyisakan nama file itu ##*/

5.  SELECT count(*) FROM Student;             ERROR: relation "student" does not exist
    tanpa kutip dua, Postgres mengecilkan nama tabel jadi student,
    padahal tabelnya Student dengan S besar

16. source                                    membaca file lalu menjalankan isinya di bash yang sedang jalan
    menampilkan isi file itu cat, mengunci file itu chmod
```

Ibarat daftar surat di mushaf lagi untuk nomor 1: dibuka daftar isinya, mushafnya tidak dibaca. Nomor 1 bisa saya buktikan sendiri: matikan WiFi, jalankan `pg_restore --list tahfidzflow-2026-12-18.dump | grep Student`. Kalau tanpa internet daftarnya tetap keluar, berarti memang tidak menyambung ke Neon. Belum saya coba.

## Pemanasan materi Hari 5

Lima soal, nomor 4 dan 5 benar, nomor 1, 2, 3 setengah.

```
1. psql dengan kutip satu yang salah tempat, kenapa role "azka"      setengah
2. arti --no-owner dan --no-privileges                              setengah
3. dua NEON_URL di printf, dan > tanpa nama file                     setengah
4. -rw------- dan chmod 600                                          benar
5. tiga cek isi NEON_URL                                             benar (cek panjang sekarang ingat)
```

**Nomor 1.** Saya kira errornya karena query-nya tidak diapit kutip satu. Ternyata bukan. Kutip satunya membungkus **semuanya**, termasuk `$LATIHAN_URL`, dan di dalam kutip satu bash tidak mengganti variabel dengan isinya. psql tidak dapat alamat, lalu mencari database di laptop sendiri dengan nama akun Linux saya, azka.

**Nomor 2.** `--no-owner` saya ingat (intinya pemilik aslinya tidak dipakai, diganti akun yang login), `--no-privileges` saya lupa. Artinya pengaturan hak akses (GRANT) dari backup tidak disalin, karena isinya aturan milik cloud_admin yang tidak bisa dipasang di database percobaan.

**Nomor 3.** Saya mencampur label dan isi, lalu mengira `>` tanpa nama file menghasilkan role azka. Yang benar:

```
NEON_URL='%s'     tanpa $, label (nama variabel) yang ditulis apa adanya ke file
"$NEON_URL"       pakai $, isinya, alamat database yang mengisi %s
printf ... >      syntax error near unexpected token `newline', karena > butuh tujuan
```

Error role azka itu khusus urusan psql yang tidak menerima alamat, seperti nomor 1.

## Percobaan kutip dan > tanpa tujuan

```
X=halo
echo "$X"        halo
echo '$X'        $X
echo halo >      -bash: syntax error near unexpected token `newline'
```

Kutip satu menampilkan apa adanya, kutip dua mengambil isi variabel. Ini sudah saya pahami.

Baris ketiga sempat bikin saya bingung, saya kira `halo` di situ isi value yang mau disimpan langsung tanpa menyebut variabelnya. Ternyata bukan. `halo` di situ cuma tulisan biasa, bukan isi X, dan tidak ada yang disimpan. Baris itu cuma membuktikan `>` tanpa tujuan langsung ditolak bash.

## Tes source backup.env: 145

```
bash -c 'source ~/.config/tahfidzflow/backup.env; echo ${#NEON_URL}'
145
```

145 persis panjang alamat Neon saya, jadi bash yang masih bersih bisa membaca backup.env lewat `source`, sama seperti nanti waktu backup.sh jalan sendiri. **Langkah 2 (file rahasia) selesai.**

```
bash -c          c = command, jalankan tulisan di dalam kutip sebagai perintah di bash baru,
                 lalu bash baru itu langsung tutup. Tanpa -c, bash mengira itu nama file skrip
kutip satu       di sini sengaja, supaya bash yang sedang saya pakai tidak mengganti
                 ${#NEON_URL} duluan. Kebalikan dari kasus psql, di mana kutip satu jadi masalah
;                perintah pertama selesai, lanjut perintah berikutnya, dalam satu baris
```

`-c` di bash dan `-c` di psql singkatannya sama-sama command, tapi isinya beda: di bash perintah terminal, di psql perintah SQL.

Titik koma di bash juga beda dengan titik koma di SQL. Di bash, `;` memisahkan dua perintah. Di SQL, `;` menandai query sudah selesai. Di `psql -c` boleh tanpa titik koma, tapi kalau mengetik langsung di dalam psql, query baru jalan sesudah ada titik koma.

## backup.sh versi pertama

`nano` itu editor teks di dalam terminal. Simpan Ctrl+O lalu Enter, keluar Ctrl+X.

```
mkdir -p ~/scripts
nano ~/scripts/backup.sh
```

Isinya (tidak ada rahasia di sini, alamatnya diambil dari backup.env):

```
#!/bin/bash
set -eu

source ~/.config/tahfidzflow/backup.env

FOLDER=/mnt/d/backup-tahfidzflow
TANGGAL=$(date +%Y-%m-%d)
FILE="$FOLDER/tahfidzflow-$TANGGAL.dump"

pg_dump -Fc -d "$NEON_URL" -f "$FILE"

ls -lh "$FILE"
```

Arti tiap bagian:

```
#!/bin/bash          baris pembuka, tanda file ini dijalankan bash (#! /bin/bash pakai spasi juga jalan)
set -eu              -e berhenti begitu ada perintah yang gagal
                     -u berhenti kalau ada variabel yang belum diisi
source ...           mengisi NEON_URL dari file rahasia
$(date +%Y-%m-%d)    jalankan date, hasilnya dimasukkan ke TANGGAL
FILE="..."           nama file lengkap, misalnya tahfidzflow-2026-12-19.dump
pg_dump -Fc ...      sama dengan pg_dump Hari 5, tanpa -v supaya tidak ramai
ls -lh "$FILE"       bukti di akhir: file ada, berapa ukurannya
```

`-u` itu penting. Kalau suatu hari NEON_URL kosong, skrip langsung berhenti. Tanpa `-u`, pg_dump tetap jalan lalu mencari database di laptop, sama seperti error role azka.

### Sintaks date

`date` tanpa tambahan menampilkan tanggal dan jam lengkap. `+...` artinya "tampilkan dengan format buatanku sendiri". Setiap `%` + huruf diganti satu bagian tanggal, mirip `%s` di printf.

```
date +%Y-%m-%d    2026-12-19
%Y                tahun 4 angka (Year), 2026
%y                tahun 2 angka, 26
%m                bulan (month), 12
%d                tanggal (day), 19
%M                menit, bukan bulan (M besar)
%H                jam
-                 strip biasa, ditulis apa adanya
```

Saya kira `+` itu yang membuat tahunnya jadi 4 angka. Ternyata bukan. `+` cuma memberi tahu date "sesudah ini format buatanku". Yang membuat 4 angka itu `Y` besar. Kalau tanpa `+`, date mengira tulisan itu tanggal baru yang mau dipasang ke jam laptop, dan karena bukan tanggal, ditolak `date: invalid date '%Y-%m-%d'`.

Urutan tahun-bulan-tanggal sengaja dipakai supaya file backup berurutan rapi kalau diurutkan berdasarkan nama. Daftar lengkapnya ada di `date --help`.

### Dua kesalahan di nano

Percobaan pertama:

```
bash backup.sh
backup.sh: line 5: source: filename argument required
source: usage: source filename [arguments]
```

**1. `source` dan alamat filenya terpisah dua baris.** Bagi bash, ganti baris artinya perintahnya selesai. Jadi di baris 5 bash menjalankan `source` tanpa nama file. Satukan jadi satu baris:

```
source ~/.config/tahfidzflow/backup.env
```

**2. `ls -ls`, harusnya `ls -lh`.** Tidak error, tapi `-s` menampilkan ukuran dalam blok disk, angkanya membingungkan. `-h` itu human-readable, jadi tampil 570K.

Sesudah diperbaiki:

```
bash backup.sh
-rwxrwxrwx 1 azka azka 570K Dec 19  2026 /mnt/d/backup-tahfidzflow/tahfidzflow-2026-12-19.dump
```

**backup.sh jalan.** 570K, sama besar dengan dump Hari 5. Perintah ini cuma membaca database production, jadi aman walaupun guru sedang memakai TahfidzFlow.

`-rwxrwxrwx` artinya semua orang boleh baca, tulis, jalankan (`x` = execute). Ini bukan salah saya: `/mnt/d` itu drive D milik Windows, dan WSL di sana tidak memakai aturan izin Linux, jadi `chmod 600` pun tidak berpengaruh. Laptop ini cuma saya yang pakai, jadi untuk sekarang aman. Yang penting dump **jangan pernah** masuk GitHub atau dikirim ke orang lain, karena isinya seluruh data TahfidzFlow.

## Langkah berikutnya: pengaman -pooler (belum dicoba)

Supaya kalau suatu hari alamat di backup.env ternyata lewat pooler, skrip berhenti sebelum pg_dump jalan. Pasang di bawah baris `source`:

```
if [[ "$NEON_URL" == *-pooler* ]]; then
    echo "NEON_URL lewat pooler, backup dibatalkan"
    exit 1
fi
```

```
if ... then ... else ... fi    seperti if/else di Python, fi itu if dibalik (penutup)
[[ ... ]]                      tempat membandingkan
== *-pooler*                   ada tulisan -pooler di bagian mana pun (wildcard, * nol huruf atau lebih)
exit 1                         keluar dengan tanda gagal (0 berhasil, selain 0 gagal)
echo $?                        angka keluar dari perintah sebelumnya
```

Task Scheduler nanti membaca angka keluar ini untuk tahu backup-nya berhasil atau tidak.

## Kosakata

```
command (-c)             perintah, bash -c = jalankan tulisan ini sebagai perintah
semicolon (;)            pemisah dua perintah dalam satu baris
argument                 bahan yang diberikan ke perintah (filename argument required = nama file belum diberikan)
usage                    cara pakai yang benar, muncul kalau perintahnya salah
format                   bentuk tampilan, date +FORMAT
command substitution     $(...), jalankan perintah lalu hasilnya dipakai sebagai teks
shebang (#!)             baris pertama skrip, menunjuk program yang menjalankannya
text editor (nano)       program untuk menulis file teks di terminal
errexit (set -e)         berhenti begitu ada perintah yang gagal
nounset (set -u)         berhenti kalau ada variabel yang belum diisi
execute (x)              izin menjalankan file
exit status ($?)         angka keluar perintah, 0 berhasil, selain 0 gagal
relation                 istilah Postgres untuk tabel
```

## Yang mau dicoba

```
pengaman -pooler di backup.sh            tebak dulu dua baris bash -c (kena / aman), pasang blok if
                                         di bawah source, bash ~/scripts/backup.sh, echo $? harus 0
bukti pg_restore --list tanpa internet   matikan WiFi, pg_restore --list ... | grep Student, tebak dulu
hapus dump lama                          backup.sh cuma menyimpan beberapa file terakhir
jadwal otomatis                          Windows Task Scheduler saat login, ide shutdown otomatis menyusul
                                         (tentukan jam biasanya laptop dimatikan)
pelajaran khusus sintaks terminal        variabel, ${}, kutip satu dan dua, pipe, grep, regex lawan wildcard
Vercel rollback percobaan                malam saat tidak ada guru, lalu Manage dan promote lagi
sslmode=verify-full                      ganti di DATABASE_URL, terpisah dan hati-hati
cek angka Compute Neon                   sebulan sekali
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027
catatan bukti dampak TahfidzFlow         jumlah guru, santri, sejak kapan dipakai
```

# Hari 7 - 20 Desember (Minggu)

Pagi murojaah CS50P #14 (Grocery List), catatannya di [`cs50p/murojaah.md`](../cs50p/murojaah.md). Siang kuis #39, lalu tiga soal yang salah lagi saya buktikan langsung di terminal, pemanasan materi Hari 6, dan percobaan kutip satu lawan kutip dua di `bash -c`. Dua tes pengaman -pooler sudah dikirim tapi belum saya jalankan.

## Kuis #39

15 soal: nomor 1 sampai 4 ulangan dari kuis #38 dengan bentuk lain, 5 sampai 8 materi backup.sh Hari 6, 9 sampai 12 CS50P Week 4 dan Week 9, 13 sampai 15 kosakata. Hasilnya **9/15**.

Kutip dua di nama tabel (nomor 3) kali ini benar. Yang salah:

```
1.  pg_restore --list tidak menyambung ke database    salah tiga kali berturut-turut
2.  ${x##*/} lawan ${x%/*}                             salah dua kali
4.  bash baru tidak membawa variabel dari terminal     baris source dihapus -> NEON_URL: unbound variable
10. __name__ di file yang di-import                    isinya nama filenya sendiri, "sayings"
                                                       "__main__" cuma untuk file yang dijalankan langsung
11. generator                                          sekali pakai: [0, 1, 2] lalu [], tanpa error
14. terbuai rasa aman palsu                            lulled into a false sense of security
                                                       lulled dari lullaby, lagu nina bobo
```

Karena nomor 1, 2, 4 salah lagi, ketiganya saya buktikan sendiri di terminal. Tebak dulu, baru Enter.

## A. pg_restore --list dengan WiFi mati

Pertama saya salah ketik `cd` di depan nama file dump, keluar `Not a directory`. `cd` itu change directory, cuma untuk pindah folder. Sesudah diganti:

```
pg_restore --list backup-tahfidzflow/tahfidzflow-2026-12-19.dump | grep Student
```

WiFi mati, tapi daftarnya **tetap keluar**, 14 baris:

```
TABLE dan TABLE DATA    1 + 1
CONSTRAINT pkey         1
INDEX                   8 (termasuk fullName_trgm dan nisn_key)
FK CONSTRAINT           3 (academicClassId, classGroupId, teacherId)
```

Terbukti: `--list` cuma membaca daftar isi file dump di laptop, Neon sama sekali tidak disambung. Seperti membuka daftar surat di belakang mushaf, mushafnya tidak dibaca.

## B. ${x##*/} lawan ${x%/*}

```
x="/mnt/d/backup-tahfidzflow/tahfidzflow-2026-12-19.dump"
echo "${x##*/}"     tahfidzflow-2026-12-19.dump
echo "${x%/*}"      /mnt/d/backup-tahfidzflow
```

Jembatan ingatannya dari keyboard: `#` (Shift+3) ada di **kiri** `$`, `%` (Shift+5) di **kanan** `$`. Jadi `#` membuang dari depan, `%` membuang dari belakang.

```
##*/    buang dari depan sepanjang mungkin sampai / terakhir    sisa nama file
%/*     buang dari belakang sesingkat mungkin mulai / terakhir  sisa folder
```

Sempat lupa kutip penutup di `echo "${x##*/}`, muncul `>` (bash menunggu kutipnya ditutup). Keluar pakai Ctrl+C.

## C. bash baru tidak membawa variabel

```
COBA=halo
echo "${COBA}"                    halo
bash -c 'set -u; echo "$COBA"'    bash: line 1: COBA: unbound variable
```

Saya bingung, kok unbound variable, padahal COBA jelas ada isinya. Ternyata `COBA=halo` cuma tersimpan di bash yang sedang saya pakai. `bash -c` membuka bash baru yang masih bersih, dan variabel biasa tidak ikut terbawa. Ibarat catatan di papan tulis kelas saya, kelas sebelah tidak bisa melihatnya.

`set -u`: u itu unset (belum diisi), nama panjangnya nounset. Bash langsung berhenti dengan error kalau ada variabel yang dipakai tapi belum diisi. Tanpa `-u`, bash diam saja dan mencetak baris kosong.

Lalu saya coba sendiri:

```
export COBA
bash -c 'set -u; echo "$COBA"'    halo
```

Oh iya, ternyata keluar. `export` artinya variabel ini ikut dibawa ke bash baru. Tapi:

```
export cuma selama terminal itu terbuka    terminal ditutup, COBA hilang
NEON_URL sengaja tidak di-export           kalau di-export, alamat rahasia ikut ke setiap program
                                           yang dijalankan dari terminal itu
backup.sh tetap pakai source               nanti dijalankan Task Scheduler di terminal baru,
                                           jadi dia mengisi NEON_URL sendiri dari backup.env
```

## Pemanasan materi Hari 6

```
1. bash -c dan kutip satu di tes source      setengah  (c = command benar, alasan kutip satu keliru)
2. date +%Y-%m-%d                            benar
3. titik koma ; di bash dan di SQL           setengah  (SQL tidak saya jawab)
4. -rwxrwxrwx di /mnt/d                      salah
5. --no-privileges dan role "azka"           salah / setengah
```

**Nomor 1.** Saya jawab kutip satu dipakai karena "itu satu perintah". Yang benar: supaya bash yang sedang saya pakai tidak mengganti `${#NEON_URL}` duluan. Di bash luar NEON_URL belum diisi, jadi kalau kutip dua, yang sampai ke bash baru sudah jadi `echo 0`. Ini saya buktikan di percobaan berikutnya.

**Nomor 3.** Saya tulis "titik dua", maksudnya titik koma. Di bash: perintah selesai, lanjut perintah berikutnya. Di SQL: query sudah selesai. Di `psql -c` boleh tanpa titik koma, tapi kalau mengetik langsung di dalam psql, query baru jalan sesudah ada titik koma.

**Nomor 4.** Saya kira karena saya tidak memasang chmod 600. Bukan. `/mnt/d` itu drive D milik Windows, WSL tidak memakai aturan izin Linux di sana, jadi chmod 600 pun tidak berpengaruh. `rwx` = read, write, execute (baca, tulis, jalankan), bukan cuma read and write.

**Nomor 5.** Saya ingatnya `--no-privileges` itu "diberikan hak admin". Kebalikannya: aturan hak akses (GRANT) dari backup **tidak** disalin, karena itu aturan milik akun Neon yang tidak bisa dipasang di database percobaan. Ini sudah ketiga kalinya saya keliru. Untuk role azka, saya benar bahwa psql mencari di laptop dengan nama azka, tapi penyebabnya kurang: kutip satu membungkus `$LATIHAN_URL`, bash tidak mengganti isinya, jadi psql tidak dapat alamat sama sekali.

## Kutip dua lawan kutip satu di bash -c

Percobaan pertama, tanpa `X=luar` dulu:

```
bash -c "X=dalam; echo $X"     (baris kosong)
bash -c 'X=dalam; echo $X'     dalam
```

Awalnya saya kira yang kutip dua kosong karena bash-nya baru, jadi tidak bisa mengambil isi dari luar. Lalu saya tanya: kan X-nya ada value-nya, dalam? Ternyata masalahnya **urutan**:

```
1. bash luar membaca seluruh tulisan di dalam kutip dua lebih dulu,
   lalu mengganti setiap $X dengan isi X miliknya sendiri
   (saat itu X=dalam belum jalan, karena baru akan jalan di bash baru)
2. X milik bash luar kosong, jadi $X diganti kosong
3. bash baru menerima X=dalam; echo   ->  X memang diisi dalam, tapi echo sudah tidak punya $X
```

Ibarat surat yang titik-titiknya sudah diisi pengirim sebelum dikirim. Penerima tidak bisa mengisinya lagi.

Pembuktiannya:

```
X=luar
bash -c "X=dalam; echo $X"     luar
bash -c 'X=dalam; echo $X'     dalam
```

Kesimpulan saya sendiri: kalau variabelnya terdeklarasikan sebelumnya, kutip dua mengambil isi value dari variabel di luar itu. Kutip satu mengambil isi value yang ada di dalam perintah bash baru tersebut. Kalau belum terdeklarasikan dan pakai kutip dua, hasilnya string kosong.

```
kutip dua    $X diisi bash luar dengan X milik bash luar, sebelum bash baru dibuka
kutip satu   $X dikirim apa adanya, bash baru yang mengisinya dengan X miliknya sendiri
```

Itu juga alasan tes `bash -c 'source backup.env; echo ${#NEON_URL}'` sengaja pakai kutip satu: kalau kutip dua, yang keluar 0, bukan 145.

## Pengaman -pooler: dua tes, belum dijalankan

Alamat contoh, bukan alamat asli. Tebak dulu keluar `kena` atau `aman`:

```
bash -c 'X="postgresql://u@ep-contoh-pooler.neon.tech/db"; if [[ "$X" == *-pooler* ]]; then echo kena; else echo aman; fi'
bash -c 'X="postgresql://u@ep-contoh.neon.tech/db"; if [[ "$X" == *-pooler* ]]; then echo kena; else echo aman; fi'
```

`*-pooler*` artinya ada tulisan -pooler di bagian mana saja. `*` di sini wildcard yang sama dengan di `${x##*/}`. Di sini kutip satu di luar dan kutip dua di dalam sengaja, supaya `$X` diisi oleh bash baru.

## Kosakata

```
export                     bawa variabel ke program (bash) yang dijalankan dari terminal ini
unbound variable           variabel dipakai padahal belum pernah diisi
unset / nounset (set -u)   belum diisi / berhenti kalau ada variabel yang belum diisi
child process              program baru yang dibuka dari terminal, misalnya bash -c
change directory (cd)      pindah folder
Not a directory            cd diberi nama file, bukan folder
wildcard (*)               apa saja, nol huruf atau lebih
lulled into a false        terbuai rasa aman palsu (lulled dari lullaby)
  sense of security
defer to                   menyerahkan keputusan kepada (yang lebih tahu)
generator                  penghasil nilai satu per satu, sekali pakai
```

## Yang mau dicoba

```
pengaman -pooler di backup.sh            jalankan dua tes bash -c di atas (tebak dulu kena / aman),
                                         pasang blok if di bawah source, bash ~/scripts/backup.sh,
                                         echo $? harus 0
hapus dump lama                          backup.sh cuma menyimpan beberapa file terakhir
jadwal otomatis                          Windows Task Scheduler saat login, ide shutdown otomatis menyusul
                                         (tentukan jam biasanya laptop dimatikan)
pelajaran khusus sintaks terminal        variabel, ${}, kutip satu dan dua, pipe, grep, regex lawan wildcard
Vercel rollback percobaan                malam saat tidak ada guru, lalu Manage dan promote lagi
sslmode=verify-full                      ganti di DATABASE_URL, terpisah dan hati-hati
cek angka Compute Neon                   sebulan sekali
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027
catatan bukti dampak TahfidzFlow         jumlah guru, santri, sejak kapan dipakai
```

# Hari 8 - 21 Desember (Senin)

Pagi kuis #40, percobaan generator di Python, lalu pemanasan materi Hari 7. Sesudah itu backup.sh saya lengkapi: pengaman -pooler, lalu baris hapus dump lama. Terakhir backup.sh saya jalankan dari PowerShell, dan langkah membuat task di Task Scheduler sudah dikirim. Hasil task-nya belum saya cek.

## Kuis #40

16 soal: nomor 1 sampai 7 ulangan dari kuis #39 dengan bentuk lain, 8 sampai 10 materi Hari 7, 11 sampai 14 CS50P Week 0 dan Week 5, 15 dan 16 kosakata. Hasilnya **11/16**, naik dari 9/15 kemarin.

Lima ulangan kali ini benar: `pg_restore --list`, `${x%/*}`, `source`, `__name__` saat di-import, dan lulled. Yang salah:

```
4.  "Student" di SQL          Postgres mengecilkan nama tabel yang tidak dikutip dua,
                              jadi yang dicari "student". Tulisnya FROM "Student".
                              Kutip satu di SQL = teks biasa, bukan nama tabel
6.  generator dan sum          6 lalu 0. sum pertama menghabiskan 0, 2, 4,
                              sum kedua ketemu generator kosong, tanpa error (salah dua kali berturut)
10. echo $? sesudah berhasil  0. Di terminal 0 = berhasil, angka lain = gagal,
                              kebalikan True/1 di Python. Berhasil cuma satu macam, gagal banyak macam
11. print tanpa return         25 lalu None. 25 cuma tampil di layar (side effect),
                              square tidak menyerahkan apa-apa, jadi number = None
12. sep dan end                halo,-parhan!  sep="-" mengganti spasi antar argumen,
                              end="" menghapus enter di akhir
```

Nomor 11 itu ibarat santri yang membaca hafalan keras-keras, tapi buku mutaba'ahnya tidak diserahkan. Ustadz dengar, tapi catatannya kosong.

## Percobaan generator

Karena generator salah dua kuis berturut-turut, saya buktikan di `python3`:

```
g = (n * 2 for n in range(3))
print(sum(g))      6
print(sum(g))      0
```

Saya sempat bingung, n itu isinya apa, yang 3 itu bukan? Terus saya kira range(3) artinya berputar 3 kali. Ternyata berputar 3 kali itu benar, tapi n bukan 3. n itu angka giliran yang sedang jalan:

```
range(3)       0, 1, 2   (mulai 0, angka 3-nya sendiri tidak ikut)
putaran 1      n = 0   ->  0 * 2 = 0
putaran 2      n = 1   ->  1 * 2 = 2
putaran 3      n = 2   ->  2 * 2 = 4
sum            0 + 2 + 4 = 6
```

Yang saya pahami selama ini cuma generator pakai `yield`. Ternyata bentuk dalam kurung biasa ini juga generator, namanya generator expression, versi pendek dari:

```
def kali_dua():
    for n in range(3):
        yield n * 2

g = kali_dua()
```

Cara bacanya dari kanan: untuk setiap n di range(3), serahkan n * 2. Lalu saya coba ganti jadi kurung siku:

```
g = [n * 2 for n in range(3)]
print(sum(g))      6
print(sum(g))      6
```

Oke, betul. Kalau kurung siku, masih bisa terulang, itu list, bukan generator. Generator pakai kurung biasa.

```
[ ... for ... ]    list comprehension     isinya [0, 2, 4] disimpan semua, bisa dipakai berkali-kali
( ... for ... )    generator expression   angkanya dibuat satu per satu saat diminta, habis sekali pakai
```

Generator itu seperti antrean setoran: begitu tiga santri sudah maju, antreannya habis. Dipanggil lagi, tidak ada yang maju, jumlahnya 0, bukan error. Gunanya generator justru hemat memori: list menyimpan semua angka sekaligus, generator cuma membuat satu angka saat diminta. Untuk range(3) tidak terasa, tapi untuk jutaan baris data bedanya besar.

## Pemanasan materi Hari 7

```
1. kutip dua lawan kutip satu di bash -c     setengah
2. export, kenapa NEON_URL tidak di-export    benar
3. set -u dan unbound variable                setengah
4. --no-privileges                            BENAR, pertama kali sesudah tiga kali keliru
5. -rwxrwxrwx di /mnt/d dan ; di SQL          /mnt/d benar, titik koma setengah
```

**Nomor 1.** Saya jawab "yang mengisi masing-masing adalah kutip 1 dan kutip 2". Yang benar: kutip cuma menentukan **siapa** yang mengisi `$X`. Kutip dua: bash luar yang mengisi, dengan X miliknya sendiri, sebelum bash baru dibuka. Kutip satu: bash baru yang mengisi.

**Nomor 3.** u = unset, itu benar. Tapi saya jawab unbound muncul "ketika value-nya kosong". Ternyata bukan. Unbound artinya variabelnya **belum pernah diisi sama sekali**. Variabel yang diisi kosong masih dianggap ada. Langsung saya buktikan:

```
bash -c 'set -u; X=""; echo "[$X]"'    []
bash -c 'set -u; echo "[$Y]"'           bash: line 1: Y: unbound variable
```

Kurung siku `[ ]` di dalam echo itu cuma supaya kelihatan isinya kosong.

**Nomor 5.** Untuk `/mnt/d` intinya benar: folder itu milik Windows, WSL tidak memakai aturan izin Linux di sana, jadi chmod tidak berpengaruh. Untuk titik koma, saya menjawab arti di bash lagi (selesai perintah 1, lanjut perintah berikutnya). Di SQL artinya **query sudah selesai**. Kalau mengetik langsung di dalam psql tanpa titik koma, Enter tidak menjalankan apa-apa, psql menunggu sampai ada titik koma.

## Pengaman -pooler

Sebelum menebak, saya minta dijelaskan dulu: itu alamat apa, if itu apa, yang dibandingkan apa.

Neon memberi dua macam alamat untuk database yang sama:

```
pooled (ada -pooler di host)   lewat "loket antrean" yang membagi sambungan ke banyak pengguna
                               cocok untuk aplikasi web seperti TahfidzFlow di Vercel
direct (tanpa -pooler)          sambungan langsung ke database
                               ini yang dibutuhkan pg_dump, karena butuh satu sambungan utuh
                               dari awal sampai akhir
```

Kalau suatu hari NEON_URL di backup.env tidak sengaja terisi alamat pooled, pg_dump bisa gagal atau hasilnya tidak beres. Pengaman ini mencegahnya.

```
if       kalau
[[ ]]    tempat syarat yang diperiksa
"$X" == *-pooler*    bandingkan isi X dengan pola: apa saja, ada -pooler, apa saja
then     jalan kalau cocok
else     jalan kalau tidak cocok
fi       if dibalik, tanda blok if selesai
```

Mirip `if "-pooler" in x:` di Python. Tebakan saya: yang pertama kena, yang kedua aman. Hasilnya:

```
bash -c 'X="postgresql://u@ep-contoh-pooler.neon.tech/db"; if [[ "$X" == *-pooler* ]]; then echo kena; else echo aman; fi'
kena
bash -c 'X="postgresql://u@ep-contoh.neon.tech/db"; if [[ "$X" == *-pooler* ]]; then echo kena; else echo aman; fi'
aman
```

Empat tebakan (dua -pooler, dua set -u) benar semua. Lalu saya tanya: kalau mau ada perbandingan di terminal harus pakai kurung siku dua ya? Ternyata ada tiga macam:

```
[[ ]]    untuk teks, bisa pakai pola *, paling aman di bash (ini yang dipakai di backup.sh)
[ ]      versi lama, masih sering ada di skrip orang, tidak mengerti pola *,
         gampang error kalau variabelnya kosong
(( ))    khusus angka, misalnya if (( jumlah > 3 )); then
```

Spasi di dalam kurungnya wajib. `[["$X" == *-pooler*]]` tanpa spasi akan error.

### Memasang di backup.sh

Pertama saya tulis blok if-nya satu baris tanpa titik koma, dan itu salah. Kalau ditulis satu baris, tiap perintah wajib dipisah titik koma. Tanpa titik koma, bash menganggap `exit 1 fi` cuma lanjutan teks yang dicetak echo, lalu mengeluh `fi`-nya tidak ada. Yang benar empat baris, tepat di bawah `source`:

```
if [[ "$NEON_URL" == *-pooler* ]]; then
    echo "NEON_URL lewat pooler, backup dibatalkan"
    exit 1
fi
```

Harus di bawah `source`, karena NEON_URL baru terisi sesudah `source`. Kalau di atasnya, `set -u` langsung berhenti dengan unbound variable. `exit 1` = keluar dengan tanda gagal, jadi pg_dump tidak sempat jalan.

Saya tanya, di sini nggak perlu indentasi kan? Betul, di bash indentasi tidak wajib, beda dengan Python. Yang menentukan blok adalah `then` dan `fi`. Tapi tetap dibiasakan pakai indentasi supaya kelihatan baris mana yang di dalam if.

### Perintah panjang jadi beberapa baris di terminal

Saya juga tanya, kalau di terminal mau dibuat multiline supaya rapi tapi tetap dianggap satu perintah, gimana? Ada dua cara:

```
\ di akhir baris        "belum selesai, lanjut ke baris bawah"
                        harus karakter paling akhir, spasi sesudahnya memutus sambungan
kutip dibiarkan terbuka  Enter tidak menjalankan apa-apa, terminal menampilkan > dan menunggu
                        di dalam kutip, ganti baris berfungsi sama seperti titik koma
```

Di dalam file skrip tidak butuh dua-duanya, cukup Enter, karena bash membaca file baris per baris dan tahu if belum selesai sampai ketemu `fi`.

### Hasil

```
bash ~/scripts/backup.sh                                      570K tahfidzflow-2026-12-21.dump
echo $?                                                       0
tes alamat contoh pooler (bash -c dengan blok if yang sama)   NEON_URL lewat pooler, backup dibatalkan
                                                              tanpa "lanjut ke pg_dump"
echo $?                                                       1
```

Terbukti di dua arah. Angka 1 itu nanti penting untuk Task Scheduler: dari situ kelihatan backup gagal walaupun tidak ada yang menonton terminalnya.

## Hapus dump lama

Supaya drive D tidak penuh begitu backup jalan tiap hari, backup.sh cuma menyimpan **7 dump terbaru** (kira-kira seminggu).

Satu hal penting: `rm` di terminal tidak lewat Recycle Bin, termasuk di `/mnt/d`. File yang terhapus langsung hilang. Makanya saya latihan dulu melihat daftarnya, tanpa menghapus:

```
ls -1r backup-tahfidzflow/*.dump                 21, 19, 18 (terbaru di atas)
ls -1r backup-tahfidzflow/*.dump | tail -n +8    (kosong)
ls -1r backup-tahfidzflow/*.dump | tail -n +2    19 dan 18
```

Saya minta singkatan Inggrisnya supaya paham:

```
ls         list, daftar isi folder
-1         one, satu file per baris (angka satu, bukan huruf l)
-r         reverse, urutan dibalik
tail       ekor, bagian belakang daftar (pasangannya head, kepala)
-n         number of lines, jumlah baris
|          pipe, hasil kiri dioper ke kanan
```

Nama file pakai tanggal, jadi urutan nama = urutan tanggal. Dibalik, yang terbaru di paling atas. Kalau ada 10 dump tanggal 12 sampai 21:

```
tail -n 8      8 baris terakhir, baris 3 sampai 10
tail -n +8     mulai baris ke-8 sampai habis, baris 8, 9, 10 = tanggal 14, 13, 12
               = semua kecuali 7 teratas, itu yang nanti dihapus
```

Sekarang baru ada 3, jadi `+8` kosong.

### Baris hapusnya

Ditaruh paling bawah backup.sh, sesudah `ls -lh "$FILE"`:

```
ls -1r "$FOLDER"/tahfidzflow-*.dump | tail -n +8 | xargs -r rm -v --
```

```
"$FOLDER"/...    path lengkap /mnt/d/backup-tahfidzflow
                 tadi path pendek jalan karena saya sedang di /mnt/d,
                 Task Scheduler tidak mulai dari /mnt/d
* di luar kutip   kalau di dalam kutip, bash mencari file yang namanya benar-benar ada bintangnya
xargs            extended arguments, daftar dari pipe dijadikan bahan untuk perintah berikutnya
xargs -r         --no-run-if-empty, kalau daftarnya kosong rm tidak dijalankan sama sekali
rm -v            verbose, sebutkan setiap file yang dihapus
--               tanda opsi sudah selesai, sesudahnya semua nama file
```

Tanpa `-r`, waktu daftarnya kosong, `rm` tetap jalan tanpa nama file dan error `rm: missing operand`. Karena ada `set -e`, skrip berhenti dengan tanda gagal padahal backup-nya berhasil.

Saya sempat mengira `-r` di xargs itu reverse. Bukan. Huruf opsi itu milik masing-masing perintah, bukan aturan umum bash:

```
ls -r       reverse, urutan dibalik
xargs -r    no run if empty
rm -r       recursive, hapus folder beserta seluruh isinya (berbahaya, tidak dipakai)
```

Kalau ragu arti sebuah huruf: `man xargs` (keluar dengan `q`) atau `xargs --help`.

Dipasang sesudah pg_dump, jadi dengan `set -e` dump lama baru dihapus kalau dump baru sudah berhasil. Ibarat santri yang baru boleh menghapus papan tulis setelah hafalannya disetor.

Saya juga tanya, echo harus pakai kutip nggak sih? Tidak harus untuk kata biasa, echo mencetak semua argumen dipisah satu spasi. Kutip baru wajib kalau ada karakter yang punya arti khusus bagi bash:

```
spasi berlebih    echo halo     dunia      ->  halo dunia (spasinya disatukan)
bintang           echo *.dump              ->  diganti daftar file yang cocok
variabel          echo "$FILE"             ->  aman walau isinya ada spasi
; dan #           echo a; b                ->  dua perintah, # = awal komentar
```

Kebiasaan yang aman: kalau ragu, pakai kutip.

### Hasil

```
bash ~/scripts/backup.sh                         570K tahfidzflow-2026-12-21.dump
echo $?                                          0
ls -1r backup-tahfidzflow/tahfidzflow-*.dump     21, 19, 18 (tetap 3)
```

Tidak ada yang terhapus, karena syaratnya dari urutan 8 ke bawah, jadi 7 terbaru masih dipertahankan, dan karena baru ada 3 file, tiga-tiganya masih muncul. Baris hapusnya tetap jalan, tapi daftarnya kosong, jadi `xargs -r` tidak menjalankan `rm`, dan `echo $?` tetap 0.

Kecil saja: tadi `ls -lh` menampilkan jam (07:46), sekarang menampilkan tahun (2026). `ls` menampilkan tahun kalau waktu file sedikit lebih maju dari jam laptop. Di drive Windows, WSL kadang mencatat waktunya selisih beberapa detik. Isi dump tidak terpengaruh.

Sekarang backup.sh sudah lengkap:

```
#!/bin/bash
set -eu
source ~/.config/tahfidzflow/backup.env      isi NEON_URL dari file rahasia
if [[ ... *-pooler* ]] ... exit 1 ... fi      pengaman alamat pooler
FOLDER, TANGGAL, FILE                         nama dump bertanggal
pg_dump -Fc ...                               dump
ls -lh "$FILE"                                bukti ukuran
ls -1r ... | tail -n +8 | xargs -r rm -v --   simpan 7 terbaru
```

## Task Scheduler

Task Scheduler itu program Windows, bukan Linux, jadi dia harus lewat `wsl.exe`. Sebelum membuat task, dipastikan dulu Windows bisa menjalankan skripnya.

```
wsl.exe -l -v
  NAME            STATE           VERSION
* Ubuntu-24.04    Running         2
```

`-l` = list, `-v` = verbose, tanda `*` = distro default. Saya menjalankannya dari terminal Ubuntu, dan tetap jalan, karena dari WSL Linux boleh memanggil program Windows seperti `wsl.exe`. Tapi langkah berikutnya dikerjakan di **PowerShell**, karena dari situlah nanti Task Scheduler menjalankannya.

```
wsl.exe -d Ubuntu-24.04 -- bash /home/azka/scripts/backup.sh
-rwxrwxrwx 1 azka azka 570K Dec 21 10:57 /mnt/d/backup-tahfidzflow/tahfidzflow-2026-12-21.dump
```

```
-d Ubuntu-24.04    distribution, distro mana yang dipakai
--                 sesudah ini, semuanya perintah untuk Linux
/home/azka/...     path lengkap, karena ~ itu singkatan khas bash
$LASTEXITCODE      angka keluar perintah terakhir, versi PowerShell dari echo $?
                   ($? di PowerShell cuma True/False, bukan angka)
```

Windows sudah bisa menjalankan backup.sh, buktinya dump 570K jam 10.57. Tapi `$LASTEXITCODE` saya ketik di baris yang sama, jadi PowerShell mengira itu bahan tambahan untuk backup.sh, dan angkanya tidak tampil. Harusnya diketik di baris sendiri.

### Pemicunya berubah

Rencana awal pemicunya "saat login", karena dulu laptop dimatikan tiap malam. Sekarang laptop saya pakai sleep lagi (WiFi aman sejauh ini), dan bangun dari sleep **tidak dihitung login**. Laptop yang kelihatan mati sendiri sesudah sleep lama itu kemungkinan besar masuk hibernate: Windows memindahkan laptop dari sleep ke hibernate sesudah beberapa jam, pekerjaan disimpan ke disk lalu laptop benar-benar mati.

```
sleep        pekerjaan di RAM, masih butuh listrik
hibernate    pekerjaan disimpan ke disk, laptop mati, aplikasi muncul lagi saat dinyalakan
```

Rencana baru:

```
pemicu          Daily 06:30
kalau terlewat  Settings: Run task as soon as possible after a scheduled start is missed
                (laptop sedang sleep/mati di jam itu -> backup jalan begitu laptop menyala)
tidak dipakai   On workstation unlock, bisa jalan berkali-kali sehari dan tiap kali
                membangunkan Neon dari scale to zero
```

Kenapa 06.30: jam 5 belum pasti laptop nyala, jam 6 pasti. Setengah jam sesudahnya memberi waktu WiFi tersambung dulu (kalau WiFi belum tersambung, pg_dump gagal). Guru mulai memasukkan nilai sekitar jam 7, jadi dump jam 06.30 isinya data lengkap kemarin. Kalau jalan dua kali sehari pun aman, file kedua cuma menimpa dump hari itu karena namanya pakai tanggal.

Langkah Create Task (bukan Create Basic Task, karena tab Conditions dan Settings-nya tidak lengkap):

```
General      Name: Backup TahfidzFlow, biarkan "Run only when user is logged on"
Triggers     On a schedule, Daily, 06:30:00, every 1 days
Actions      Start a program: wsl.exe
             Add arguments: -d Ubuntu-24.04 -- bash /home/azka/scripts/backup.sh
Conditions   HAPUS centang "Start the task only if the computer is on AC power"
             centang "Start only if the following network connection is available: Any connection"
Settings     centang "Run task as soon as possible after a scheduled start is missed"
```

Centang AC power aktif dengan sendirinya. Kalau tidak dihapus, task diam-diam tidak jalan setiap kali laptop pakai baterai, dan Task Scheduler tidak memberi tahu apa-apa.

Tesnya: klik kanan task, **Run**, tunggu, F5. Kolom Last Run Result harus "The operation completed successfully. (0x0)", angka 0 yang sama dengan `$LASTEXITCODE`. Ini belum saya laporkan hasilnya.

## Kosakata

```
pooled connection         sambungan lewat pooler (loket antrean bersama)
direct connection         sambungan langsung ke database
pattern                   pola, misalnya *-pooler*
exit code / exit status   angka keluar perintah, 0 = berhasil
generator expression      ( ... for ... ), generator versi pendek
list comprehension        [ ... for ... ], list versi pendek
side effect               efek samping, misalnya print menampilkan ke layar
reverse                   dibalik (ls -r)
recursive                 sampai ke dalam-dalamnya (rm -r)
verbose                   banyak omong, sebutkan semuanya (-v)
extended arguments        xargs, daftar dijadikan bahan perintah
operand                   bahan yang dikerjakan perintah (rm: missing operand)
no run if empty           jangan jalan kalau kosong (xargs -r)
distribution (distro)     versi Linux yang dipasang, di sini Ubuntu-24.04
hibernate                 tidur dalam, isi disimpan ke disk lalu mati
scheduled start missed    jadwal mulai yang terlewat
AC power                  listrik dari charger (bukan baterai)
```

## Yang mau dicoba

```
cek task Backup TahfidzFlow              $LASTEXITCODE di baris sendiri (harus 0), task dibuat
                                         sesuai langkah di atas, klik kanan Run, F5,
                                         Last Run Result harus 0x0, cek jam dump baru
cek backup jalan sendiri                 besok pagi sesudah 06.30: ada dump bertanggal hari itu
log backup ke file                       supaya kalau gagal saat tidak ada yang menonton,
                                         pesannya tersimpan (2>&1)
pelajaran khusus sintaks terminal        variabel, ${}, kutip satu dan dua, pipe, grep, regex lawan wildcard
Vercel rollback percobaan                malam saat tidak ada guru, lalu Manage dan promote lagi
sslmode=verify-full                      ganti di DATABASE_URL, terpisah dan hati-hati
cek angka Compute Neon                   sebulan sekali
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027
catatan bukti dampak TahfidzFlow         jumlah guru, santri, sejak kapan dipakai
```

# Hari 9 - 22 Desember (Selasa)

Hari yang panjang, sekitar 3 jam, dicicil dari subuh sampai malam. Pagi kuis #41, percobaan, dan pemanasan materi Hari 8. Lalu task Task Scheduler yang ternyata kemarin belum saya buat, sekarang dibuat dan terbukti jalan. Siang sampai malam backup.sh saya tambah log ke file, dites dua arah (berhasil dan WiFi mati), terakhir latihan grep untuk membaca log-nya. Dengan ini backup otomatis sudah lengkap, tinggal bukti jalan sendiri besok pagi.

## Kuis #41

17 soal: nomor 1 sampai 11 ulangan dari kuis #40 dan #39, 12 sampai 14 CS50P Week 1 dan Week 6 plus satu dari Hari 8, 15 sampai 17 kosakata. Hasilnya **11/17**.

Tujuh ulangan sekarang benar, termasuk generator yang kemarin salah dua kali berturut: generator dengan max lalu list, sep untuk baris CSV, end untuk baris file, `pg_restore --list`, `${x##*/}`, `__name__` saat dijalankan langsung, dan lulled. Yang salah:

```
1.  FROM "Student"        sudah tiga kali salah. Tanpa kutip dua, Postgres mengecilkan
                          jadi student. Kutip satu di dalam SQL = teks, bukan nama tabel
3.  echo $? sesudah ls    2, bukan 0. ls gagal, jadi angkanya bukan 0. 0 cuma untuk berhasil
    gagal
4.  is_even pakai print   True lalu ganjil. is_even cuma print, tidak return,
                          jadi if menerima None, dan None dianggap false
9.  source lalu bash -c   0. source cuma mengisi bash yang sedang dipakai. bash -c membuka
                          bash baru yang bersih, NEON_URL tidak di-export
14. bintang di kutip      di dalam kutip, * cuma huruf biasa. Tulisnya "$FOLDER"/*.dump
15. operand               bahan yang dikerjakan perintah, untuk rm bahannya nama file
```

Sebelum selesai, saya sempat tanya arti `max` di soal 2: max mengembalikan nilai paling besar, jadi dia harus melihat semua isi generator sampai habis. Makanya list sesudahnya kosong.

## Percobaan untuk nomor 1, 3, 9, 14

Empat salah itu saya buktikan langsung di terminal. Dua baris psql cuma membaca (SELECT), data guru tidak berubah.

```
ls /mnt/d/folder-tidak-ada; echo $?                    2
ls -1 "/mnt/d/backup-tahfidzflow/*.dump"               cannot access '.../*.dump'
ls -1 /mnt/d/backup-tahfidzflow/*.dump                 3 dump (18, 19, 21)
source ~/.config/tahfidzflow/backup.env
echo ${#NEON_URL}                                      145
bash -c 'echo ${#NEON_URL}'                            0
psql "$NEON_URL" -c 'SELECT count(*) FROM Student;'    relation "student" does not exist
psql "$NEON_URL" -c 'SELECT count(*) FROM "Student";'  255
```

Pesan error baris Student itu bukti paling jelas untuk nomor 1: yang dicari `"student"` huruf kecil, padahal tabelnya `Student`. Angka 255 sama dengan jumlah santri waktu latihan restore.

## Pemanasan materi Hari 8

```
1. kenapa pg_dump butuh alamat direct        belum tepat
2. blok if di bawah source, exit 1           setengah, exit 1 terbalik
3. tail -n +8 dan xargs -r                   setengah
4. centang AC power di Task Scheduler        lupa
5. titik koma ; di SQL                       BENAR, pertama kali sesudah dua kali setengah
```

**Nomor 1.** Saya jawab "supaya datanya tidak bertabrakan". Bukan itu. Alamat -pooler lewat "loket antrean" yang membagi sambungan ke banyak pengguna, cocok untuk aplikasi web. pg_dump butuh satu sambungan utuh dari awal sampai akhir, jadi harus lewat alamat direct.

**Nomor 2.** Bagian source benar: NEON_URL baru terisi sesudah source. Yang kurang: kalau if ditaruh di atasnya, `set -u` langsung berhenti dengan unbound variable. Lalu exit 1 saya kira "menandakan bahwasanya dia berhasil". Terbalik. `exit 1` = keluar dengan tanda **gagal**, pg_dump tidak sempat jalan, dan Task Scheduler membaca angka 1 itu sebagai backup gagal. Ini kesalahan yang sama dengan nomor 3 di kuis.

**Nomor 3.** Kurang dua hal. `ls -1r` membuat dump terbaru di paling atas, lalu `tail -n +8` artinya mulai baris ke-8 sampai habis, jadi baris 1 sampai 7 (tujuh terbaru) aman. Lalu saya kira tanpa `-r`, xargs "nggak ngasih tahu apa-apa". Ternyata dia tidak diam: rm tetap dijalankan tanpa nama file, error `missing operand`, lalu karena `set -e` skrip berhenti dengan tanda gagal padahal dump-nya sudah jadi.

**Nomor 4.** Centang "Start the task only if the computer is on AC power" aktif dengan sendirinya. Kalau tidak dihapus, setiap kali laptop pakai baterai task diam-diam tidak jalan, dan Task Scheduler tidak memberi tahu apa-apa.

Nomor 2 dan 3 saya buktikan, semuanya aman, tidak ada file yang dihapus:

```
seq 21 -1 12 | tail -n +8           14 13 12
printf '' | xargs rm -v --; echo $?      rm: missing operand, 123
printf '' | xargs -r rm -v --; echo $?   0
bash -c 'exit 1'; echo $?           1
```

Saya tanya dulu `seq` dan `printf ''` itu apa:

```
seq 21 -1 12    sequence, deret: mulai 21, turun 1 tiap baris, berhenti di 12 (10 angka)
                anggap saja tanggal 10 dump yang sudah diurutkan ls -1r, tanpa menyentuh file asli
|               hasil kiri tidak tampil di layar, diserahkan ke perintah kanan sebagai bahan
printf ''       cetak tulisan kosong, jadi yang diserahkan ke xargs tidak ada isinya
                sama dengan keadaan sekarang: dump saya baru 3, tail -n +8 keluar kosong
```

Hasilnya `14 13 12`: tiga dump paling lama, tujuh terbaru (21 sampai 15) aman. Angka 123 itu kode milik xargs sendiri, artinya "perintah yang saya jalankan gagal". Bukan 1, tapi yang penting bukan 0, dan itu cukup untuk menghentikan skrip lewat `set -e`. Makanya `-r` wajib.

## Task Scheduler: dibuat dan terbukti

Pagi ini saya kira task-nya sudah ada. Ternyata kemarin saya baru sampai diskusi soal jam 06.30, belum sempat menjalankan langkah-langkahnya. Jadi dibuat sekarang, persis langkah Create Task di Hari 8 (Daily 06:30, wsl.exe dengan arguments, AC power dihapus, network Any connection, run after missed).

Lalu klik kanan task, Run, F5:

```
Name              Backup TahfidzFlow
Created           22 Des 07:00:21
Last Run Time     22 Des 07:04:03
Last Run Result   The operation completed successfully. (0x0)
Next Run Time     23 Des 06:30
ls -lh            tahfidzflow-2026-12-22.dump 570K jam 07:04
```

Jam dump 07:04 sama persis dengan waktu saya menekan Run, jadi yang membuat dump itu memang Task Scheduler. 0x0 itu angka 0 yang sama dengan `$LASTEXITCODE` dan `echo $?`, jadi cek `$LASTEXITCODE` di baris sendiri saya anggap sudah tercakup.

Saya sempat mengetik `$LASTEXITCODE` di terminal Ubuntu, hasilnya kosong. Itu milik PowerShell. Di bash namanya `echo $?`.

## Log backup ke file

Kenapa perlu: waktu Task Scheduler yang menjalankan, tidak ada yang melihat terminalnya. Last Run Result cuma memberi angka. Kalau suatu pagi gagal, pesan error dari pg_dump hilang begitu saja. Log menyimpan pesan itu ke file supaya bisa dibaca belakangan.

### Latihan > lawan >> dan 2>&1

Di folder rumah (`cd ~`), tebak dulu baru jalankan:

```
echo halo > coba.log
echo dunia > coba.log
cat coba.log                          dunia (halo hilang, ditimpa)
echo dunia >> coba.log
cat coba.log                          dunia
                                      dunia (ditambah di bawah)
ls /folder-tidak-ada > coba.log       error tetap muncul di layar
cat coba.log                          kosong
ls /folder-tidak-ada > coba.log 2>&1  layar bersih
cat coba.log                          pesan error-nya ada di file
rm coba.log
```

Setiap perintah punya dua jalur keluaran, saya bayangkan seperti dua selang:

```
jalur 1 (stdout)    hasil biasa, misalnya isi ls atau echo
jalur 2 (stderr)    pesan error
>                   timpa, cuma memindahkan jalur 1
>>                  tambah di bawah, juga cuma jalur 1
2>&1                jalur 2 ikut ke tempat jalur 1 pergi
```

Kata saya sendiri: kalau ditambah `2>&1`, errornya disimpan di dalam file coba.log, jadi di layarnya bersih. Kalau itu nggak ada, berarti errornya tetap tampil di layar. Keempat tebakan cocok.

### Memasang di backup.sh

Empat baris baru, baris lain tidak disentuh. Tiga di bawah `set -eu`, sebelum `source`:

```
LOG=/mnt/d/backup-tahfidzflow/backup.log
exec >> "$LOG" 2>&1
echo "=== $(date '+%Y-%m-%d %H:%M:%S') mulai"
```

Satu di baris paling bawah, sesudah baris `xargs -r rm`:

```
echo "=== $(date '+%Y-%m-%d %H:%M:%S') selesai"
```

Saya tanya, exec itu artinya apa, dan selang 1 dan selang 2 yang mana di baris ini?

```
exec + cuma pengalihan   mengubah keluaran skrip itu sendiri, berlaku untuk SEMUA baris
                         di bawahnya, bukan cuma satu perintah
>> "$LOG"                selang 1 (hasil biasa) ditambahkan ke backup.log
2>&1                     selang 2 (error) ikut ke backup.log juga
```

Yang masuk selang 1: echo mulai dan selesai, `ls -lh`, `rm -v`. Yang masuk selang 2: error pg_dump, unbound variable, missing operand.

Kenapa begini:

```
>> bukan >          supaya catatan kemarin tidak tertimpa
di atas source      kalau backup.env bermasalah, error-nya ikut tercatat
mulai dan selesai   selesai cuma tercetak kalau semua baris di atasnya berhasil (set -e)
baris hapus aman    dia cuma mencari tahfidzflow-*.dump, backup.log tidak ikut terhapus
```

Ibaratnya buku mutaba'ah: tiap pagi ditulis "mulai", dan "selesai" cuma ditulis kalau setorannya tuntas. Kalau ada "mulai" tanpa "selesai", di bawahnya ada catatan kenapa.

Akibatnya: kalau dijalankan manual, layarnya sekarang kosong. Semua tulisan masuk ke log.

### Dua kesalahan, saya perbaiki sendiri

```
1. exec tanpa >>        line 7: /mnt/d/backup-tahfidzflow/backup.log: No such file or directory
                        tanpa tanda panah dua, exec mengira backup.log itu program yang mau
                        dijalankan. Saya lihat line 7, ternyata tanda panah 2-nya kurang
2. echo terakhir        saya salah tulis "mulai", harusnya "selesai"
```

### Hasil dua arah

Berhasil:

```
bash ~/scripts/backup.sh     (layar kosong)
echo $?                      0
cat backup.log               === 2026-12-22 13:52:29 mulai
                             -rwxrwxrwx ... 570K ... tahfidzflow-2026-12-22.dump
                             === 2026-12-22 13:52:36 selesai
```

Gagal, WiFi saya matikan:

```
bash ~/scripts/backup.sh     (layar kosong)
echo $?                      1
isi log baru                 === 2026-12-22 18:52:49 mulai
                             pg_dump: error: could not translate host name "ep-....neon.tech"
                             to address: Temporary failure in name resolution
                             (tanpa selesai)
```

Arti error-nya: laptop tidak bisa mengubah nama alamat Neon menjadi alamat angka (IP). Ibarat punya nama kontak tapi tidak bisa membuka buku teleponnya. Penerjemahan nama itu butuh internet, jadi begitu WiFi mati, langkah paling awal ini yang gagal. Kalau suatu pagi ada "mulai" tanpa "selesai" dengan pesan ini, penyebabnya hampir pasti internet, bukan skripnya.

Di log ada dua "mulai" jam 13.50 tanpa "selesai". Itu sisa percobaan waktu saya memperbaiki dua kesalahan tadi. Dibiarkan saja, log memang catatan apa adanya. Satu baris `ls` juga menampilkan "2026" di kolom jam: jam file sedikit di depan jam WSL sesudah sleep, dan ls menampilkan tahun kalau tanggal file ada di masa depan. Aman.

Di log tertulis nama host Neon, tapi tidak ada password-nya. Tetap saya perlakukan seperti dump: simpan di laptop, tidak diunggah ke GitHub.

## grep: membaca log

Bagian terakhir pelajaran sintaks terminal. `grep` mencari baris yang mengandung tulisan tertentu, lalu cuma menampilkan baris itu. Di folder `/mnt/d/backup-tahfidzflow`:

```
grep selesai backup.log      1 baris: === 2026-12-22 13:52:36 selesai
grep -c mulai backup.log     4
grep -i error backup.log     baris pg_dump: error ... name resolution
grep -v mulai backup.log     4 baris: dua baris ls, selesai, error
```

```
-c    count, cuma jumlah barisnya yang ditampilkan
-i    ignore case, huruf besar dan kecil dianggap sama (Error, ERROR, error ketemu semua)
-v    invert, kebalikan: tampilkan baris yang TIDAK mengandung tulisan itu
```

Keempat hasil sesuai, tapi saya minta tiap hasilnya dijelaskan karena belum paham. Cara bacanya seperti memeriksa buku mutaba'ah:

```
grep selesai     setoran mana saja yang tuntas, cuma satu (13:52:36)
grep -c mulai    berapa kali mulai setoran: 4 (dua percobaan 13.50, satu berhasil, satu WiFi mati)
                 4 mulai tapi 1 selesai = 3 kali tidak tuntas
grep -i error    langsung ke catatan masalahnya tanpa membaca semua
grep -v mulai    semua yang bukan baris mulai: isi setoran dan catatan masalahnya
```

Mulai besok, cek pagi cukup dua perintah:

```
ls -lh /mnt/d/backup-tahfidzflow/
grep 2026-12-23 /mnt/d/backup-tahfidzflow/backup.log
```

Harapannya: ada dump tanggal 23, dan grep menampilkan "mulai" sampai "selesai" sekitar jam 06.30 (atau sesudah laptop menyala kalau jam itu laptop sedang tidur).

## Kosakata

```
redirect / redirection    mengalihkan keluaran dari layar ke tempat lain (>, >>)
append                    menambahkan di bawah (>>), bukan menimpa
overwrite                 menimpa (>)
standard output (stdout)  jalur 1, hasil biasa
standard error (stderr)   jalur 2, pesan error
exec                      execute; tanpa perintah, cuma pengalihan = ubah keluaran skrip itu sendiri
log                       catatan kejadian yang terus ditambah, seperti buku mutaba'ah
sequence (seq)            deret angka
name resolution           menerjemahkan nama alamat jadi alamat angka (IP)
temporary failure         gagal sementara, biasanya karena internet
count / ignore case / invert    -c, -i, -v di grep
operation completed successfully (0x0)    Task Scheduler untuk angka keluar 0
```

## Yang mau dicoba

```
cek backup jalan sendiri                 besok pagi sesudah 06.30: ls -lh folder backup ada dump
                                         tanggal 23, grep 2026-12-23 backup.log ada mulai dan selesai,
                                         Last Run Result di Task Scheduler 0x0 dengan jam 06.30
Vercel rollback percobaan                malam saat tidak ada guru, lalu Manage dan promote lagi
sslmode=verify-full                      ganti di DATABASE_URL, terpisah dan hati-hati
catatan bukti dampak TahfidzFlow         jumlah guru, santri, sejak kapan dipakai
regex lawan wildcard                     kecil, sambil lalu waktu pakai grep (* di grep beda artinya)
cek angka Compute Neon                   sebulan sekali
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027
```

# Hari 10 - 23 Desember (Rabu)

Hari yang panjang, sekitar 4 jam, dari subuh sampai sore. Pagi kuis #42 dan pemanasan. Lalu cek backup otomatis pertama jam 06.30, ternyata **gagal**, dan dari situ ketahuan dua dump terakhir isinya 0 byte. Siang backup.sh saya perbaiki dengan pola `.tmp` lalu `mv`, dilatih dulu di folder percobaan, baru dipasang dan dites dua arah. Sorenya catatan bukti dampak TahfidzFlow, latihan rollback Vercel sungguhan (sekolah libur, tidak ada guru yang memakai), dan password admin yang sempat saya lupa.

## Kuis #42

18 soal: nomor 1 sampai 8 ulangan dari #41 dan #40, 9 sampai 11 materi Hari 9, 12 sampai 15 CS50P Week 2 dan Week 7, 16 sampai 18 kosakata. Hasilnya **15/18**.

`"Student"` pakai kutip dua akhirnya **benar**, pertama kali sesudah tiga kali salah. Ulangan lain juga benar: echo $? sesudah perintah gagal, export supaya bash -c kenal NEON_URL, * di dalam kutip, operand, generator sekali pakai, sep dan end. Yang salah:

```
3.  is_hafal cuma print, tidak return    True lalu "belum". Salah ke-4 kali (#40, #41, #42).
                                         Tanpa return, fungsi mengembalikan None, dan if
                                         menganggap None itu false
12. break sejajar if                     break yang sejajar dengan if (bukan di dalamnya) jalan
                                         di putaran pertama, jadi cuma sekali tanya
14. regex .+@.+.edu                      titik di regex artinya "huruf apa saja", jadi
                                         harvardXedu ikut lolos. Yang benar \.edu
```

Nomor 3 dan 14 saya buktikan di terminal:

```
fungsi tanpa return di python3 -c       print-nya tampil, nilai kembaliannya None
re.search dengan .edu                   Match (harvardXedu lolos)
re.search dengan \.edu                  None (ditolak)
```

Ibaratnya `print` itu santri yang membaca hafalannya keras-keras di kelas, tapi tidak menyerahkan buku setorannya ke ustadz. Orang dengar, tapi tidak ada yang tercatat. `return` itu yang menyerahkan bukunya.

## Pemanasan materi Hari 8 dan 9

```
1. kenapa pg_dump butuh alamat direct    setengah
2. exit 1 di blok if, di bawah source    BENAR
3. centang AC power                      salah, tertukar dengan run after missed
4. xargs tanpa -r                        hampir
5. exec ditaruh di atas source           BENAR
```

**Nomor 1.** Bagian "pg_dump butuh satu potret utuh dalam satu sambungan" sudah benar. Yang keliru, saya kira pooler itu "membagi sambungan supaya sinkron". Bukan. Pooler itu sedikit sambungan yang **dipakai bergantian** oleh banyak pengunjung, dan sambungannya bisa berganti di tengah jalan. Untuk aplikasi web tidak masalah, untuk pg_dump masalah.

**Nomor 3.** Kalau "Start the task only if the computer is on AC power" dicentang, artinya task **cuma jalan kalau laptop sedang dicas**. Jam 06.30 laptop pakai baterai, task dilewati diam-diam. Run after missed itu centang lain: menjalankan susulan kalau jam 06.30 terlewat karena laptop mati.

**Nomor 4.** Missing operand sudah benar. Kurangnya: xargs keluar dengan angka 123, `set -e` menghentikan skrip, "selesai" tidak tercetak, dan backup dihitung gagal padahal dump-nya sudah jadi.

## Backup otomatis pertama: gagal

Pagi ini seharusnya bukti backup jalan sendiri. Hasil cek:

```
Last Run Time       23 Des 06:30:00
Last Run Result     0xC000013A
Next Run Time       24 Des 06:30
grep 2026-12-23     cuma satu baris: === 2026-12-23 06:30:11 mulai
                    tanpa error, tanpa selesai
ls -lh              dump 18, 19, 21 masing-masing 570K
                    dump 22: 0 byte (jam 18:52)
                    dump 23: 0 byte (jam 06:30)
```

**0xC000013A** artinya prosesnya **dihentikan paksa** dari luar di tengah jalan, misalnya Ctrl+C atau jendelanya ditutup. Log cuma ada "mulai", tanpa pesan error, karena pg_dump tidak sempat menulis apa-apa. Dia dibunuh, bukan gagal sendiri.

Penyebabnya saya sendiri: task diatur "Run only when user is logged on", jadi jam 06.30 muncul **jendela hitam** wsl di layar, dan jendela itu saya tutup. Pelajarannya: **jendela hitam jam 06.30 jangan ditutup**, biarkan sampai hilang sendiri.

Lalu kenapa dump 22 juga 0 byte? Itu akibat tes WiFi mati semalam. `pg_dump -f "$FILE"` **mengosongkan file dulu** begitu mulai, baru menyambung ke Neon, baru mengisi. Waktu WiFi mati, dia gagal di tengah, filenya sudah terlanjur kosong. Dump bagus tanggal 22 (jam 07:04 dan 13:52) tertimpa jadi 0 byte. Jadi dump utuh terakhir tinggal tanggal **21**.

Masalah kedua: file 0 byte itu ikut dihitung "simpan 7 terbaru". Kalau gagalnya berhari-hari, file kosong bisa menyingkirkan dump bagus yang lama.

Yang saya tanya waktu itu: "gagal" itu karena filenya kosong? Bukan. Gagal itu sebabnya (internet putus, dihentikan paksa, alamat salah), angka keluarnya jadi bukan 0, lalu `set -e` berhenti. File kosong itu akibatnya. Bash cuma melihat angka keluar, tidak melihat isi file.

## Perbaikan: tulis ke .tmp dulu, baru mv

Ibaratnya menulis setoran di kertas coretan dulu. Kalau sudah lengkap, baru disalin ke buku mutaba'ah. Kalau setorannya putus di tengah, kertas coretannya saja yang dibuang, buku mutaba'ahnya tetap bersih.

```
pg_dump -Fc -d "$NEON_URL" -f "$FILE.tmp"     tulis ke file sementara
mv "$FILE.tmp" "$FILE"                        ganti nama jadi nama asli (menimpa kalau sudah ada)
rm -f "$FOLDER"/tahfidzflow-*.dump.tmp        sapu .tmp sisa hari-hari yang gagal
```

```
mv sumber tujuan    move, di folder yang sama artinya ganti nama
-f di rm            force: tidak mengeluh kalau file tidak ada, angka keluarnya tetap 0
```

Kalau pg_dump gagal, `set -e` berhenti **sebelum** mv. Dump lama yang bagus tidak tersentuh, yang kosong cuma `.tmp`-nya. Baris hapus "simpan 7 terbaru" cuma mencari `tahfidzflow-*.dump`, jadi `.tmp` tidak ikut dihitung.

Kenapa perlu `rm -f` padahal mv sudah menimpa: mv cuma menimpa `.tmp` dengan **tanggal yang sama**. Kalau tanggal 23 gagal lalu tanggal 24 berhasil, `.tmp` tanggal 23 namanya beda, jadi tertinggal. `rm -f` yang menyapunya, dan dia cuma jalan kalau backup hari itu berhasil.

### Latihan dulu di ~/latihan-tmp

Sebelum menyentuh backup.sh, saya latihan dengan file tiruan (`uji-22.dump` berisi tulisan "isi dump", 9 byte). Gagal ditiru dengan `ls` ke folder yang tidak ada.

```
A. hari sama, gagal lalu berhasil        .tmp 0 byte muncul, lalu hilang ditimpa mv,
                                         uji-22.dump 9 byte
B. beda hari, tanpa rm -f                22 gagal, 23 berhasil: uji-22.dump tetap 9 byte (selamat),
                                         uji-22.dump.tmp 0 byte tertinggal
C. dengan rm -f                          uji-22.dump.tmp terhapus, tiga dump 9 byte tetap
D. rm tanpa -f saat tidak ada .tmp       cannot remove, angka 1, tanpa "selesai"
   rm -f saat tidak ada .tmp             selesai, angka 0
```

Bagian D saya coba juga versi saya sendiri: baris sukses lalu rm tanpa -f. Hasilnya mv jalan, dump-nya bagus, tapi angka keluarnya 1. Artinya backup berhasil tapi **dilaporkan gagal**. Alarm palsu. Makanya pakai `-f`.

Salah ketik yang saya temui:

```
ls//tidak-ada (tanpa spasi)    bash mencari perintah bernama "ls//tidak-ada". .tmp tetap
                               dibuat, karena > dikerjakan sebelum perintahnya dicari
total 4 di ls -l               itu KB blok disk. File 9 byte tetap memakai satu blok 4 KB
```

**Bonus E: tanpa set -e.** Ini yang paling menakutkan.

```
tanpa set -e     ls gagal, tapi mv tetap jalan
                 uji-25.dump jadi 0 byte, .tmp hilang
echo $?          0
```

`$?` cuma melaporkan angka perintah **terakhir**. Yang terakhir mv, dan mv berhasil, jadi 0. Kalau backup.sh tidak pakai `set -e`, Task Scheduler akan lapor 0x0 padahal dump-nya kosong. Gagal diam-diam, itu yang paling berbahaya.

Waktu pertama mencoba bonus E saya lupa kutip satu pembuka sesudah `bash -c`. Akibatnya kutip satu di ujung malah membuka kutip baru, terminal menampilkan `>` (menunggu kutip ditutup). Saya tekan Ctrl+C, angkanya **130**. Angka 130 itu tanda dihentikan dengan Ctrl+C.

Terakhir `rm -r ~/latihan-tmp`. `-r` itu recursive: folder beserta seluruh isinya, tidak masuk recycle bin. Tidak pernah dipakai ke folder backup.

### Memasang di backup.sh

Baris pg_dump lama diganti tiga baris di atas, sisanya tidak disentuh. Sempat ada satu baris yang tidak sengaja menyambung jadi `...dump.tmpls -lh $FILE`, lalu saya pisahkan lagi jadi dua baris.

Sebelum itu laptop sempat restart. Karena centang run after missed, Task Scheduler menjalankan susulan jam 12:51 (masih skrip lama), dan kali ini jendelanya tidak ditutup:

```
dump 23           570K
backup.log        mulai dan selesai 12:51:18
```

Dump 22 yang kosong saya hapus, dump 23 yang baru disimpan.

### Hasil dua arah dengan skrip baru

```
manual, 13:50          berhasil, dump 23 570K, log mulai dan selesai
WiFi mati, 13:53       echo $? 1
                       log: could not translate host name ... Temporary failure in name resolution
                       dump 23 TETAP 570K (dulu ini yang jadi 0 byte)
                       tahfidzflow-2026-12-23.dump.tmp 0 byte tertinggal
WiFi nyala, 13:57      echo $? 0, .tmp tersapu
```

Pelajarannya: dengan `.tmp` lalu `mv`, backup yang gagal **tidak bisa** menimpa dump yang bagus.

Untuk latihan besok saya buat dokumen bacaan "Alur backup TahfidzFlow dari nol" di Claude Docs.

## Catatan bukti dampak (per 23 Des 2026)

- Dipakai di SMPIT Al Husna, program Akademik (8 rombel, 7A–9B) dan Boarding.
- Pengguna: 8 guru dengan akun sendiri (termasuk koordinator tahfidz); aku sebagai admin.
- Santri: 255 tercatat, 253 aktif (cek langsung di database produksi, 23 Des 2026).
- Sejarah: repo dibuat 23 Apr 2026, deploy pertama 5 Mei, rilis produksi v1.0.0 1 Jul 2026, data uji dihapus 12 Jul.
- Guru mulai mencatat data asli 13 Jul 2026 (awal TA 2026/2027); sampai 23 Des ada 4.381 setoran dan 663 murojaah.
- Fitur rapor dari data aplikasi dibuat 20 Nov 2026 untuk rapor semester 1 2026/2027.

Gunanya sebagai bukti bahwa aplikasi saya benar-benar dipakai orang, bukan cuma proyek latihan. Nanti dipakai untuk CV, portofolio, README repo tahfidz-tracker, dan bahan cerita waktu wawancara. Angkanya diperbarui beberapa bulan sekali.

Angkanya dari satu query SELECT (cuma membaca) di SQL Editor Neon, branch production (sekarang satu-satunya branch), database neondb. Tanggalnya dari riwayat repo tahfidz-tracker. Di riwayat itu ada **tag**, yaitu penanda di git untuk satu versi rilis, misalnya v1.0.0.

## Rollback Vercel: latihan sungguhan

Sekolah sedang libur, tidak ada guru yang memakai TahfidzFlow, jadi latihannya siang hari.

Sebelum menekan, saya tebak dulu: datanya ikut mundur atau tidak? Jawaban saya: datanya tidak mundur, karena data itu diurus database. Yang mundur fitur atau kodenya. **Benar.**

Cek dulu isi perubahan di antara dua versi:

```
posisi sekarang (alamat pulang)    5315866  Merge pull request #3, 17 Des
tujuan mundur                      91ad5a8  Merge pull request #2, 17 Des
isi perbedaannya                   cuma cara menghitung kolom "Penuh" di laporan Boarding
                                   tidak ada perubahan tabel database, tidak ada ganti env
```

Kenapa harus dicek: rollback cuma memundurkan **kode**, database tetap versi terbaru. Kalau di antaranya ada perubahan bentuk tabel (migration), kode lama bisa bingung membaca tabel baru dan aplikasinya error.

Langkahnya:

```
1. ⋯ di baris 91ad5a8, Instant Rollback, alasan "TRAINING", Continue, Confirm
2. label Production biru pindah ke 91ad5a8 (ikon putar balik)
   tanda silang merah di 5315866 = baru ditinggalkan, bukan rusak
3. ⋯ di baris 5315866, Promote
4. label Production biru kembali ke 5315866
```

Menu Instant Rollback di baris paling atas abu-abu, karena tidak bisa mundur ke dirinya sendiri.

### Yang tadinya saya salah paham

Saya kira rollback itu menghapus error dari kode. Ternyata tidak. Kode yang error **tetap ada di main**. Rollback cuma memindah versi yang tayang ke guru.

Simpelnya, rollback itu tombol "batal" untuk kode. Kalau versi baru error, guru tidak perlu menunggu saya memperbaiki. Mundurkan dulu ke versi kemarin, lalu perbaiki dengan tenang. Ibaratnya revisi panduan setoran ternyata salah, panduan lama dipasang lagi di papan pengumuman, catatan setoran santri tetap utuh.

```
rollback    kodenya yang rusak, datanya aman
backup      datanya yang rusak atau terhapus, kodenya tidak tersentuh
```

Urutan kalau suatu hari kejadian:

```
1. versi B (fitur baru) tayang, ternyata error (regression)
2. rollback ke versi A, guru bisa pakai lagi
3. perbaiki kode, push, jadi versi C (fitur baru yang sudah dibetulkan)
4. cek C di alamat deployment-nya sendiri, bukan alamat utama
5. promote C. Versi B tidak pernah ditayangkan lagi
```

Kata saya sendiri: kalau kita lagi di tahap rollback, apa pun kode yang kita push itu harus lewat promote dulu. Baik push perbaikan C tadi, ataupun ada kode baru, tetap harus lewat promote. Push tetap dibangun Vercel (Ready), tapi **ditahan**. Sesudah satu kali promote, push berikutnya kembali tayang otomatis seperti biasa.

Kalau mau membuang commit yang error dari main sama sekali, caranya lewat Git, bukan Vercel: **git revert**, membuat commit baru yang membatalkan isi commit yang bermasalah. Itu nanti di langkah 2 roadmap. Pasangannya: rollback di Vercel menyelamatkan guru saat itu juga, revert atau perbaikan di Git membersihkan kodenya.

## Password admin yang lupa

Saya lupa password admin TahfidzFlow. Yang saya pelajari dari kodenya sendiri:

```
yang disimpan           bukan password, tapi hash-nya, di kolom "passwordHash" tabel "User"
hash                    semacam sidik jari: dari password bisa dibuat hash,
                        tapi hash tidak bisa dibalik jadi password
library                 bcryptjs
fitur lupa password     belum ada. Ganti di Profil butuh password lama.
                        Menu Admin > Guru cuma untuk akun guru
file seed               web/prisma/seed.ts membuat akun admin contoh dengan password contoh.
                        Jangan dijalankan ke produksi (menimpa admin, menambah data contoh)
```

Ternyata password-nya ketemu dan cocok. Karena password contoh itu tertulis di kode, siapa pun yang pernah melihat repo bisa tahu, jadi harus segera diganti di halaman Profil dan disimpan di Google Password Manager. Password apa pun tidak ditulis di catatan ini.

Kalau suatu hari benar-benar tidak ketemu, jalannya: backup dulu, buat hash baru sendiri dengan bcryptjs, lalu UPDATE kolom "passwordHash" untuk akun admin di SQL Editor. Yang ditempel ke Neon cuma hash-nya, karena riwayat SQL Editor menyimpan semua query.

## Kosakata

```
hash                  sidik jari satu arah dari password, tidak bisa dibalik
bcrypt                cara membuat hash password yang sengaja lambat supaya susah ditebak
rollback              mundur ke versi kode sebelumnya
promote               menjadikan satu deployment sebagai yang tayang
regression            fitur yang tadinya jalan jadi rusak sesudah perubahan baru
revert                membatalkan isi satu commit dengan commit baru
tag                   penanda di git untuk satu versi rilis (v1.0.0)
recursive (-r)        folder beserta seluruh isinya
force (-f)            paksa, tidak bertanya dan tidak mengeluh kalau file tidak ada
name resolution       menerjemahkan nama alamat jadi alamat angka (IP)
atomic                semua atau tidak sama sekali (.tmp lalu mv: dump-nya utuh atau tidak berubah)
terminated (0xC000013A)    proses dihentikan paksa dari luar
```

## Yang mau dicoba

```
cek backup jalan sendiri                 Kamis 24 Des sesudah 06.30, jendela hitam dibiarkan:
                                         ls -lh ada dump 24 sekitar 570K, grep 2026-12-24 backup.log
                                         ada mulai dan selesai, Last Run Result 0x0
latihan backup dari nol (bertangga)      1) alur dengan kata sendiri dari ingatan, 2) cocokkan dengan
                                         ringkasan di atas, tandai yang lupa, 3) kerangka isian kosong
                                         backup.sh, 4) layar kosong di ~/latihan-backup
                                         (backup.sh asli dan /mnt/d tidak disentuh)
sslmode=verify-full                      ganti di DATABASE_URL Vercel, deploy ulang, rollback siap
                                         sebagai tombol batal
ganti password admin                     di halaman Profil, simpan di Google Password Manager
regex lawan wildcard                     kecil, sambil lalu waktu pakai grep (* di grep beda artinya)
cek angka Compute Neon                   sebulan sekali
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027
```

# Hari 11 - 24 Desember (Kamis)

Sekitar 4 jam. Pagi kuis #43 dan pemanasan, lalu **bukti backup jalan sendiri** jam 06.30 akhirnya berhasil. Sesudah itu latihan backup dari nol bertangga sampai tangga 4 (layar kosong), dan dari situ ketahuan kendala saya yang sebenarnya: kutip, letak `$`, dan arti flag. Sore `sslmode=verify-full` dipasang di Vercel. Dengan itu **langkah 0 roadmap selesai semua**.

## Kuis #43

18 soal: ulangan dari #41 dan #42, materi Hari 10, CS50P Week 3 dan Week 8, 3 kosakata. Hasilnya **17/18**.

Ulangan wajib dari #42 semuanya **benar**: print tanpa return (pertama kali benar sesudah 4 kali salah), break di dalam if, titik di regex. Ulangan dari #41 juga benar semua, jadi jadwalnya selesai ("Student" kutip dua, echo $?, export, * di dalam kutip, operand).

Yang salah nomor 14: `"-5".isnumeric()` hasilnya False, jadi program menjawab "bukan angka", padahal `int("-5")` bisa. Saya buktikan di terminal:

```
"-5".isnumeric()     False   (tanda minus bukan angka)
" 5 ".isnumeric()    False   (spasi juga bukan angka)
int(" 5 ")           5       (int membuang spasi dan menerima minus)
```

Jadi isnumeric itu ketat sekali: cuma lolos kalau **semua** hurufnya angka. Untuk mengecek input angka dari pengguna lebih aman pakai `int()` di dalam try/except.

## Pemanasan

```
1. pooler                        hampir
2. AC power dan run after missed AC power BENAR (dulu salah), run after missed setengah
3. xargs tanpa -r                setengah
4. 0xC000013A dan 130            BENAR
5. rollback dan git revert       BENAR
```

**Nomor 1.** "Sedikit sambungan dibagi" dan "pg_dump butuh potret utuh satu waktu" sudah benar. Kurangnya: sambungan pooler bisa **berganti di tengah jalan**, sedangkan potret pg_dump menempel ke satu sambungan. Kalau sambungannya diganti, potretnya rusak.

**Nomor 2.** Saya bilang run after missed itu "kalau gagal". Yang benar **terlewat**: jam 06.30 laptop sedang mati atau sleep, jadi task belum sempat mulai sama sekali. Kalau sudah mulai lalu gagal, itu tidak diulang.

**Nomor 3.** Saya cuma menyebut kesimpulannya (dilaporkan gagal padahal dump jadi). Rantainya belum: tidak ada dump lama untuk dihapus, rm dijalankan tanpa nama, `missing operand`, xargs keluar dengan **123**, `set -e` menghentikan skrip, "selesai" tidak tercetak.

## Bukti backup jalan sendiri

Jendela hitam jam 06.30 saya biarkan sampai hilang sendiri. Hasil cek:

```
dump 24              tahfidzflow-2026-12-24.dump 570K, jam 06:30
backup.log           === 2026-12-24 06:30:09 mulai
                     === 2026-12-24 06:30:17 selesai    (8 detik)
Last Run Result      0x0
```

Waktu grep, saya cari `tahfidzflow-2026-12-24` dan cuma kena baris `ls`. Baris mulai dan selesai cuma berisi `2026-12-24` tanpa awalan nama file, jadi yang benar `grep 2026-12-24 backup.log`.

Kemarin gagal karena jendelanya saya tutup, hari ini dibiarkan dan berhasil. Backup otomatis TahfidzFlow sudah terbukti jalan sendiri.

## Latihan backup dari nol, bertangga

Bacaannya Claude Doc "Alur backup TahfidzFlow dari nol".

### Tangga 1: alur dari ingatan

Saya baca Doc-nya dulu, salin ke kertas, lalu coba ingat. Yang murni dari ingatan cuma langkah 1 dan 2. Sesudah melihat lagi: 1 file rahasia, 2 skrip, 3 tes di Ubuntu, 4 tes dari Windows, 5 Task Scheduler, 7 pulihkan dengan pg_restore.

```
lupa sama sekali     langkah 6, cek tiap pagi
detail yang hilang   chmod 600, dan filenya di ~/.config, bukan di /mnt/d
                     pg_restore --list dulu, restore SELALU ke branch latihan
```

### Tangga 3: kerangka dengan 11 isian

Ternyata saya menulis seluruh skripnya dari ingatan, bukan cuma isiannya. Hasilnya **10/11**.

Salahnya di isian 3: saya tulis `2&>1`, yang benar `2>&1`. Dicoba di cloud:

```
exec >> "$LOG" 2&>1     bash membaca "2" sebagai perintah untuk exec,
                        lalu &>1 jadi file bernama "1"
hasilnya                exec: 2: not found, exit 127, log kosong,
                        "mulai" tidak tercatat, error masuk ke file "1"
```

Cara mengingat urutannya: `2>` dulu (error diarahkan), baru `&1` (ke tempat yang sama dengan output). Tanda `&` di sini artinya "nomor saluran, bukan nama file".

### Tangga 4: layar kosong

File `~/latihan-backup/latihan-backup.sh`, dengan LOG dan FOLDER diarahkan ke `/home/azka/latihan-backup`, supaya backup.sh asli dan `/mnt/d` tidak tersentuh. backup.env tidak dibuat ulang, tinggal dipakai lewat `source`. Itu juga alasan alamatnya di file terpisah: skripnya bisa ditulis ulang dan dicocokkan tanpa password ikut tertulis.

Untuk memastikan backup.env tidak lewat pooler tanpa menampilkan isinya:

```
grep -c pooler ~/.config/tahfidzflow/backup.env    0 = aman (cuma menghitung, alamat tidak tampil)
```

backup.log tidak perlu dibuat dulu. `>>` membuatnya sendiri kalau belum ada. Yang wajib ada cuma foldernya (`mkdir -p`).

Saya tulis tangan dari ingatan, tanpa lihat apa-apa. Urutan kerangkanya sudah **benar**, `2>&1` juga sudah tepat. Tapi penulisannya banyak yang salah:

```
yang saya tulis                         yang benar
LOG=/home/azka/latihan-backup           LOG=/home/azka/latihan-backup/backup.log
echo mulai sebelum exec                 exec dulu, baru echo (kalau tidak, "mulai" ke layar)
exec >> > "$LOG" 2>&1                   exec >> "$LOG" 2>&1
date tanpa $( ) dan tanpa %             echo "=== $(date '+%Y-%m-%d %H:%M:%S') mulai"
source ~/scripts/.config/...            source ~/.config/tahfidzflow/backup.env
if dengan sisi kiri kosong,             if [[ "$NEON_URL" == *-pooler* ]]; then
  polanya dikutip
TANGGAL=$("date +Y-m-d H:M:S")          TANGGAL=$(date +%Y-%m-%d)
$"FOLDER/..." (di banyak baris)         "$FOLDER/tahfidzflow-$TANGGAL.dump"
-Fc tanpa pg_dump di depannya           pg_dump -Fc -d "$NEON_URL" -f "$FILE.tmp"
mv dengan >                             mv "$FILE.tmp" "$FILE"
rm -f .tmp sisa                         terlewat
```

Pola yang paling sering: saya menulis `$"FILE"`, padahal yang benar `"$FILE"`. `$` itu bagian dari nama variabel, jadi nempel ke nama dan ada di dalam kutip.

### Perbaikan satu per satu, dibaca dari log

Setiap kali jalan saya cek `echo $?`, `ls -lh`, dan `cat backup.log`. Urutan error-nya:

```
1. exec >> > "$LOG"             syntax error near unexpected token 2
                                (> kedua tidak diikuti nama file, malah angka 2)
2. source ~/scripts/.config/... No such file or directory, exit 1
                                (saya sempat lihat echo $? 0, karena ada perintah lain
                                di antaranya. echo $? cuma angka perintah tepat sebelumnya)
3. $"FOLDER/..."                pg_dump: could not open output file "FOLDER/tahfizdflow-..."
                                kata FOLDER tertulis apa adanya, karena $ di luar kutip
4. mv "$FILE.tmp" "$FILE.tmp"   mv: ... are the same file (dua sisinya sama-sama .tmp)
5. ls 1r ... .dump/             ls: cannot access '1r' (kurang minus)
                                ls: cannot access '.../tahfidzflow-*.dump/' (/ di ujung,
                                padahal itu nama file, bukan folder)
6. tahfizdflow                  z dan d tertukar. Dump-nya jadi, tapi ls dan xargs mencari
                                tahfidzflow-*.dump, jadi tidak ada yang cocok
```

Run terakhir **berhasil**:

```
echo $?           0
dump              tahfidzflow-2026-12-24.dump 570K
log               mulai 14:47:50, aman, baris ls, selesai 14:47:56, tanpa error
```

Dump yang salah eja saya hapus.

### Pelajaran penting: angka pipeline = perintah terakhir

Di percobaan 5 dan 6, ls **error**, tapi skrip tetap jalan sampai "selesai" dan `echo $?` 0. Kenapa `set -e` tidak berhenti?

```
ls -1r ... | tail -n +8 | xargs -r rm -v --
```

Untuk perintah bersambung pakai `|`, bash cuma melihat angka perintah **terakhir**, yaitu xargs. ls gagal, tapi xargs tidak menerima nama apa-apa, jadi `-r` membuatnya diam dan keluar 0. Hasilnya error-nya tersembunyi.

Ibaratnya laporan halaqah yang cuma ditanda tangani ustadz terakhir. Kalau santri pertama tidak setor tapi ustadz terakhir bilang "beres", laporannya tetap kelihatan beres. Makanya **log harus dibaca**, jangan cuma melihat angka 0.

### Cocokkan dengan aslinya: diff

```
diff latihan-backup.sh ~/scripts/backup.sh
```

**diff** membandingkan dua file baris per baris. `<` baris dari file pertama, `>` dari file kedua, `3c3` artinya baris 3 diganti. Kosong = dua file sama persis.

```
set -ue lawan set -eu      sama, urutan huruf flag tidak berpengaruh
LOG dan FOLDER             memang sengaja beda
baris echo mulai           kelihatan sama, bedanya cuma spasi tak terlihat
blok if                    saya tambah else echo aman, kalimatnya beda. Dua-duanya benar
pg_dump spasi dobel        tidak berpengaruh
rm -f .tmp sisa            SATU-SATUNYA yang benar-benar hilang
```

Baris `rm -f "$FOLDER"/tahfidzflow-*.dump.tmp` saya tambahkan sesudah mv dan sebelum ls. Jadi dari seluruh skrip, yang benar-benar terlupa cuma satu baris.

## Kendala saya yang sebenarnya: kutip, $, dan flag

Kata saya sendiri: kerangkanya sudah aman, sudah tahu. Kendalanya di sintaks: kapan pakai kutip satu, kapan kutip dua, dollar sign-nya di mana, dan kadang lupa makna flag-nya.

Aturan kutip cuma tiga:

```
kutip dua " "     isinya "dihidupkan": $VAR diganti isinya, $(perintah) dijalankan
                  dipakai hampir di semua tempat yang ada variabel
                  "$FILE"   "$FOLDER/tahfidzflow-$TANGGAL.dump"
kutip satu ' '    isinya "dibekukan", dibaca persis apa adanya
                  dipakai kalau ada spasi atau % tapi tidak ada variabel
                  date '+%Y-%m-%d %H:%M:%S'
tanpa kutip       untuk pola bintang yang memang harus dicocokkan
                  *-pooler*   tahfidzflow-*.dump   (kalau dikutip, bintangnya jadi bintang biasa)
```

Soal `$`:

```
$FILE         $ nempel di depan nama
"$FILE"       kutipnya membungkus dari luar (BUKAN $"FILE")
$(date ...)   jalankan perintah di dalamnya, ambil hasilnya
```

Arti flag yang ada di skrip:

```
set -e          berhenti kalau ada perintah yang gagal
set -u          berhenti kalau ada variabel yang belum diisi
pg_dump -Fc     format custom (bisa dipulihkan dengan pg_restore)
pg_dump -d      alamat database
pg_dump -f      nama file hasil
ls -lh          daftar lengkap, ukuran mudah dibaca (570K)
ls -1r          satu nama per baris, urutan terbalik (terbaru di atas)
tail -n +8      ambil mulai baris ke-8 ke bawah (7 terbaru aman)
xargs -r        jangan jalan kalau tidak ada nama yang masuk
rm -v           tampilkan nama yang dihapus
rm -f           jangan protes kalau filenya tidak ada
--              tanda "sesudah ini cuma nama file"
mkdir -p        buat folder, tidak protes kalau sudah ada
```

Saya minta aturan-aturan ini dimasukkan ke kuis, pemanasan, atau latihan, diulang terus supaya nempel di otak.

Bash sendiri tidak dibuat kursus terpisah. Sesuai pegangan "satu jalur utama per fase", ini terlatih sambil jalan di langkah 2 roadmap (Git lewat terminal), di kuis harian, dan di murojaah Sabtu.

## Shortcut nano dan terminal

`M` di menu bawah nano artinya tombol Alt.

```
Alt+A            mulai blok, lalu geser pakai panah
Ctrl+K           cut (tanpa blok: potong satu baris)
Alt+6            copy
Ctrl+U           paste
Alt+\  Alt+/     ke paling atas, ke paling bawah
Alt+U  Alt+E     undo, redo
Ctrl+Z           BUKAN undo: nano dihentikan sementara, balik ke terminal. Kembali: fg
Ctrl+O  Ctrl+X   simpan, keluar
```

Di terminal WSL (bukan di nano), tulisan hasil perintah cuma bisa disalin, tidak bisa di-cut:

```
Ctrl+Shift+C  Ctrl+Shift+V    salin, tempel (atau klik kanan)
baris yang sedang diketik:    Ctrl+U potong ke awal, Ctrl+K potong ke akhir,
                              Ctrl+W potong satu kata, Ctrl+Y tempel lagi
                              (Ctrl+Y bukan isi clipboard Windows)
```

## sslmode=verify-full

Sisa terakhir langkah 0. Sekolah libur, jadi waktunya aman.

### Tujuannya

Ada dua tingkat pengamanan sambungan aplikasi ke database:

```
enkripsi        isi percakapan diacak, orang di tengah jalan tidak bisa membaca
                data santri atau password database
cek identitas   aplikasi memeriksa sertifikat server (KTP digital dari lembaga
                terpercaya) dan memastikan namanya cocok dengan alamat Neon
```

`require` menurut standar cuma tingkat pertama. Tanpa cek identitas, penyamar di tengah jalan bisa mengaku sebagai Neon, lalu aplikasi tetap mengirim password dan data ke dia. Serangannya namanya **man-in-the-middle**. `verify-full` melakukan dua-duanya.

Ibaratnya kurir: `require` cuma menyegel paketnya, `verify-full` menyegel sekaligus mengecek KTP penerimanya.

Selama ini library-nya (pg-connection-string, yang dipakai Prisma) diam-diam memperlakukan `require` seketat `verify-full`. Di versi besar berikutnya (pg v9), `require` kembali ke arti standarnya yang lebih longgar. Peringatan merah di log itu pemberitahuan soal perubahan itu. Dengan menulis `verify-full` secara jelas, TahfidzFlow tetap aman walaupun library-nya diperbarui.

### Langkahnya

DATABASE_URL di Vercel terkunci (sensitive, ikon gembok), jadi isinya tidak bisa diintip lalu diedit sedikit. Alamatnya diambil baru:

```
1. Neon Console, Connect, branch main, Connection pooling MENYALA, salin
   (jangan ditempel ke chat, isinya password)
2. tempel di Notepad, ganti sslmode=require jadi sslmode=verify-full
   channel_binding=require dibiarkan
3. Vercel, Settings, Environment Variables, DATABASE_URL, Edit, kosongkan, tempel, Save
4. Deployments, deployment teratas, titik tiga, Redeploy, tunggu Ready
5. buka TahfidzFlow, login, buka halaman data, lalu cek Logs
```

DATABASE_URL memang yang **lewat pooler**. Di Vercel, setiap guru membuka halaman, server kecil bisa menyala sendiri-sendiri dan masing-masing membuka sambungan. Tanpa pooler sambungannya cepat menumpuk sampai melebihi batas Neon. Ini kebalikan dari backup.sh: pg_dump harus direct, aplikasi web harus pooler.

**Redeploy** artinya memasang ulang versi kode yang sama, supaya pengaturan yang baru diganti ikut terpakai. Ganti variabel tidak langsung berlaku tanpa redeploy. Kalau error, tombol batalnya Instant Rollback: tiap deployment menyimpan salinan variabelnya sendiri, jadi mundur ke deployment sebelumnya berarti kembali ke alamat lama.

### Masih merah, ternyata salah lihat

```
percobaan pertama        lupa menyalakan Connection pooling, jadi diulang
sesudah diulang          log tetap merah SECURITY WARNING sslmode
cek kode                 grep DATABASE_URL dan sslmode di file .ts/.js/.prisma:
                         web/src/lib/database-url.ts cuma meneruskan DATABASE_URL
                         apa adanya, tidak menambah sslmode sendiri
penyebab                 semua 15 peringatan dari link PREVIEW lama tanggal 17 Des
                         (Environment Preview), bukan dari production
```

Tiap deployment di Vercel menyimpan salinan variabelnya sendiri **saat dibuat**. Preview 17 Des itu masih membawa alamat lama dengan `require`. Dan preview itu **tersambung ke database asli**, jadi apa pun yang diubah di sana ikut mengubah data guru. Mulai sekarang saya pakai link production saja.

Kata saya sendiri: jadi yang tadi tuh pakai link preview, bukan link production. Makanya yang bukan production SSL mode-nya masih require.

### Bukti di production

```
Function Invocations     semua halaman data 200, jam 19:46 sampai 19:47
Runtime Logs             filter Production, 30 menit terakhir: KOSONG (jam 19:49)
```

Function Invocations cuma menampilkan status tiap halaman (200 = berhasil). Peringatan tadi pun muncul bersama status 200, jadi dari situ belum kelihatan. Yang membuktikan Runtime Logs, dan kosong itu justru kabar baiknya: puluhan halaman dibuka, tidak ada satu pun warning atau error.

**verify-full sukses. Langkah 0 roadmap selesai**: backup otomatis, catatan bukti dampak, latihan rollback, sslmode=verify-full. Berikutnya langkah 1, JavaScript.

Soal ragu-ragu saya: backup-nya sendiri tidak perlu diragukan, sudah terbukti jalan sendiri dan pernah dipulihkan. Yang masih goyah cuma menulis ulang skripnya dari ingatan, dan itu soal latihan.

## Bonus: laptop mati otomatis tiap malam

Pakai Task Scheduler juga, task "Matikan laptop":

```
Trigger          Daily, jam malam, Recur every 1 days
                 Synchronize across time zones TIDAK dicentang
                 (kalau dicentang jamnya dikunci ke UTC, bisa bergeser)
Action           Start a program (Display a message sudah tidak jalan di Windows sekarang)
                 Program: shutdown
                 Arguments: /s /t 300 /c "Laptop mati 5 menit lagi"
Conditions       AC power TIDAK dicentang
```

```
/s        shutdown, matikan total
/t 300    tunggu 300 detik (5 menit) dulu
/c "..."  pesan peringatan di layar
shutdown /a    membatalkan, kalau malam itu masih kerja
```

Backup jam 06.30 tetap aman: kalau laptop mati jam segitu, "run after missed" menjalankannya begitu laptop dinyalakan.

## Kosakata

```
diff                     membandingkan dua file baris per baris
pipeline                 perintah bersambung pakai |
redeploy                 memasang ulang versi kode yang sama dengan pengaturan baru
preview deployment       versi uji dari cabang lain, punya link sendiri
production deployment    versi yang tayang ke guru
snapshot                 salinan keadaan pada satu waktu (variabel tiap deployment)
Function Invocations     daftar halaman yang dipanggil beserta statusnya
Runtime Logs             tulisan dan peringatan yang keluar dari aplikasi saat jalan
certificate              KTP digital server, dikeluarkan lembaga terpercaya
man-in-the-middle        penyamar yang menyela di tengah sambungan
verify-full              enkripsi plus cek sertifikat dan nama host
suspend (Ctrl+Z)         menghentikan sementara program, kembali dengan fg
abort (shutdown /a)      membatalkan
```

## Yang mau dicoba

```
diskusi roadmap langkah 1 (JavaScript)   Jumat 25 Des sesudah kuis dan pemanasan:
                                         apa yang dipelajari, dari mana, praktiknya di mana
kutip, $, flag sampai nempel             tiap kuis dan pemanasan, sampai benar beberapa kali
murojaah backup.sh dari layar kosong     Sabtu 26 Des 05.20, cocokkan dengan diff
ganti password admin                     di halaman Profil, simpan di Google Password Manager
regex lawan wildcard                     kecil, sambil lalu waktu pakai grep (* di grep beda artinya)
cek angka Compute Neon                   sebulan sekali
unduh PDF sertifikat CS50P               sebelum 30 Juni 2027
```

# Hari 12 - 25 Desember (Jumat)

Pemanasan hari ini masih materi Hari 11 (pipeline, pooler lawan direct, preview, xargs tanpa -r, ls dengan bintang). Catatannya ditulis di [`javascript.md`](javascript.md), Hari 12, karena sesi ini terutama memulai langkah 1 JavaScript.
