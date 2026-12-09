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
