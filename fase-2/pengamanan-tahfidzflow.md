# Pengamanan TahfidzFlow

TahfidzFlow sedang dipakai guru beneran. Sebelum belajar mengutak-atiknya di fase 2, saya harus tahu dulu cara mengembalikannya kalau rusak: backup, log error, dan rollback.

Awal ceritanya (server dan Neon, restore di branch, log Vercel, rollback, pg_dump pertama yang gagal) ada di [`cs50p/setelah-sertifikat.md`](../cs50p/setelah-sertifikat.md) Hari 2 sampai 4. Catatan di sini mulai Hari 5, dari pg_dump ulang.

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
