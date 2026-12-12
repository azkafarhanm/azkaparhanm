# CS50P Final Project

Catatan pengerjaan final project. Ini satu-satunya yang tersisa setelah Lecture 0–9 tamat dan Problem Set 0–8 hijau semua.

---

## Hari 1 – 5 Desember 2026 — menentukan ide

Belum ada satu baris kode. Hari ini isinya memastikan dulu apa yang sebenarnya diminta, dan membereskan dua salah kira saya sendiri.

## Syarat resminya ternyata sedikit

```
project.py          program utamanya
                    minimal TIGA function di luar main, saya yang tulis sendiri
test_project.py     tes untuk function-function itu
README.md           penjelasan projectnya
```

Tidak ada tuntutan tampilan, web, atau database. **CLI memang bentuk yang diharapkan**, karena ini CS50P — program Python yang dijalankan di terminal.

## Dua salah kira saya

**Pertama, saya pikir harus canggih.** Ternyata yang dinilai bukan kerumitannya, tapi apakah saya bisa menentukan sendiri apa yang mau dibuat lalu menyelesaikannya. Dan bagian "menentukan sendiri" itu memang yang belum pernah saya latih — selama ini soalnya selalu sudah ditulis orang lain. Jadi yang berat bukan kodenya.

**Kedua, soal ide jurnal olahraga.** Ide ini sudah ada di catatan saya sejak 21 Oktober, tapi saya ragu karena saya sudah punya aplikasi jurnal olahraga yang dibuatkan untuk saya, jadi versi buatan saya sendiri kemungkinan tidak akan terpakai.

Yang memperjelas buat saya:

| | perannya |
|---|---|
| aplikasi yang dibuatkan untuk saya | saya pemakainya |
| final project | saya pembuatnya |

Jadi ide yang sama tetap sah, karena yang dilatih berbeda. Dan justru ada untungnya: karena fiturnya sudah saya tahu persis, tenaga saya habis di "bagaimana membuatnya", bukan di "apa yang mau dibuat".

## Empat pertanyaan sebelum menulis kode

Ini obat untuk kebuntuan "mulai dari mana" yang sudah disepakati sejak 21 Oktober, dan belum saya jawab:

```
1. Programnya menerima apa dari penggunanya?
2. Programnya menghasilkan apa?
3. Apa yang terjadi kalau isiannya salah atau aneh?
4. Apa versi PALING KECIL yang sudah berguna?
```

Contoh versi terkecil untuk jurnal olahraga: tanya satu baris catatan, simpan ke file, selesai.

## Pembagian peran di tahap ini

```
Claude   ->  memahami soal, brainstorming, merancang, menyusun rencana,
             memecah jadi bagian kecil, membahas kode SETELAH jalan
Duck     ->  petunjuk saat benar-benar menulis kodenya
```

Brainstorming boleh selama yang saya perlukan. Begitu saya mulai mengetik `project.py` dan mentok di sintaks atau error, itu giliran CS50 Duck, dan aturan 30 menit tetap berlaku di sana. Setelah check50 hijau, kodenya boleh dibahas bebas.

## Yang mau dicoba

- Jawab pertanyaan ini dulu: **pekerjaan kecil apa yang masih saya lakukan manual dan berulang — menyalin, menghitung, merekap, mencari — yang isinya cuma teks dan angka?** Sebut dua atau tiga, lalu disaring.
- Setelah idenya ketemu, jawab empat pertanyaan di atas satu per satu.

---

## Hari 2 – 6 Desember 2026 — idenya ditetapkan

Idenya tidak jadi jurnal olahraga. Yang saya pilih: **program terminal untuk mencatat uang titipan anak boarding.** Per anak, bukan satu kantong. Bisa setor, tarik, dan lihat saldo.

Alasannya persis jawaban dari pertanyaan yang kemarin menggantung — ini memang pekerjaan yang masih saya kerjakan manual dan berulang, dan isinya cuma nama dan angka.

Rancangan lengkapnya saya tulis terpisah di dokumen **spesifikasi final project**, supaya bisa saya kerjakan sendiri tanpa bertanya tiap langkah. Yang perlu diingat dari situ:

**Bentuk datanya** satu dictionary, nama anak jadi key dan saldo jadi value. Saldo disimpan sebagai **int, bukan float** — rupiah tidak punya sen, dan float untuk uang justru berbahaya karena pembulatan binernya tidak eksak.

**Empat penolakan** yang harus ditangani:

```
1  tarik lebih besar dari saldo
2  isian bukan angka ("limaribu")
3  angka minus (-5000)
4  nama anak belum terdaftar
```

Catatan untuk nomor 3 yang hampir saya lewatkan: `int("-5000")` **berhasil**. Python menganggapnya angka sah, jadi dia tidak akan menolong saya di situ — aturannya harus saya tulis sendiri.

**Patokan yang memutuskan segalanya:**

```
main           satu-satunya yang boleh memakai input() dan print()
function lain  hanya menerima lewat parameter dan mengembalikan lewat return
```

Dan alasannya bukan selera: **pytest tidak bisa mengetik ke `input()` dan tidak bisa membaca apa yang muncul di layar.** Function yang memanggil `input()` atau cuma `print()` praktis tidak bisa dites. Ini pelajaran `hello.py` dari Week 5 yang akhirnya kepakai sungguhan.

Lalu tujuh langkah pengerjaan, dengan satu aturan: **jangan pindah sebelum langkah yang sekarang benar-benar jalan.** Langkah 1 dan 2 sengaja tanpa file, karena kalau hitungan dan penyimpanan ditulis bersamaan, waktu hasilnya salah saya tidak akan tahu mana yang salah.

## Yang mau dicoba

- Kerjakan langkah 1: `project.py`, `main()`, penjaga `__name__`, data ditulis tangan dulu.

---

## Hari 3 – 7 Desember 2026 — langkah 1 dan 2, fitur setor

Mulai menulis kodenya, dibantu CS50 Duck. Hari ini banyak error dan hampir semuanya soal **di mana datanya tinggal**.

## Di mana balance harus hidup

Awalnya `balance` saya taruh di dalam function yang menampilkan saldo. Begitu mau menambah fitur setor, langsung terasa salah: function setor juga butuh dictionary yang sama.

Duck tidak memberi jawaban, dia bertanya balik: **"di mana balance perlu tinggal supaya dua function bisa memakainya?"** Jawabannya yang saya temukan sendiri: dikirim lewat **parameter**, dan dictionarynya dibuat di `main` karena `main` yang mengatur semuanya.

Ini persis pelajaran `global` tanggal 21 November. Dulu obatnya "kirim lewat parameter", sekarang saya memakainya sendiri tanpa disuruh.

## Satu parameter dipakai dua arti

Error pertama yang paling mengajari:

```
TypeError: unsupported operand type(s) for +: 'int' and 'dict'
```

Di function setor saya menulis parameter `a`, lalu memakainya **dua kali dengan arti berbeda** — sekali sebagai dictionary (`a.get(...)`), sekali sebagai angka (`+ a`). Satu nama tidak bisa jadi dua benda.

Duck menanyakan satu hal yang langsung membongkarnya: *"apa yang sebenarnya perlu diterima function ini?"* Jawabannya tiga hal — dictionarynya, nama anaknya, dan jumlahnya. Jadi parameternya memang harus tiga.

## Menimpa nama, bukan mengisi laci

Error kedua tidak berbunyi sama sekali, dan itu yang bahaya:

```python
b = total        # b itu seluruh dictionary, diganti jadi satu angka
```

Yang saya kira "menyimpan hasil ke dictionary" ternyata **mengganti seluruh dictionarynya dengan satu angka**. Dictionarynya tidak berubah sedikit pun, dan tidak ada error.

Yang benar memakai kurung siku dengan kuncinya, bentuk yang sudah saya pakai sejak Week 2:

```python
b[n] = total
```

Pelajarannya: `b = ...` mengganti **nama**, `b[n] = ...` mengisi **laci di dalamnya**. Dua hal yang sama sekali berbeda.

## Nama yang di-hardcode

Dua kali saya menulis `"ali"` langsung di dalam function, padahal parameternya sudah ada. Akibatnya setoran selalu masuk ke Ali, siapa pun yang diketik pemakai. Jalan mulus, tidak ada error, isinya saja yang salah — **salah tanpa error** lagi, dan bentuknya persis dua positional yang tertukar.

## Nama yang tidak terdaftar

```
Names: AZKA
TypeError: unsupported operand type(s) for +: 'NoneType' and 'int'
```

`.get()` pada kunci yang tidak ada mengembalikan **None**, lalu `None + angka` meledak. Ini keluarga lama `shuffle` yang menghasilkan None.

Dan ketahuan satu hal lagi: `ALI` huruf besar juga ditolak, karena kuncinya `"ali"`. Obatnya `.lower()` sejak input — pola yang sama dengan Grocery List 7 Oktober.

Penjaganya saya pasang di dalam function:

```python
if n not in b:
    raise TypeError(f"The name {n} is nothing")
```

## Data hilang begitu program ditutup

Yang sempat saya curigai sebagai bug:

```
Deposit: 20 -> ali: 50020
(program ditutup, dijalankan lagi)
ali: 50000
```

Ternyata **itu memang seharusnya begitu.** Variabel hidup di RAM, dan RAM itu meja kerja — isinya hilang begitu programnya selesai. Kalau mau tetap ada, harus disimpan ke file.

Ini pelajaran yang sama persis dengan "meja lawan lemari" tanggal 3 Desember, cuma sekarang saya merasakannya sendiri di program buatan saya. Dan di spesifikasi memang ini langkah 3, belum urusan hari ini.

## try dan except di main

Dua penolakan dipasang:

```python
except TypeError as e:
    print(e)
except ValueError:
    print("Must be integer")
```

`ValueError` datang dari `int("aka")`, dan pesannya saya tulis sendiri. `TypeError` saya lempar sendiri dengan `raise`, dan pesannya diambil lewat `as e` — jadi pesan yang saya tulis di `raise` itulah yang keluar ke pemakai.

Satu error yang sempat membingungkan:

```
NameError: name 'name' is not defined
```

Di dalam function saya menulis `name`, padahal parameternya bernama `n`. Nama `name` cuma hidup di `main`. Aturan absen lagi: tiap function punya absennya sendiri.

## Yang mau dicoba

- Langkah 3: simpan ke file dan baca dari file waktu program mulai.

---

## Hari 4 – 8 Desember 2026 — fitur tarik, menu, dan tes pertama

## Error yang pesannya tidak nyambung

```
argument of type 'int' is not iterable
```

Saya bingung karena tidak ada kata `iterable` di kode saya. Duck menyuruh membandingkan **urutan parameter di definisi** dengan **urutan argumen waktu dipanggil** — dan di situ ketahuan:

```
def withdraw(a, b, n)        definisinya: jumlah, dictionary, nama
withdraw(balance, jumlah, n) panggilannya: dictionary, jumlah, nama
```

Jadi `b` yang seharusnya dictionary malah berisi angka, lalu `n not in b` mencoba mencari di dalam sebuah `int`. Angka tidak punya isi untuk ditelusuri, makanya "not iterable".

Yang menarik: **tertukarnya positional kali ini MELEDAK**, padahal catatan saya 26 November bilang positional yang tertukar biasanya jalan diam-diam. Dua-duanya benar, dan sekarang pembedanya jelas:

```
tipenya sama (angka tertukar angka)   ->  jalan mulus, hasilnya saja salah
tipenya beda (dict tertukar int)      ->  meledak, dan itu beruntung
```

Jadi error itu justru kabar baik. Yang berbahaya kalau tipenya kebetulan sama.

## except yang menyembunyikan traceback

Dan satu hal yang Duck tunjukkan dan belum pernah saya sadari: **traceback lengkapnya sebenarnya ada, tapi `except` saya menangkapnya dan cuma mencetak `e`.** Jadi saya kehilangan nomor baris dan jejak pemanggilannya.

Pelajarannya: `try/except` yang terlalu lebar mempersulit debugging. Waktu sedang mencari bug, kadang lebih baik errornya dibiarkan meledak utuh dulu.

## Menu pilihan

Supaya setor dan tarik bisa hidup berdampingan, saya tambahkan pertanyaan di awal:

```
What do you want?
1. deposit
2. withdraw
```

Jadi urutannya: tanya mau apa, baru tanya jumlah dan nama, lalu pilih function mana yang dipanggil. Yang memilih tetap `main`; function setor dan tarik tidak tahu apa-apa soal menu, dan memang tidak perlu tahu.

## Tes pertama, dan dua-duanya merah karena HARAPANNYA yang salah

```
assert deposit(5000, {"ali": 5000}, "ali") == "ali: 5000"
AssertionError: assert 'ali: 10000' == 'ali: 5000'
```

Saya menulis harapannya `5000`, padahal setor 5000 ke saldo 5000 memang jadi **10000**. Kodenya benar, tesnya yang salah.

Hal yang sama terulang di tes tarik: saya menulis harapan `ali: 1` padahal tarik 5000 dari saldo 5000 hasilnya **0**.

Ini pola lama yang muncul lagi, dan sekarang ketiga kalinya. Tanggal 20 Oktober saya mencatat: *"kemarin tesnya yang salah, hari ini tesnya benar dan yang salah kodeku."* Jadi merah itu **dua kemungkinan**, bukan satu:

```
merah  ->  kodenya salah
       ->  ATAU harapan di tesnya yang salah
```

Yang menentukan: hitung sendiri dulu berapa hasilnya yang benar, baru bandingkan dengan yang ditulis di `assert`.

Setelah dibetulkan, `2 passed`.

## Yang mau dicoba

- Langkah 3 masih menggantung: simpan ke file dan baca dari file. Sampai ini jalan, semua saldo masih hilang tiap program ditutup.
- Langkah 4: aturan tarik lebih besar dari saldo.
- Langkah 5: tolak bukan angka, angka minus, dan nama tidak terdaftar. Ingat `int("-5000")` berhasil.
- Tes untuk function pemeriksa jumlah belum ada; baru setor dan tarik yang punya tes.

---

## Hari 5 – 9 Desember 2026 — langkah 3, data akhirnya tersimpan di file

Hari ini mengerjakan langkah 3 dari spesifikasi: menyimpan ke file dan membacanya lagi waktu program mulai. Sampai kemarin saldo masih hilang tiap program ditutup, karena semuanya cuma hidup di RAM.

Formatnya saya pilih **CSV**, dua kolom: `name` dan `balance`. Alasannya datanya memang berbentuk tabel, nama dan saldo, tidak ada yang bersarang.

## Dua cara menyimpan, saya pilih yang mana

Duck menawarkan dua pendekatan dan menyuruh saya memilih sendiri:

```
baca sekali di awal, kerja di memori, tulis sekali di akhir
baca dan tulis setiap aksi
```

Saya pilih yang kedua, karena terasa lebih mudah diikuti: setiap selesai setor atau tarik, langsung disimpan. Jadi tidak ada keadaan "sudah berubah tapi belum tersimpan".

Yang saya simpulkan sendiri waktu ditanya: setor dan tarik itu **mengubah**, jadi harus menulis. Lihat saldo cuma **membaca**, tidak perlu menulis apa-apa. Menambah nama baru juga menulis.

Dan untuk menyimpannya pakai mode `w`, bukan `a`. `w` menimpa seluruh isi file dengan data terbaru, `a` menambahkan di bawah. Karena yang saya simpan itu keadaan terakhir, bukan riwayat, yang cocok `w`.

## Mode default open ternyata "r"

Saya sempat menjawab default-nya `None`. Salah. Default `open()` itu `"r"`, artinya read. Jadi waktu cuma mau membaca, mode-nya memang tidak perlu ditulis.

## newline="" itu untuk apa

Kalau tidak dipakai, muncul **baris kosong ekstra** di antara data waktu menulis CSV. Ini yang dianjurkan dokumentasi untuk file CSV.

## DictWriter dan DictReader

| yang dipakai | tugasnya |
|---|---|
| `fieldnames` | daftar nama kolom |
| `writeheader()` | menulis baris judul, isinya otomatis dari fieldnames |
| `writerow()` | menulis SATU baris |
| `writerows()` | menulis BANYAK baris sekaligus |
| `DictReader` | pasangannya untuk membaca, hasilnya tiap baris jadi dictionary |

Satu hal yang saya belum selesaikan: `writerow` butuh satu dictionary berbentuk `{"name": ..., "balance": ...}`, sedangkan dictionary saya bentuknya `{nama: saldo}`. Dua bentuk itu tidak sama, jadi harus diubah dulu.

## Salah indentasi: menulis ke file yang sudah ditutup

Kesalahan pertama hari ini. `writer` saya buat di dalam blok `with`, tapi `writeheader()` dan `writerow()` saya taruh di luar blok itu.

Yang Duck tanyakan: apa yang terjadi pada file begitu keluar dari blok `with`? Filenya sudah ditutup. Menulis ke file yang sudah ditutup tentu tidak bisa.

Jadi indentasi di sini bukan soal rapi-rapian. Posisi barisnya yang menentukan filenya masih terbuka atau tidak.

## Salah urutan: file menyimpan angka yang lama

Ini temuan yang paling berharga hari ini, dan **tidak ada errornya sama sekali**.

Saya setor 5000 ke ali, layar menunjukkan `ali: 55000`, tapi isi `balance.csv` tetap 50000. Saya kira penyimpanannya rusak.

Ternyata urutannya yang salah. Saya memanggil penyimpanan ke CSV **sebelum** setornya terjadi:

```
tulis ke file   ->  saldo masih yang lama
setor           ->  saldo berubah di memori
program selesai ->  yang di file tidak pernah ikut berubah
```

Yang benar: menyimpan itu paling akhir, sesudah saldonya berubah.

Masuk daftar **"salah tanpa error"** saya, dan sekarang daftarnya makin panjang. Programnya jalan, tidak ada tanda apa pun bahwa ada yang keliru, hasilnya saja salah.

## Dictionary yang di-hardcode mengalahkan file

Pertanyaan saya sendiri ke Duck: kalau nominal aslinya ada di CSV, sedangkan di kode Python saldonya masih ditulis tangan `{"ali": 50000}`, bagaimana cara menyinkronkannya?

Jawabannya: tidak perlu disinkronkan. Yang di-hardcode itu yang dibuang. **File CSV-nya yang jadi sumber kebenaran**, dan dictionary-nya dibangun dari isi file itu waktu program mulai. Kalau keduanya ada, yang di kode akan selalu menang dan menimpa yang di file setiap program dijalankan.

## `{a, b}` itu set, bukan dictionary

Waktu membangun dictionary dari hasil pembacaan, saya tulis `{row['name'], row['balance']}` dan mengira itu dictionary karena ada kurung kurawal.

Saya buktikan sendiri dengan `print(type(...))`, hasilnya `<class 'set'>`.

```
{a, b}      ->  set, tidak ada titik dua
{a: b}      ->  dictionary
a, b        ->  tuple
```

Yang membedakan dictionary itu **titik duanya**, bukan kurung kurawalnya. Ini patokan lama saya lagi: kalau ragu, `type()` yang memutuskan, bukan tebakan dari bentuknya.

## Menimpa lagi, bukan mengisi laci

Dan masih di baris yang sama, kesalahan kedua: `balance = ...` ditaruh di dalam loop. Setiap putaran dictionary-nya dibuat ulang, jadi yang tersisa cuma baris terakhir.

Ini **persis pelajaran Hari 3** yang terulang, cuma tempatnya pindah:

```
balance = ...        ->  MENGGANTI seluruh isinya
balance[key] = ...   ->  MENGISI satu laci, yang lain tetap
```

Saya juga sempat menulis `row['name'] = row['balance']`, dan itu malah mengubah isi `row`, bukan mengisi `balance` sama sekali.

## Angka dari CSV itu teks

Terakhir, yang hampir saya lewatkan: semua yang dibaca dari CSV itu **string**, termasuk saldonya. Kalau langsung dipakai menghitung, `+` tidak akan menjumlahkan.

Jadi waktu memasukkannya ke dictionary, dibungkus `int()` dulu.

## Cara menyisipkan print tanpa merusak kode panjang

Pertanyaan saya: kodenya sudah panjang, apa harus dikomentari dulu semua supaya bisa mengecek satu hal?

Tidak perlu. Cukup **sisipkan satu `print(type(...))` sementara** tepat sesudah baris yang mau diperiksa, jalankan, lalu hapus. Ada juga `debug50` yang bisa berhenti di satu baris tanpa mengubah kode sama sekali, tapi untuk sekadar mengecek tipe, satu baris print jauh lebih cepat.

Ini penanda `print` yang sama yang sudah berkali-kali menolong saya sejak Week 5.

## Yang mau dicoba

- Penyimpanannya masih menulis **satu baris saja** dengan mode `w`. Artinya nama-nama lain di file akan terhapus. Harus menulis semua isi dictionary, bukan satu nama.
- Bentuk `{nama: saldo}` masih perlu diubah jadi `{"name": ..., "balance": ...}` supaya cocok dengan fieldnames.
- Kalau filenya belum ada sama sekali, program akan error waktu mencoba membacanya. Belum ada antisipasinya.
- Menu pilihan 4 (tambah nama baru) belum ada isinya.
- `raise TypeError` untuk nama yang tidak terdaftar perlu ditinjau ulang — nama yang salah itu tetap string, jenisnya benar.
- Langkah 4 dan 5 spesifikasi, tes untuk function pemeriksa jumlah, dan README.

---

## Hari 6 – 10 Desember 2026 — merapikan, dan satu function yang lama tidak jadi-jadi

Hari ini tidak menambah fitur besar, tapi banyak yang dibereskan dari daftar kekurangan kemarin. Dan satu bagian kecil — pemeriksa jumlah uang — memakan waktu paling lama, karena saya salah tiga kali berturut-turut dengan sebab yang berbeda-beda.

## Yang beres hari ini

```
nama file lewat sys.argv, tidak lagi dipaku "balance.csv"
guardrail: terlalu sedikit, terlalu banyak, bukan .csv
file belum ada ditangani os.path.exists
nama baru ikut di-lower()
pilihan asing dijawab, tidak lagi diam
data_csv menerima nama file lewat PARAMETER
pemeriksaan angka dikumpulkan jadi satu function
```

## Guardrail sys.argv, polanya sudah pernah saya pakai

Tiga pemeriksaan di paling atas `main`, sebelum file apa pun disentuh: jumlah argumen kurang, jumlah argumen lebih, dan nama file tidak berakhiran `.csv`. Semuanya pakai `sys.exit` dengan pesan.

Ini pola Lines of Code di Pset 6 tanggal 24 Oktober, cuma soalnya berbeda. Periksa dulu, berhenti kalau salah, dan baru sesudah itu program yang sebenarnya mulai.

## Mode "w" di awal program menghapus data tiap kali dijalankan

Waktu menangani "file belum ada", saya buat file kosong dulu di awal `main`. Tapi saya menaruhnya tanpa syarat, jadi dia jalan **setiap kali** program dibuka.

Akibatnya: saya menambahkan nama azko, tersimpan, lalu saya jalankan lagi untuk menyetor — azko hilang. Mode `w` mengosongkan file yang sudah ada, dan itu terjadi sebelum pembacaan.

Obatnya `os.path.exists`: buat file kosong **hanya kalau** memang belum ada.

```
file belum ada  ->  buat kosong, lalu baca (hasilnya dictionary kosong)
file sudah ada  ->  langsung baca
```

## UnboundLocalError lagi, dan kali ini di luar function

Sempat saya taruh penulisan ke file di atas `try`, padahal `balance` baru dibuat di dalam `try`. Hasilnya:

```
UnboundLocalError: cannot access local variable 'balance'
where it is not associated with a value
```

Patokan dari Week 9 terbukti lagi: namanya **ada** sebagai lokal, tapi belum diisi. Dan memang hanya bisa terjadi di dalam function — ini di dalam `main`.

Pertanyaan yang menyelesaikannya bukan soal error-nya, tapi soal niatnya: saya mau **membuat file**, bukan **mengisi file**. Begitu itu jelas, isi bloknya memang tidak perlu apa-apa.

## data_csv mengambil sendiri dari luar

Kesalahan rancangan, bukan error. `data_csv` menerima dictionary lewat parameter, tapi nama filenya dia ambil sendiri dari `sys.argv[1]`.

Akibatnya function itu **tidak bisa dites**, karena waktu pytest yang menjalankan, isi `sys.argv` bukan nama file saya.

Ini pelajaran yang sama dengan Seasons tanggal 17 November, waktu `convert` memanggil `date.today()` sendiri lalu tesnya jadi bom waktu. Dan sama dengan Hari 3 project ini, waktu saldo harus lewat parameter. Bentuknya beda-beda, intinya satu: **yang dibutuhkan function harus masuk lewat pintu depan.**

Nama parameternya sempat saya tulis `argv`, lalu diperbaiki jadi `filename` — `argv` itu seluruh daftar argumen, sedangkan yang masuk cuma satu nama file.

## Pemeriksa jumlah: tiga kali salah

Ini bagian yang paling lama. Aturannya ada tiga: bukan angka, angka minus, angka nol. Tujuannya mengumpulkan ketiganya ke satu function supaya bisa dites.

**Salah pertama: `input()` ikut masuk ke dalam function.** Itu justru membatalkan seluruh tujuannya, karena pytest tidak bisa mengetik ke `input()`. Yang pindah cuma `int()`-nya.

**Salah kedua: `int()` masih di main, cuma pindah ke dalam kurung.**

```
catch_error(int(input("Deposit: ")))
```

Python menyelesaikan kurung paling dalam dulu, jadi urutannya:

```
input()      ->  "lima"
int("lima")  ->  meledak DI SINI, masih di main
catch_error  ->  tidak pernah sempat dipanggil
```

Petunjuknya ada di terminal: pesannya tidak berubah sama sekali.

**Salah ketiga: `if not int(n)` saya kira memeriksa "bukan angka".** Ternyata bukan. `not int(...)` cuma bernilai True kalau angkanya **nol**, jadi baris itu mengerjakan hal yang sama dengan `n <= 0` di bawahnya. Yang menolak `"lima"` itu `int()` sendiri, bukan `not`.

Dan hasil konversinya terbuang karena tidak ditampung — `int(n)` tidak mengubah `n`, pelajaran lama sejak 6 Oktober.

## except yang cuma print, dan None yang keempat kalinya

Setelah `int()` masuk ke dalam, saya bungkus `try/except` lalu di dalam `except` saya **print** pesan sendiri. Hasilnya dua pesan sekaligus:

```
Must be integer not string
int() argument must be a string, a bytes-like object
or a real number, not 'NoneType'
```

Telusurannya:

```
int("lima") gagal              ->  ValueError
except menangkap, lalu print   ->  pesan pertama
function habis tanpa return    ->  menyerahkan None
deposit menerima None
int(None)                      ->  TypeError, pesan kedua
```

Jadi pesan kedua itu akibat dari pesan pertama. Pembedaan yang saya dapat:

```
raise  ->  menghentikan, error merambat naik
print  ->  memberi tahu, lalu program JALAN TERUS
```

Saya menangkap error-nya, memberi tahu pemakai, lalu programnya melanjutkan seolah tidak terjadi apa-apa — padahal tidak ada angka yang dihasilkan. Dan jalur `except` tidak punya `return`, jadi hasilnya `None`.

Ini **keempat kalinya** bentuk yang sama: `shuffle` jadi None, `hello.py` yang print bukan return, `square` yang cuma mencetak, sekarang `except` yang cuma print.

Satu konfirmasi kecil yang menyenangkan: pesan keduanya `TypeError`, bukan ValueError. `None` itu salah **jenis**. Aturan 18 November terbukti lagi.

## try/except itu sendiri percabangannya

Pertanyaan saya: untuk mendeteksi "ini bukan angka", perlu `if` dulu tidak?

Tidak perlu.

```
try     ->  jalur kalau konversinya BERHASIL
except  ->  jalur kalau konversinya GAGAL
```

Yang mendeteksi itu `int()` sendiri. Dan `raise` tidak bisa ditaruh langsung di bawah `n = int(n)`, karena baris itu cuma jalan kalau konversinya berhasil — setiap angka sah pun akan ikut ditolak.

Alasan tidak memakai `if` untuk memeriksa dulu itu **Pythonic**, catatan saya 5 Oktober: coba dulu lalu tangkap kalau gagal. Tidak ada satu pembanding sederhana yang bisa menjawab "teks ini angka atau bukan" untuk semua kasus — minus, spasi di ujung, titik desimal, semuanya punya celah. `int()` sudah tahu semua aturannya.

## raise telanjang lawan raise bernama

```
raise ValueError("pesanku")  ->  error BARU, dengan pesan saya
raise                        ->  melempar ULANG yang tadi, pesannya tetap milik Python
```

`raise` telanjang sah, tapi cuma di dalam `except`. Karena tujuan saya mengganti pesannya, yang dipakai bentuk pertama.

Dan nama sesudah `except` itu urusan yang berbeda dari nama sesudah `raise`:

```
except <nama>  ->  error APA yang saya tangani
raise <nama>   ->  error APA yang saya laporkan ke atas
```

Dua keputusan terpisah, tidak harus sama.

## except telanjang: ditolak

Saya sempat mengusulkan `except:` tanpa nama supaya seragam dan enak dibaca. Ternyata itu jebakan yang sudah dua kali ada di catatan saya.

`except:` menangkap **semuanya** — termasuk salah ketik nama saya sendiri (`NameError`) dan Ctrl+C waktu saya mau menghentikan program. Semuanya ditelan jadi satu pesan, dan petunjuk letak kesalahannya hilang.

Catatan 8 Oktober: jangan menangkap NameError. Catatan 8 Desember: `except` yang terlalu lebar menyembunyikan traceback. Ini bentuk paling lebar dari keduanya.

Dan premis "supaya konsisten" itu sendiri keliru, karena dua nama itu menjawab pertanyaan yang berbeda.

## Kosakata

| Kata/frasa | Arti dalam konteks |
|---|---|
| guardrail | pagar pengaman; pemeriksaan di depan sebelum program yang sebenarnya jalan |
| re-raise | melempar ulang error yang baru saja ditangkap |
| validate | memeriksa apakah isiannya sah |

## Yang mau dicoba

- Ganti nama `catch_error` jadi `check_amount` — dia tidak menangkap error, dia memeriksa jumlah dan mengubah teks jadi angka.
- Putuskan pemeriksaan kedua di `deposit` dan `withdraw`: dibuang, atau dibiarkan sebagai pelindung. Kalau dibiarkan, **samakan urutannya** — sekarang `deposit` memeriksa nama dulu, `withdraw` memeriksa angka dulu.
- Membaca file masih menempel di `main`, belum jadi function. Menulis sudah punya, membaca belum.
- `data_csv` tetap jalan di pilihan 3 dan di `else`, padahal tidak ada yang berubah.
- Dua komentar masih bahasa Indonesia.
- `b.get(n)` sesudah penjaga `if n not in b` itu mubazir; di titik itu namanya pasti ada.
- **`test_project.py` belum ada sama sekali.** Tiga function wajibnya sudah siap dites.
- README.md.

---

## Hari 7 – 11 Desember 2026 — project.py selesai, dan dua kali hijau palsu

Hari terpanjang sejauh ini. Tidak ada pemanasan, langsung project dari pagi. Hasilnya `project.py` dan `test_project.py` selesai, tinggal README.

Dua kali hari ini pytest saya hijau padahal programnya rusak. Itu pelajaran terbesarnya.

## Pemeriksaan yang memberi rasa aman palsu

```
def deposit(a, b, n):
    check_amount(a)      <- hasilnya tidak ditampung
```

Kelihatannya `deposit` terlindungi. Padahal kalau dia dikirimi teks, `check_amount` memang memeriksanya dan lolos, tapi `a` tetap teks karena hasilnya dibuang — lalu meledak satu baris di bawahnya waktu dijumlahkan.

Jadi penjaganya lewat, programnya tetap gagal. Memeriksa tanpa menampung itu bukan perlindungan.

## Keputusan: siapa yang bertanggung jawab atas angka bersih

Dua pilihan yang sama-sama sah, dan saya harus memilih satu:

```
check_amount di main saja      satu aturan satu tempat
                               deposit terima angka, kontraknya jelas

check_amount juga di deposit   function melindungi dirinya sendiri
                               tapi aturan yang sama ada di dua tempat
```

Saya pilih yang pertama. `main` yang berurusan dengan manusia, `check_amount` yang membersihkan, `deposit` dan `withdraw` menerima yang sudah bersih lalu langsung berhitung.

Yang sempat membuat saya ragu: "kalau dites kan tidak lewat `main`, berarti tidak ada yang membersihkan". Ternyata itu salah paham — **di dalam tes tidak ada pemakai yang bisa salah ketik.** Nilainya saya sendiri yang menulis, sengaja. Kalau saya mengirim `-5000`, itu karena saya memang mau tahu apa yang terjadi.

Akibatnya pembagian tesnya jadi rapi:

```
tolak minus, nol, bukan angka   ->  milik check_amount
5000 + 2000 = 7000, nama asing  ->  milik deposit
tarik melebihi saldo            ->  milik withdraw
```

## choice tidak perlu diubah jadi angka

Pertanyaan yang menyelesaikan satu masalah sekaligus: untuk apa `choice` dikonversi? Saya tidak menghitung apa pun dengannya, cuma membandingkan.

```
choice == 1     perlu int() dulu, dan int() bisa meledak
choice == "1"   tidak perlu konversi sama sekali
```

Begitu `int()` dibuang, tidak ada lagi yang bisa meledak di situ. Ketik `lima`, ketik `7`, ketik apa pun — semuanya tidak cocok dengan pilihan mana pun lalu jatuh ke `else`. Dua jenis kesalahan jadi satu.

## Hijau palsu pertama: tes yang menolak karena alasan yang salah

```
withdraw(6000, {"ali": 5000}, "alif")
```

Maksud saya menguji "tarik melebihi saldo". Tapi `alif` tidak terdaftar, jadi yang melempar itu penjaga nama di baris atas, dan **aturan saldo tidak pernah kebagian giliran**. Tesnya lolos, aturan yang saya kira diuji tidak pernah disentuh.

Patokan saya sendiri dari 30 November berlaku lagi: *kalau sebuah percobaan bisa dijelaskan tanpa satu baris di dalamnya, berarti baris itu yang sebenarnya jadi buktinya.*

## Hijau palsu kedua: baris penyimpan yang hilang

Waktu merapikan `deposit`, baris `b[n] = total` ikut terbuang. Jadi:

```
total = b[n] + a    menghitung
                    (baris penyimpan HILANG)
return f"..."       melaporkan angka yang tidak pernah disimpan
```

Layar bilang `ali: 10000`, dictionary tetap 5000, lalu file ikut menyimpan 5000.

Dan pytest **tetap hijau**, karena tes saya cuma memeriksa kalimat yang dikembalikan. Padahal `deposit` mengerjakan dua hal: mengubah dictionary dan melaporkan. Yang kedua saja yang diuji.

Pelajarannya: kalau sebuah function punya efek di luar nilai yang dikembalikan, efeknya harus punya tesnya sendiri. Dictionary-nya diberi nama dulu di dalam tes, lalu diperiksa sesudah function dipanggil.

## b.get(n) sesudah penjaga

Bukan bug, tapi menyesatkan:

```
if n not in b:
    raise ...
total = b.get(n) + a    <- di titik ini namanya PASTI ada
```

`.get()` dipakai kalau kita siap menerima kosong. Di situ sudah dipastikan tidak kosong, jadi `b[n]` lebih jujur. Dan kalau penjaganya suatu saat berubah, `b[n]` meledak jelas dengan `KeyError`, sedangkan `.get()` diam lalu meledak satu baris kemudian sebagai `NoneType` — persis yang saya tabrak Hari 3.

Yang saya tanyakan dan ternyata bukan redundant: penjaganya sendiri. Dia mengerjakan dua hal yang tidak bisa dikerjakan `b[n]`:

```
tanpa penjaga   KeyError: 'alif'  ->  tidak tertangkap except saya, program mati
dengan penjaga  ValueError        ->  tertangkap, pesannya bahasa manusia
```

## Bentuk ringkas yang saya tolak

Dua baris hitung-lalu-simpan bisa dipadatkan jadi `b[n] += a`. Saya memilih tetap memakai variabel bernama, karena lebih jelas dibaca. Rambu untuk nanti: jangan tertukar jadi `=+`, itu jebakan Little Professor 15 Oktober yang tidak error sama sekali.

## Nama function dan pasangannya

`data_csv` diganti jadi `save_balance`. Function itu mengerjakan sesuatu, jadi namanya kata kerja, dan kata kerjanya harus menyebut arahnya — menulis, bukan membaca. Pasangannya `load_balance`.

```
save_balance(b, filename)   menerima dictionary + nama file  ->  menulis
load_balance(filename)      menerima nama file               ->  mengembalikan dictionary
```

Dua nama yang arahnya berlawanan bikin kodenya langsung terbaca.

## Letak, bukan urutan

Saya kira `save_balance` yang ikut jalan di pilihan 3 bisa diperbaiki dengan menukar urutan cabangnya. Ternyata tidak ada hubungannya: dia ada **di luar seluruh blok if**, jadi jalan sesudah cabang mana pun. Yang menentukan letaknya di dalam atau di luar cabang, bukan urutannya.

Jadi panggilannya dipindah ke tiga cabang yang mengubah data. Pilihan 3 cuma membaca, `else` tidak terjadi apa-apa.

## Kesalahan lama yang terulang untuk ketiga kalinya

`load_balance` versi pertama saya tulis tanpa parameter, mengambil sendiri `sys.argv[1]` dari dalam. Padahal kemarin saya baru memperbaiki hal yang sama persis di `save_balance`, dan sebelumnya di Seasons 17 November waktu `convert` memanggil `date.today()` sendiri.

Bentuknya beda-beda, intinya satu: **yang dibutuhkan function harus masuk lewat pintu depan.** Kalau tidak, dia tidak bisa dites.

Janggalnya juga kelihatan kalau dibaca berdampingan — satu menerima nama file, satu mengambil sendiri, padahal sepasang.

## None untuk kelima kalinya

```
def load_balance(filename):
    try:
        ...                      <- tidak ada return di jalur ini
    except FileNotFoundError:
        return balance           <- return cuma di jalur GAGAL
```

Jadi kalau filenya **ada** — keadaan yang terjadi hampir setiap saat — function ini selesai tanpa `return` dan menyerahkan `None`. Lalu `balance = None`, dan `if n not in None` meledak.

Daftar None saya sekarang: `shuffle`, `hello.py`, `square`, `except` yang cuma print, dan sekarang `return` yang cuma dipasang di satu cabang.

Dan lagi-lagi pytest hijau, karena `load_balance` tidak punya satu pun tes.

## File yang belum ada: dijawab, bukan diperingatkan

Saya sempat mengira cukup `print` peringatan di dalam `except`. Salah, dan itu kembali ke jebakan yang sama:

```
cuma print  ->  function tidak menyerahkan apa-apa, hasilnya None
return {}   ->  main dapat dictionary kosong, menu tetap jalan
```

Dan dari sisi pemakainya: file belum ada itu **keadaan normal** untuk orang yang baru pertama kali menjalankan program, bukan kesalahan. Tidak ada yang perlu diperingatkan.

Saya juga sempat berpikir memanggil `save_balance` duluan supaya filenya tercipta. Itu justru bug 10 Desember kemarin — mode `"w"` mengosongkan file yang sudah ada, dan semua saldo hilang tiap program dibuka.

## Kenapa except-nya di load_balance, bukan di main

Errornya sebenarnya merambat naik sampai ke `try` milik `main`. Tapi `except` saya cuma `TypeError` dan `ValueError`, jadi `FileNotFoundError` lewat begitu saja. Programnya mati bukan karena tidak ada `try`, tapi karena **tidak ada `except` yang cocok**.

Dan yang tahu harus berbuat apa saat filenya tidak ada itu function pembacanya sendiri — dia yang bisa menjawab "berarti datanya kosong". `main` cuma bisa mencetak pesan.

Setelah itu `os.path.exists` dan `import os` dihapus, tiga hal berkurang dan satu `except` bertambah.

## Dua rapian terakhir di load_balance

`balance = {}` dipindah ke **atas** `try`. Sebelumnya dia lahir di dalam `try`, dan walaupun aman karena barisnya paling atas, `except`-nya jadi bergantung pada baris yang ada di dalam `try` — kalau urutannya bergeser sedikit, kena `UnboundLocalError`.

Lalu dua `return balance` yang isinya sama persis disatukan jadi satu di paling bawah, `except`-nya cukup `pass`. Satu jalan keluar, dan `pass` menyatakan dengan jelas: filenya tidak ada, dan itu memang tidak apa-apa.

## Dua percobaan penutup

```
python project.py balance.csv   (file lama, pilih 3)   ->  ali: 69000
python project.py baru.csv      (file baru, pilih 4)   ->  azka tersimpan
```

Dua-duanya jalan. `project.py` selesai.

## Komentar: tulis KENAPA

Komentar yang mengulang isi barisnya tidak menambah apa-apa. Yang berharga dibaca berbulan-bulan lagi itu **keputusan**, karena kode tidak bisa menceritakan alasannya sendiri.

Lima yang akhirnya saya tulis: kenapa file yang belum ada dijawab data kosong, kenapa `check_amount` menerima teks, kenapa `deposit` mempercayai angkanya, kenapa `save_balance` memakai mode `"w"`, dan kenapa penyimpanan cuma di cabang yang mengubah.

Kesalahan kecil yang lucu: dua instruksi perbaikan ikut tersalin jadi komentar (`# Move it closer to the branch:`). Komentar itu untuk pembaca kodenya, bukan catatan untuk diri sendiri.

## README: masalahnya bukan grammar

Draf pertama saya tulis dengan bantuan DeepL. Grammar-nya benar, tapi **ragamnya lisan** — karena saya mendikte, dan DeepL menerjemahkan dengan setia termasuk kebiasaan bicara saya. Kata "kayak gitu" jadi "like that" dan muncul belasan kali.

Itu yang tidak bisa diperbaiki alat terjemahan: dia menerjemahkan persis apa yang saya ucapkan, bukan memutuskan mana yang perlu ditulis.

Kesalahan isi yang masih harus saya betulkan:

```
nama function salah      "set balance" dan "check mounts"
load_balance disebut membuat file   padahal cuma membaca
argumen disebut ada dua             padahal pemakai cuma mengetik satu
alasan "w" terbalik                 yang disimpan keadaan terakhir, bukan riwayat
check_amount belum diuraikan        ditulis "six functions", yang dijelaskan lima
tes bukan angka ditulis terbalik    yang ditolak teks yang BUKAN angka
```

Pelajarannya sama dengan kode dari Duck: hasil alat bantu itu **dibaca ulang, bukan langsung ditempel.**

---

# Hari 8 - 12 Desember

Hari terakhir. Tidak ada kode baru yang saya tulis, tapi justru di sini saya menemukan hal yang paling penting: **terkirim itu bukan berarti lulus.**

## requirements.txt yang hampir ketinggalan

Waktu saya baca ulang spesifikasi CS50, ada satu file yang sama sekali belum saya buat: `requirements.txt`. Project saya cuma memakai `csv` dan `sys`, dan dua-duanya sudah bawaan Python, jadi isinya memang kosong. Tapi filenya tetap harus ada.

Membuatnya dari terminal:

```
touch requirements.txt
```

Pelajarannya: daftar syarat itu dibaca ulang satu per satu sebelum menyetor, bukan diingat-ingat. Sama seperti sebelum setoran hafalan, saya cek dulu batas ayatnya di catatan, bukan mengandalkan ingatan.

## Video demo

Syarat videonya saya catat biar tidak salah lagi:

```
durasi            maksimal 3 menit
slide pembuka     judul project, nama, username GitHub dan edX, kota, negara, tanggal
upload            YouTube, pilih UNLISTED, bukan private
```

Saya sempat salah paham soal *unlisted* dan *private*. Yang *private* cuma bisa dibuka oleh saya sendiri, jadi pemeriksa tidak akan bisa melihat apa pun. Saya cek ulang lewat jendela incognito, dan videonya memang terbuka. Durasi akhir 1 menit 39 detik.

## Submit

```
submit50 cs50/problems/2022/python/project
```

Setelah itu repo `me50/azkafarhanm` sudah berisi README.md, project.py, test_project.py, requirements.txt, dan file CSV-nya.

Lalu formulir video, lalu buka cs50.me/cs50p supaya penilaiannya jalan.

## Yang bikin kaget: gradebook

Begitu gradebook terbuka, ada tiga yang belum tercentang:

```
Week 1    Meal Time
Week 4    Adieu, Adieu
Week 5    Re-requesting a Vanity Plate
```

Padahal di `me50` cabangnya ada semua. Artinya ketiganya **memang pernah saya kirim**, tapi waktu dikirim `check50` belum hijau. Jadi masuk, tapi tidak dinilai.

Ini yang saya sebut terkirim bukan berarti lulus. Seperti setoran yang sudah saya baca di depan ustadz tapi belum lolos karena masih ada yang keliru - tercatat hadir, nilainya belum ada.

Saya jalankan ulang `check50` satu per satu:

```
meal      semua hijau
adieu     semua hijau
plates    sempat gagal
```

Yang `plates` keluar pesan:

```
You seem to be missing these required files: test_plates.py
```

Saya bingung karena file tesnya jelas sudah saya buat. Ternyata saya menjalankannya dari folder `plates`, padahal file tesnya ada di folder `test_plates`. Setelah pindah folder, hijau.

```
cd ../test_plates
```

Pelajarannya: `check50` memeriksa isi **folder tempat saya berdiri sekarang**, bukan seluruh komputer. Kalau saya berdiri di tempat yang salah, yang dilaporkan hilang itu sebenarnya cuma tidak terlihat dari situ.

Setelah ketiganya saya submit ulang, gradebook hijau semua.

## edX

Gradebook minta akun edX dulu sebelum mau menampilkan nilai, dan saya belum punya. Setelah daftar gratis, saya malah dilempar ke halaman depan edX - jadi harus kembali dan menekan **LINK MY EDX ACCOUNT** sekali lagi.

## Sertifikat

Keluar di `certificates.cs50.io` setelah gradebook hijau seluruhnya. Satu catatan kecil untuk nanti: **tidak ada tanggalnya**, cuma tahun (`in the year two thousand twenty-six`). Jadi tidak perlu dikejar harus di-generate di tanggal tertentu.

## Kosakata

```
unlisted      tidak muncul di pencarian, tapi siapa pun yang punya link bisa membuka
private       hanya pemilik akun yang bisa membuka
gradebook     daftar nilai
branch        cabang di git; di me50, satu cabang untuk satu tugas yang disetor
