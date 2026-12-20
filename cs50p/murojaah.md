# Murojaah CS50P

Catatan menulis ulang soal lama dari layar kosong.
Aturan: tidak membuka kode lama, tidak bertanya ke AI, Copilot dimatikan. Boleh buka dokumentasi.
Jadwal: setiap Minggu jam 05.20.

| No | Soal | Tanggal | Waktu | Hasil |
|---|---|---|---|---|
| 1 | Math Interpreter (Pset 1) | 4 Okt | 60 menit | check50 6/6 |
| 2 | Vanity Plates (Pset 2) | 5 Okt | 60 menit | check50 10/10 |
| 3 | Making Faces (Pset 0) | 11 Okt | 60 menit | check50 4/4 |
| 4 | Meal Time (Pset 1) | 17 Okt | 90 menit | check50 7/7 |
| 5 | Tip Calculator (Pset 0) | 25 Okt | 60 menit | check50 3/3 |
| 6 | Indoor Voice (Pset 0) | 1 Nov | 10 menit | check50 4/4 |
| 7 | CS50 P-Shirt (Pset 6) | 4 Nov | 90 menit | check50 13/13 |
| 8 | Fuel Gauge (Pset 3) | 8 Nov | 60 menit | check50 15/15 |
| 9 | Einstein (Pset 0) | 15 Nov | 60 menit | check50 4/4 |
| 10 | File Extensions (Pset 1) | 22 Nov | 90 menit | check50 14/14 |
| 11 | Bank (Pset 1) | 29 Nov | 20 menit | check50 7/7 |
| 12 | Coke Machine (Pset 1) | 6 Des | 60 menit | check50 7/7 |

---

## Murojaah 1: Math Interpreter, ditulis ulang dari layar kosong (4 Oktober 2026)

Waktu mengerjakan: 60 menit
Hasil: check50 hijau semua (6/6)
Aturan: tidak membuka kode lama, tidak bertanya ke AI, Copilot dimatikan. Boleh buka dokumentasi.

Yang saya cari di dokumentasi:
- Cara menampilkan satu angka di belakang koma. Nama resminya di dokumentasi Python adalah "format specification mini-language", bagian precision.

Error yang saya temui:
- `SyntaxError: invalid syntax` karena saya menulis tiga variabel berjajar tanpa operator. Python tidak tahu maksudnya apa.
- `TypeError: unsupported format string passed to tuple.__format__` karena di dalam curly braces saya menulis beberapa nilai dipisah koma. Koma itu membuat Python mengikatnya jadi satu paket namanya tuple. Aturan desimal tidak bisa dipakai untuk satu paket berisi beberapa angka.
- Saya juga sempat pakai `d`. Ternyata `d` itu untuk bilangan bulat (int), sedangkan untuk float pakai `f`.
- `TypeError: unsupported operand type(s) for +: 'float' and 'str'` karena saya menjumlahkan angka dengan y, padahal y isinya operator (tulisan), bukan angka kedua. Harusnya angka pertama dengan angka ketiga.
- Aturan desimal sempat saya tulis di luar curly braces lagi, jadi ikut tercetak sebagai tulisan. Ini kesalahan yang sama seperti waktu pertama mengerjakan.
- check50 sempat merah di "2 - 3" dengan actual kosong. Kalau tidak ada case yang cocok, match diam saja, tidak error dan tidak mencetak apa-apa.

Yang saya pelajari:
- Yang membuat tuple itu komanya, bukan kurungnya. `print(x, y, z)` tidak error, karena komanya memisahkan argument untuk print.
- Di dalam curly braces f-string, Python hanya mau satu nilai. Aturan setelah titik dua berlaku untuk seluruh isi curly braces, bukan cuma ke nilai yang paling dekat.
- Bedanya dengan not: not justru menempel ke syarat yang paling dekat, kecuali diberi kurung.
- Perhitungan boleh langsung ditulis di dalam curly braces f-string. Waktu pertama mengerjakan, saya membuat variabel result. Kemungkinan dulu saya kena error yang sama (salah variabel), lalu mengira format string-nya yang tidak bisa.
- Kode lama dan kode baru beda bentuk tapi logikanya sama. Yang baru lebih ringkas karena split langsung ditempel ke hasil input.

Perbandingan dengan pertama kali:
- Pertama kali (24 September) masih dibantu arahan. Sekarang dari layar kosong, error saya baca dan perbaiki sendiri.
- Murojaah berikutnya: sekitar awal November. Bandingkan waktunya.

---

## Murojaah 2: Vanity Plates, ditulis ulang dari layar kosong (5 Oktober 2026)

Waktu mengerjakan: 60 menit
Hasil: check50 hijau semua (10/10)
Yang saya buka: catatan GitHub saya sendiri (pset-2.md, tidak berisi kode jawaban) dan dokumentasi Python. Kode lama tidak dibuka, tidak bertanya ke AI.

Yang membuat saya tersendat:
- Aturan "angka pertama tidak boleh 0". Saya perlu memikirkan ulang cara pakai variabel penanda: cek 0 hanya selama penanda masih False, sesudah ketemu angka pertama penanda jadi True.
- Pengecekan isalnum. Saya sempat menulis `c.isalnum()` di bawah loop, padahal seharusnya `s.isalnum()`.

Kenapa `c.isalnum()` membuat PI3.14 lolos (Valid):
- Variabel loop c tetap ada setelah loop selesai, dan isinya huruf terakhir, yaitu "4".
- Jadi `c.isalnum()` di bawah loop cuma mengecek "4", bukan seluruh plat.
- Titik di PI3.14 juga lolos di dalam loop, karena titik bukan angka dan bukan huruf, jadi tidak ada if yang menanganinya. if yang False hanya melewati isinya, tidak membuat pengecekan gagal.
- Python tetap membaca semua baris dulu sampai selesai. Yang benar: `s.isalnum()`, cek seluruh plat.

Setelah lulus, bahas versi yang lebih ringkas:
- `plate == False` bisa ditulis `not plate`.
- `int(c) == 0` bisa ditulis `c == "0"`. c itu teks, jadi bandingkan dengan nol yang pakai tanda kutip.
- `else` sesudah `return False` tidak perlu. Kalau return jalan, function berhenti. Kalau Python masih sampai ke baris berikutnya, artinya return tidak jalan. Jadi `plate = True` cukup ditulis sejajar dengan if.
- Pola yang saya catat: kalau if diakhiri return, biasanya else-nya bisa dibuang dan isinya diturunkan sejajar dengan if.
- Kalau `plate = True` ditaruh di dalam if tepat di bawah `return False`, baris itu tidak akan pernah jalan. Namanya dead code.
- Ringkas itu bagus, tapi mudah dibaca lebih penting.

Yang masih mau dicoba:
- Tulis versi ringkasnya di file `plates2.py`, telusuri CS50 dan CS05 dengan tangan, lalu jalankan check50 lagi.

---

## Murojaah 3: Making Faces, ditulis ulang dari layar kosong (11 Oktober 2026)

Waktu mengerjakan: 60 menit
Hasil: check50 hijau semua (4/4)
Aturan: tidak membuka kode lama, tidak bertanya ke AI, Copilot dimatikan. Kali ini saya juga tidak membuka dokumentasi dan catatan GitHub. Murni dari ingatan.

Error dan kendala yang saya temui:
- check50 sempat merah 2 dari 4. Programnya jalan tanpa error, tapi emoji cemberut yang saya pakai salah wajah. Ketahuannya dengan membandingkan expected dan actual karakter demi karakter.
- `\n` di ujung actual itu normal, cuma tanda baris baru dari print. Bukan itu penyebab merahnya.
- check50 berkali-kali "Could not connect to GitHub". Ternyata bukan internet saya: `curl -I https://github.com` hasilnya HTTP/2 200. Gangguannya di jalur check50, dan setelah dicoba ulang akhirnya tersambung.
- `git` di folder CS50 memang sengaja dimatikan, jadi "Git is disabled" itu bukan error.

Perbandingan dengan kode lama:
- Kode baru saya pakai if sebelum replace, jadi barisnya lebih banyak. Kode lama langsung return hasil replace yang disambung dua kali, tanpa if.
- Ternyata if itu tidak perlu. Kalau tidak ada yang diganti, replace mengembalikan tulisan apa adanya.

Jebakan yang saya temukan setelah check50 hijau:
- Syarat saya: `":)" or ":(" in emoji`. Kelihatannya benar, tapi salah.
- `in` hanya menempel ke yang paling dekat, yaitu `":("`. Di kiri or tinggal `":)"` sendirian, tanpa pertanyaan.
- String yang ada isinya selalu dianggap True. Saya buktikan dengan `bool(":)")` hasilnya True. Jadi syarat itu SELALU benar, apa pun inputnya. Pengecekan senyum tidak pernah benar-benar terjadi.
- Yang benar: dua pertanyaan lengkap di kiri dan kanan or, yaitu `":)" in emoji or ":(" in emoji`. Tidak perlu tanda kurung.
- Setelah syaratnya saya betulkan, input `hello` malah mencetak `None`. Karena syaratnya False, isi if dilewati, function selesai tanpa return, lalu diam-diam mengembalikan None.
- Padahal soal minta `hello` dikembalikan apa adanya. Jadi versi yang "dibetulkan" itu salah, padahal check50 hijau. check50 tidak menguji input tanpa emotikon.
- Kesimpulan: versi lama tanpa if justru yang paling benar dan paling sederhana.

Murojaah konsep (dijawab dari ingatan):
1. Aturan desimal di f-string: lancar. Aturannya harus di dalam curly braces. Kalau di luar, tidak error tapi ikut tercetak sebagai tulisan. Yang membuat tuple itu komanya, bukan kurungnya.
2. Function tanpa return: awalnya saya kira "tidak ada apa-apa". Ternyata mengembalikan None, dan None itu tetap sebuah nilai (seperti amplop kosong yang tetap sampai). if menganggap None sebagai False, begitu juga 0 dan "" (string kosong).
3. Fuel Gauge: lancar setelah diingatkan konteks soalnya. Pengecekan yang menentukan reprompt harus di dalam loop sebelum break. Kalau di luar loop, program sudah tidak bisa bertanya lagi. Yang ditolak: angka negatif dan X > Y. X > Y sama dengan lebih dari 100%, misalnya 3/2 = 150%, tangki tidak mungkin lebih dari penuh.

Yang saya pelajari:
- Kode yang lulus check50 belum tentu bebas jebakan. Uji sendiri juga input yang tidak diuji check50.
- `in`, seperti `not`, menempel ke yang paling dekat.
- Kalau gagal tersambung, cek dulu masalahnya di mana (internet atau alatnya) sebelum panik.

Perbandingan dengan pertama kali:
- Pertama kali (19 September) saya kena TypeError dan NameError karena hasil convert tidak ditangkap. Sekarang bagian itu langsung benar dari ingatan.
- Murojaah berikutnya untuk soal ini: sekitar pertengahan November.

---

## Murojaah 4: Meal Time, ditulis ulang dari layar kosong (17 Oktober 2026)

Waktu mengerjakan: 90 menit
Hasil: check50 hijau semua (7/7)
Aturan: tidak membuka kode lama, tidak bertanya ke AI, Copilot dimatikan. Boleh buka dokumentasi.
Yang saya buka: setelah buntu lebih dari 30 menit, saya buka catatan GitHub saya sendiri (pset-1.md, tidak berisi kode jawaban). Yang saya lupa: cara mengubah 7:30 jadi 7.5. Ternyata menit dibagi 60 (satu jam = 60 menit), lalu ditambah jamnya.

Yang membuat saya tersendat:
- Lagi-lagi saya terlalu fokus di function convert. if elif untuk jam makan saya taruh di dalam convert, padahal convert tugasnya cuma mengubah waktu jadi angka. Yang memutuskan jam makan itu tugas main.
- Akibatnya, kalau jamnya di luar rentang makan (14:00, 21:00), convert selesai tanpa return, hasilnya None, dan None itu ikut ter-print. Saya lama bingung "kok None", malah sibuk mencari cara menghilangkan None-nya, sampai mencoba trik `else: pass`.
- split sempat saya taruh di main. Lalu convert tidak bisa memakai hours dan minutes, karena variabel di main tidak kelihatan dari dalam convert: `NameError: name 'hours' is not defined`.
- Saya sempat bingung convert harus menerima dua bahan (jam dan menit) padahal parameternya satu. Akhirnya ketemu: split dipindah ke dalam convert. convert menerima satu tulisan utuh seperti "7:30", lalu dipecah di dalamnya.
- check50 merah "convert successfully returns decimal hours", expected 7.5, actual Error. Ternyata check50 memanggil convert langsung dengan satu tulisan seperti "7:30". Jadi bentuk convert ditentukan oleh soal, bukan pilihan saya. Secara Python, function boleh saja punya dua parameter, tapi soal ini mau satu.

Error yang saya temui:
- `SyntaxError: invalid syntax` karena menulis `return pass`. pass bukan nilai, jadi tidak bisa di-return.
- `ValueError: not enough values to unpack (expected 2, got 1)` waktu saya ketik `21` tanpa titik dua. split cuma menghasilkan satu potongan, padahal di kiri ada dua variabel. (Soal bilang boleh assume input selalu benar bentuknya, jadi ini cuma percobaan.)
- `NameError: name 'time' is not defined` karena memakai variabel yang sudah saya ganti namanya.
- `SyntaxError: '(' was never closed` karena tanda kutip penutup saya taruh di luar kurung: `print("dinner time)"`.

Murojaah konsep (dijawab dari ingatan):
1. check50 hijau belum tentu bebas celah, karena check50 cuma menguji kasus yang dipilih pembuat soal. Mengecek semua kemungkinan itu mustahil, yang realistis uji per jenis: input normal, input di batas, input salah/aneh. Analogi saya: penguji tahfidz cuma menyimak beberapa ayat yang dia pilih. Santri lancar di ayat itu, belum tentu benar di seluruh surat. Di tes ala Week 5, "diam artinya lulus": penguji pegang mushaf, kalau bacaannya benar dia diam, baru menegur kalau salah.
2. `kartu = random.shuffle(kartu)`: shuffle mengacak list-nya langsung, lalu mengembalikan None. Kalau ditampung, list yang sudah teracak malah tertimpa None. Jadi tidak perlu ditampung ke variabel.
3. try/except: kalau try berhasil, except dilewati dan else dijalankan. Kalau try gagal, except yang jalan. except cuma menjaga baris di dalam try, jadi error di else tidak ditangkap, program crash. Di while True, setelah except jalan, program balik ke awal loop. Yang menghentikan loop cuma break.

Yang saya pelajari:
- Setiap function punya tugasnya sendiri. convert = mengubah, main = memutuskan dan mencetak.
- Variabel di satu function tidak bisa dilihat function lain. Bahan dari luar masuk lewat parameter.
- None sudah muncul tiga kali (Making Faces, shuffle, Meal Time). Polanya sama: function selesai tanpa return, lalu hasilnya dipakai. Kalau melihat None di layar, pertanyaan pertama: function mana yang selesai tanpa return?
- Setelah hijau, rapikan: blok `"""else: pass"""` di bawah return itu dead code (tidak akan pernah jalan), dan komentar #hours #minutes yang sudah tidak dipakai, dihapus.

Perbandingan dengan pertama kali:
- Pertama kali (24 September) saya masih dibantu arahan soal letak split dan `__name__`. Sekarang `if __name__ == "__main__":` langsung saya tulis dari ingatan, dan letak split saya temukan sendiri lewat error.
- Rumus menit dibagi 60 masih lupa, harus buka catatan. Ini yang perlu diulang.

---

## Murojaah 5: Tip Calculator, ditulis ulang dari layar kosong (25 Oktober 2026)

Waktu mengerjakan: 60 menit
Hasil: check50 hijau semua (3/3)
Aturan: tidak membuka kode lama, tidak bertanya ke AI, Copilot dimatikan. Saya cuma membuka dokumentasi Python (string methods). Catatan GitHub tidak dibuka.

Yang saya temukan sendiri di dokumentasi:
- `removeprefix` untuk membuang `$` di awal dan `removesuffix` untuk membuang `%` di akhir. Waktu pertama mengerjakan saya pakai replace.
- Bedanya: removeprefix/removesuffix hanya membuang di awal/akhir, replace membuang di mana saja. Untuk soal ini removeprefix lebih tepat maksudnya.

Error yang saya temui:
- `TypeError: can't multiply sequence by non-int of type 'float'`. Sequence di sini artinya string. dollars masih berupa tulisan, belum jadi angka. Nyambung dengan catatan Einstein: `"3" * 2` jadi `"33"` (string dikali int = diulang), tapi string dikali float tidak bisa.
- `SyntaxError: invalid decimal literal` dua kali, karena saya menulis `:.1f` di luar f-string (di return dan di dalam float). Aturan desimal hanya hidup di dalam curly braces f-string. Ini kesalahan berulang sejak Math Interpreter.
- Saya juga sempat ingin membulatkan desimal di dalam function, padahal tidak perlu. Ini salah tebak yang sama seperti waktu pertama mengerjakan (20 September).

Murojaah konsep (dijawab dari ingatan):
1. Function yang cuma print tanpa return: tes assert menerima None, jadi gagal. Tulisan print memang muncul di layar, tapi tes tidak melihat layar, cuma menerima yang di-return. Seperti santri yang membaca di kamar sendiri tapi tidak menyetor ke penguji. (None keempat kalinya.)
2. `assert value("hey")` tanpa `==`: saya sempat tertukar, mengira yang dicek "hey". Ternyata yang dicek HASILNYA (100 atau 20). Angka selain 0 dianggap True, jadi dua-duanya lolos. Tesnya cuma memastikan "bukan kosong", tidak menyimak berapa angkanya. Seperti ustadz yang cuma bertanya "santri ini membaca sesuatu atau tidak?" tanpa menyimak bacaannya.
3. KeyError: kuncinya tidak ada di dictionary. ValueError: jenisnya benar tapi isinya tidak cocok, misalnya `int("abc")`, atau split menghasilkan 3 potongan padahal variabelnya 2 (too many values to unpack). ValueError tidak selalu dari user, data dari file atau API juga bisa.

Yang saya pelajari:
- Kalau tidak tahu method-nya, cari di dokumentasi string methods. Ternyata saya bisa menemukannya sendiri.
- Kali ini saya lebih banyak mengulik dulu. Awalnya saya kira desimal harus diatur di dalam function supaya angkanya rapi. Setelah membaca dokumentasi, baru sadar ternyata bisa langsung saja: function cukup mengembalikan angkanya, pengaturan desimal urusan f-string di print. Banyak hal terbuka lewat dokumentasi, termasuk waktu mencari-cari prefix dan suffix.
- Kode yang ditulis langkah demi langkah tidak apa-apa. Mudah dibaca lebih penting daripada ringkas.
- Rapikan: indentasi harus konsisten 4 spasi (dollars_to_float sempat 5 spasi), dan biasakan pakai `if __name__ == "__main__":` seperti di Week 5.

Perbandingan dengan pertama kali:
- Pertama kali (20 September) saya kena TypeError karena pembagian 100 ada di dalam kurung float. Sekarang urutannya langsung benar: jadikan float dulu, baru dibagi 100.
- Pertama kali pakai satu baris padat `float(d.replace("$", ""))`. Sekarang langkah demi langkah: buang prefix, jadikan float, return.
- Yang masih berulang: aturan desimal di luar f-string. Ini yang perlu diulang.

  ---

## Murojaah 6: Indoor Voice, ditulis ulang dari layar kosong (1 November 2026)

Waktu mengerjakan: 10 menit
Hasil: check50 hijau semua (4/4)
Aturan: tidak membuka kode lama, tidak bertanya ke AI, Copilot dimatikan.

Error yang saya temui: tidak ada. Langsung hijau sekali jalan.

Perbandingan dengan pertama kali (19 September):
- Dulu saya kena NameError karena mengira lower bisa berdiri sendiri, lalu
  AttributeError karena lower saya tempelkan ke function input, bukan ke
  string hasilnya. Sekarang langsung benar dari ingatan.
- Dulu lower sempat ditulis tanpa parentheses, jadi methodnya cuma disebut
  dan belum dijalankan. Sekarang tidak terulang.
- Dulu check50 saya jalankan tanpa slug sehingga error. Sekarang langsung
  lengkap dengan alamat soalnya.

Catatan: soal ini terasa ringan. Yang dulu susah di sini adalah errornya,
bukan logikanya. Murojaah berikutnya ambil yang lebih berat.
Saya tidak menulis rencana sebagai komentar #. Untuk soal sependek ini
tidak terasa perlu, tapi tetap harus dibiasakan untuk soal yang panjang.


---

## Murojaah 7: CS50 P-Shirt, ditulis ulang dari layar kosong (4 November 2026)

Waktu mengerjakan: 90 menit  
Hasil: check50 hijau semua (13/13)  
Aturan: kode lama tidak dibuka, tidak bertanya ke AI, Copilot dimatikan. Saya mengerjakan tanpa CS50 Duck. Yang saya gunakan hanya spesifikasi soal, petunjuk/dokumentasi yang dirujuk soal, catatan Week 6 saya sendiri, dan dokumentasi Python/Pillow.

### Yang saya ingat dan susun sendiri

Program menerima nama file foto input dan file output lewat command-line argument. Saya melakukan pemeriksaan jumlah argumen, ekstensi kedua file, dan apakah ekstensi input sama dengan ekstensi output. Setelah itu foto dibuka, ukuran gambar kaus dibaca, foto di-fit ke ukuran kaus, kaus ditempel sebagai overlay, lalu hasilnya disimpan ke nama file output.

Kali ini saya masih ingat alur utama P-Shirt dari awal sampai akhir. Terminal tidak mencetak pesan saat berhasil karena program menyimpan gambar ke file. Saya bisa membuka hasilnya, seperti `after1.jpg`, `after2.jpg`, dan `after3.jpg`, untuk melihat gambar jadi.

### Yang sempat tersendat

- **Nama library Pillow dan nama import-nya berbeda.** Saya sempat mengira harus menulis `import Pillow`. Dokumentasi dan percobaan mengingatkan bahwa nama paket instalasinya Pillow, tetapi namespace yang dipakai di kode adalah `PIL`: `from PIL import Image, ImageOps`.
- **Salah tanda saat memberi argumen bernama.** Saya menulis `image: photo` pada pemanggilan `ImageOps.fit`, lalu mendapat `SyntaxError: invalid syntax`. Untuk memberi nilai pada keyword argument, sintaksnya memakai tanda sama dengan: `image=photo`. Titik dua dipakai untuk hal lain, misalnya anotasi tipe atau awal blok, bukan untuk mengisi argumen fungsi.
- Saya bolak-balik antara catatan Week 6, dokumentasi Python, dan spesifikasi soal beserta hints. Membaca ulang urutan kerja dan fungsi yang disebut soal membantu saya mengingat hubungan antara foto, ukuran shirt, hasil fit, paste, dan save.

### Perbandingan kode lama dan kode murojaah

Sekarang saya sudah memberikan tangkapan layar kode lama, jadi bagian ini membandingkan dua kode yang benar-benar terlihat. Kode lama sudah menangani ekstensi yang diizinkan, kapitalisasi, jumlah argumen, dan kecocokan ekstensi input/output. Jadi pemeriksaan tersebut bukan hal baru di kode murojaah; cara menuliskannya yang berubah.

| Bagian | Kode lama | Kode murojaah |
|---|---|---|
| Import path | `import os`, lalu `os.path.splitext(...)` | `from os import path`, lalu `path.splitext(...)` |
| Ekstensi yang diizinkan | Memakai `endswith((".jpg", ".png", ".jpeg"))` setelah `.lower()` | Menyimpan `.jpg`, `.jpeg`, `.png` dalam list `ekstensi`, lalu membandingkan hasil `path.splitext(...)[1]` yang sudah di-`.lower()` |
| Samakan ekstensi input/output | Membandingkan hasil `os.path.splitext(...)[1]` dari kedua nama setelah `.lower()` | Logika sama, memakai `path.splitext(...)[1]` |
| Nama gambar | `before` untuk foto input dan `after` untuk hasil fit | `photo` untuk foto input dan `picture_fit` untuk hasil fit |
| Penjelasan di kode | Ada komentar untuk pemeriksaan argumen, ekstensi, proses gambar, dan error file | Versi baru lebih sedikit komentar; nama variabelnya lebih menjelaskan objek yang dipegang |
| Pesan file hilang | `Input file or shirt.png does not exist` | `File does not exist` |

#### Apa yang berubah dan apa artinya

- **Import `os.path` disingkat.** Keduanya benar. Kode lama memanggil `os.path.splitext`; kode baru mengimpor bagian `path` saja, jadi pemanggilannya menjadi `path.splitext`. Hasil dan tugasnya sama.
- **Pengecekan ekstensi ditulis dengan cara berbeda.** Kode lama bertanya, “Apakah nama ini berakhir dengan salah satu akhiran yang diizinkan?” lewat `endswith`. Kode baru mengambil bagian ekstensi setelah titik lewat `splitext`, lalu bertanya apakah ekstensi itu ada di list. Keduanya mengubah nama menjadi huruf kecil dulu, jadi `.JPG` dan `.jpg` sama-sama diterima. Kode baru membuat daftar ekstensi terlihat sebagai data tersendiri; kode lama menuliskan pilihan langsung di dalam `endswith`.
- **Pemeriksaan jumlah argumen pada dasarnya tetap sama.** Keduanya menolak jumlah yang terlalu sedikit dengan `len(sys.argv) <= 2` dan terlalu banyak dengan `len(sys.argv) >= 4` atau bentuk setara `> 3`. Ingat bahwa `sys.argv[0]` adalah nama program; dua nama file berarti panjang daftar tepat 3.
- **Nama variabel gambar berubah.** `before` dan `after` di kode lama sudah menggambarkan urutan sebelum/sesudah, sedangkan `photo` dan `picture_fit` di kode baru lebih langsung menjelaskan bahwa objek pertama adalah foto dan objek kedua adalah foto hasil penyesuaian. Ini membuat argumen untuk `ImageOps.fit`, `paste`, dan `save` lebih mudah ditelusuri.
- **Pesan error file hilang menjadi lebih umum.** Pesan lama menyebut dua kemungkinan file yang tidak ditemukan: foto input atau `shirt.png`. Pesan baru lebih singkat, tetapi tidak memberi petunjuk file mana yang perlu diperiksa.
- **Ada komentar yang lebih lengkap pada kode lama.** Komentar seperti “Use lower() only for checking, keep the original name” mengingatkan kenapa nama asli tidak diubah. Kode murojaah lebih ringkas; jika nanti dibaca ulang, komentar pendek tentang alasan itu bisa membantu.
- **Bagian overlay intinya sama.** Kedua versi mengambil ukuran dari `shirt.size`, mengubah foto dengan `ImageOps.fit`, memakai `shirt` sebagai gambar tempelan sekaligus mask di `paste`, lalu menyimpan hasil ke nama output. Nama variabel hasilnya saja yang berbeda.
- **Kedua versi membungkus pembukaan foto dengan `with`, tetapi membuka `shirt.png` tanpa `with`.** Ini sama-sama berhasil di soal. Catatan lama sudah menandai bahwa menutup kedua file secara eksplisit akan lebih rapi sebagai kebiasaan.

Perbaikan ekstensi `.jpeg`, huruf besar-kecil, jumlah argumen, dan kecocokan ekstensi sudah ada di kode lama setelah revisi 29 Oktober. Pada murojaah kali ini saya berhasil menulis ulang pengecekan itu dari awal, bukan baru menambahkannya. Error `image: photo` adalah kesalahan ketik sementara saat menyusun kode murojaah; bentuk yang benar adalah `image=photo`, seperti pada kode lama yang terlihat di gambar.

Perbandingan ini sekarang mengacu pada kedua tangkapan layar kode, bukan hanya ringkasan lama di `pset-6.md`.
### Error dan pemeriksaan terminal

- Error sintaks `image: photo` hilang setelah saya mengganti titik dua dengan `=`.
- Saya menjalankan program untuk tiga foto yang tersedia, `before1.jpg`, `before2.jpg`, dan `before3.jpg`; hasilnya tersimpan tanpa perlu mencetak apa pun.
- Saya juga mencoba `python shirt.py before.jpg after.jpg`. Program menjawab `File does not exist` karena file bernama `before.jpg` memang tidak ada; file yang tersedia bernama `before1.jpg`, `before2.jpg`, dan `before3.jpg`. Ini bukan kerusakan proses overlay, tetapi percobaan yang memastikan pengecekan file hilang bekerja.
- Check50 terakhir lulus semua 13/13, termasuk validasi argumen/ekstensi serta hasil overlay pada enam gambar uji.

### Yang saya pelajari

- Nama paket untuk `pip install` tidak harus sama dengan nama yang dipakai untuk `import`.
- Keyword argument memakai bentuk `nama=nilai`; kesalahan satu tanda baca bisa membuat program gagal dibaca Python.
- `ImageOps.fit` membuat hasil gambar baru; simpan hasilnya sebelum memanggil `paste` atau `save`.
- Saat perintah berhasil menyimpan file, terminal bisa tetap diam. Periksa file output untuk melihat hasilnya.
- Pengerjaan ulang terasa jauh lebih ringan daripada saat pertama kali. Saya bisa merakit program tanpa bantuan Duck dengan mengandalkan spesifikasi, dokumentasi, dan catatan belajar sendiri.

## Murojaah 8: Fuel Gauge, ditulis ulang dari layar kosong (8 November 2026)

Waktu mengerjakan: 60 menit  
Aturan: kode lama tidak dibuka, tidak bertanya ke AI, tidak membuka dokumentasi. Saya hanya membaca spesifikasi soal dan mengandalkan pengetahuan yang sudah ada di kepala.

### Cara saya mengerjakan

Kali ini saya benar-benar fokus meneliti spesifikasi soal, lalu menyusun kodenya baris per baris. Hasilnya terasa lebih terstruktur daripada kode lama, karena saya memikirkan urutannya dulu sebelum menulis.

### Perbandingan kode lama dan kode murojaah

| Bagian | Kode lama | Kode murojaah |
|---|---|---|
| Konversi ke int | `int(x)` dan `int(y)` ditulis ulang di banyak tempat | Dikonversi sekali di awal, lalu dipakai terus |
| Validasi | `if not (...)` dengan negasi ganda, di dalam `else` | `raise ValueError` di dalam `try` |
| Jumlah break | Satu, di dalam blok validasi | Tiga, satu di tiap cabang |
| Komentar | Tidak ada | Bahasa Inggris, menempel ke spesifikasi soal |

### Yang naik dari kode lama

- **Konversi sekali di awal.** Kode lama memanggil `int()` lima kali untuk nilai yang sama. Versi murojaah mengubahnya sekali, sisanya tinggal pakai.
- **Validasi pakai `raise`.** Lebih terbaca daripada `if not (A or B or C)` yang bernegasi ganda. Niatnya langsung tertangkap: "ini tidak sah, lempar ke except."
- **Komentar bahasa Inggris** yang mengutip syarat dari soal.

### Yang masih bisa dirapikan

Saya menemukan sendiri dua hal sebelum dibahas:

1. **Tiga `break` padahal cukup satu.** Semua cabang berakhir dengan break, jadi lebih baik satu break setelah seluruh if/elif/else.
2. **`percentage` dihitung dua kali.** Yang pertama di dalam `try` tidak pernah dipakai, karena di `else` dihitung ulang dengan `round`.

Yang ketiga baru ketahuan setelah dibahas:

3. **Urutan validasi dan perhitungan terbalik.** `raise ValueError` ditulis **sesudah** `percentage` dihitung. Untuk input seperti `-1/2`, program menghitung dulu baru menolak — pekerjaan yang terbuang. Seharusnya validasi dulu, hitung setelah aman.

### Perbandingan berantai yang terlupa

Di catatan Pset 3 saya tanggal 6 Oktober sudah ada bentuk ringkas `0 <= x <= y`, tapi tidak saya pakai. Waktu diingatkan, saya sempat menulis `0 < x < y` dengan tanda yang ketat. Itu salah:

```python
x, y = 0, 5
0 < x < y     # False, padahal "0/5" sah, hasilnya 0% → "E"

x, y = 5, 5
0 < x < y     # False, padahal "5/5" sah, hasilnya 100% → "F"
```

Spesifikasi soal bilang *"X is a non-negative integer and X is not greater than Y"*, jadi 0 boleh dan x boleh sama dengan y. Dua ujungnya harus ikut:

```
0 <= x   →  "0/5" sah, hasilnya "E"
x <= y   →  "5/5" sah, hasilnya "F"
```

Dengan tanda yang ketat, dua masukan sah itu malah ditolak dan program diam lalu bertanya lagi. Istilahnya **too stringent**, terlalu ketat — kata yang baru keluar di kuis minggu lalu untuk kasus regex.

### Bentuk terbaik: gabungkan keduanya

Saya sempat mengira harus memilih antara `raise` dan perbandingan berantai. Ternyata bisa dua-duanya:

```python
if not 0 <= x <= y:
    raise ValueError
```

Dapat ketegasan `raise` sekaligus keringkasan perbandingan berantai. Yang dibuang cuma negasi ganda `not (A or B or C)`.

Satu perbandingan berantai memeriksa **tiga hal sekaligus**: x tidak negatif, dan x tidak lebih besar dari y.

Bentuk akhir yang saya tuju:

```
try:
    pecah input, ubah ke int
    kalau tidak 0 <= x <= y  → raise ValueError
except (ValueError, ZeroDivisionError):
    pass
else:
    hitung percentage, cetak hurufnya, satu break
```

### Yang saya pelajari

- Menulis dari layar kosong memaksa saya membaca spesifikasi jauh lebih teliti daripada waktu pertama kali.
- Kode murojaah lebih terstruktur karena saya memikirkan urutannya dulu, bukan menambal sambil jalan.
- Catatan yang sudah ditulis belum tentu terpakai. Perbandingan berantai sudah ada di catatan sejak 6 Oktober tapi tidak muncul di kepala saat menulis ulang.
- Tanda `<` dan `<=` harus dicocokkan ke spesifikasi, bukan ditebak. Salah satu tanda saja sudah menolak masukan yang sah.
- Validasi dulu, hitung belakangan. Jangan mengerjakan sesuatu yang mungkin langsung dibuang.

## Murojaah 9: Einstein, ditulis ulang dari layar kosong (15 November 2026)

Waktu mengerjakan: 60 menit
Hasil: check50 hijau semua (4/4)

Soal dari Problem Set 0, ditulis ulang tanpa membuka kode lama.

### Yang menghambat ternyata bukan kodenya

Logika dan struktur kodenya aman. Yang bikin lama justru **saya tidak tahu rumus fisikanya**. Soalnya menyebut E = mc², tapi saya tidak paham bagian "ekuivalen" itu maksudnya bagaimana — apa yang dikali apa.

Jadi saya tanya CS50 Duck, dan dijelaskan:

```
E = energi (Joule)              <- yang dicari
m = massa (kilogram)            <- masukan dari pengguna
c = kecepatan cahaya            <- 300000000 meter per detik
c kuadrat berarti c dikali c
```

Langkahnya: ambil massa, kuadratkan kecepatan cahaya, lalu kalikan keduanya.

Catatan untuk diri sendiri: yang saya tanyakan ke Duck itu **rumus fisikanya**, bukan kodenya. Begitu rumusnya jelas, kodenya langsung jadi.

### Tebak-tebakan sebelum rumusnya jelas

Sebelum bertanya, saya coba berbagai susunan dan hasilnya berantakan. Ini jejaknya di terminal:

```
m: 50  ->  TypeError: unsupported operand type(s) for ** or pow(): 'str' and 'int'
m: 50  ->  120000.0
m: 50  ->  1800000000000000.0
m: 50  ->  12000000.0
m: 50  ->  7178979876918525887702490000000...  (ratusan digit)
m: 50  ->  OverflowError: integer division result too large for a float
m: 50  ->  90000000000000050
m: 50  ->  4.500000000000005e+16
m: 50  ->  4.5e+16
m: 50  ->  45000000000000000
m: 50  ->  1800000000000000
m: 50  ->  4500000000000000000   <- akhirnya benar
```

Tiga pelajaran dari daftar itu:

**Satu — `**` tidak mau menerima string.** Error pertama muncul karena `m` masih berupa teks waktu dipangkatkan. Pesannya jelas menyebut `'str' and 'int'`.

**Dua — tanda bagi `/` menghasilkan float.** Dan float yang besar dicetak dalam notasi ilmiah:

```
4.5e+16        <- hasil lewat pembagian, bentuknya float
45000000000000000   <- hasil lewat perkalian, bentuknya int
```

check50 membandingkan huruf per huruf, jadi `4.5e+16` pasti ditolak walaupun nilainya sama. Soal ini cukup perkalian saja, tidak ada pembagian sama sekali.

**Tiga — float punya batas, int tidak.** Waktu saya menulis `c ** m / 2`, hasilnya terlalu besar untuk ditampung float:

```
OverflowError: integer division result too large for a float
```

Kalau tetap int, Python sanggup menampung angka seberapa pun panjangnya — terbukti dari hasil 400-an digit tadi yang tidak error sama sekali.

### Beda versi lama dan versi murojaah

Ini yang paling saya perhatikan sendiri. Versi lama menggabungkan semuanya sekaligus, versi sekarang bertahap dan tersusun.

```
VERSI LAMA
m = int(input("m: "))
c = 300000000 ** 2 * m
print(f"E: {c}")
```

```
VERSI MUROJAAH
m = int(input("m: "))
c = 300000000
e = m * (c ** 2)
print(f"E: {e}")
```

Hasilnya sama, tapi versi lama ada masalah yang baru saya sadari sekarang: **variabel `c` isinya bukan kecepatan cahaya, tapi jawabannya.** Namanya `c` padahal isinya `E`. Siapa pun yang membaca kode itu akan salah mengira.

Di versi murojaah tiap nama berisi apa yang namanya sebut:

```
c  ->  kecepatan cahaya
e  ->  energi, hasil akhirnya
```

Dan rumusnya ditulis mirip rumus aslinya, `m * (c ** 2)`, jadi tinggal dicocokkan dengan soal.

Ini tema yang sama yang terus muncul sejak Week 6: **semantics**. `student[0]` lawan `student["name"]`, `get_student()` lawan `Student.get()`, dan sekarang `c` yang isinya bukan c. Dua-duanya jalan, yang satu memberi tahu maksudnya.

### Yang saya pelajari

- Yang menghambat belum tentu kodenya. Kali ini yang kurang itu pemahaman soalnya, bukan Pythonnya.
- Duck berguna untuk memahami SOAL, bukan cuma untuk kode.
- `/` mengubah hasil jadi float, dan float besar dicetak sebagai notasi ilmiah yang pasti ditolak check50. Kalau soalnya cuma butuh perkalian, jangan pakai pembagian.
- int di Python tidak punya batas panjang, float punya. Itu sebabnya OverflowError muncul di pembagian, bukan di perkalian.
- Memecah jadi beberapa baris bukan sekadar lebih panjang — tiap variabel jadi bisa diberi nama yang jujur.

---

## Murojaah 10: File Extensions, ditulis ulang dari layar kosong (22 November 2026)

Waktu mengerjakan: 90 menit
Hasil: check50 hijau semua (14/14)
Aturan: tidak membuka kode lama, Copilot dimatikan. Boleh buka dokumentasi. Di akhir saya bertanya ke CS50 Duck waktu dua tes tetap merah.

Soal ini pertama kali saya kerjakan 23 September, dan belum pernah dimurojaah.

### Pemanasan sebelum mulai

Tiga pertanyaan konsep, dan dua di antaranya meleset:

| Yang ditanya | Jawaban saya | Koreksinya |
|---|---|---|
| Aturan desimal `:.1f` | benar, di dalam curly braces | Nama errornya lupa. Ada dua kasus: di dalam f-string tapi di luar braces tidak error, cuma ikut tercetak jadi tulisan; di luar f-string sama sekali baru SyntaxError: invalid decimal literal |
| `c.isupper` tanpa kurung | sempat mengira isupper MENGUBAH jadi huruf besar | isupper cuma BERTANYA, hasilnya True atau False. Yang mengubah itu upper |
| Urutan if/elif di Bank | benar, yang spesifik dicek dulu | Tapi alasannya keliru: saya kira beda if dan elif itu soal satu atau banyak perbandingan. Yang benar, deretan if/elif berhenti di syarat PERTAMA yang True, jadi urutan berpengaruh cuma kalau satu input memenuhi lebih dari satu syarat |

Untuk `c.isupper` tebakan saya dengan `c = "a"`:

```
c.isupper()        ->  False
c.isupper          ->  keterangan method dan alamat memori
bool(c.isupper)    ->  True
```

Ketiganya benar. Kesimpulannya: tanpa kurung, method cuma disebut dan selalu dianggap True, jadi semua huruf kena garis bawah (name jadi _n_a_m_e).

### Awalnya murni dari ingatan

Bagian awal saya kerjakan tanpa bertanya apa pun, dan yang paling melelahkan justru membaca error satu per satu. Tapi dari situ perbaikannya datang. Urutan error yang saya tabrak di `endswith` saja ada empat:

```
AttributeError: 'list' object has no attribute 'endswith'
TypeError: endswith expected at least 1 argument, got 0
TypeError: endswith first arg must be str or a tuple of str, not list
NameError: name 'i' is not defined
```

Yang pertama karena saya menaruh daftar ekstensi di variabel yang sama dengan nama filenya. Yang terakhir karena saya menulis `exstension[i]` padahal tidak ada loop, jadi `i` tidak pernah ada.

### Kesalahan terbesar: mengira split butuh lebih dari satu penampung

Ini yang paling membuka. Selama ini kalau ada `split` saya otomatis menulis dua variabel di sebelah kiri:

```python
command, name = file_name.split(".")
```

Ternyata itu **kebetulan**, bukan aturan. Di soal-soal lama potongannya memang selalu pas dua. Begitu masuk `test.txt.pdf` potongannya jadi tiga, dan langsung meledak:

```
ValueError: too many values to unpack (expected 2, got 3)
```

Dan sebaliknya, `cat` tanpa titik cuma menghasilkan satu potongan:

```
ValueError: not enough values to unpack (expected 2, got 1)
```

Jadi aturan sebenarnya: jumlah penampung harus **sama persis** dengan jumlah potongan. Satu penampung sudah cukup, dan isinya jadi list utuh. Saya buktikan sendiri di REPL:

```
>>> file = "azka.parhan"
>>> file.split(".")
['azka', 'parhan']
>>> file = file.split(".")
>>> file[1]
'parhan'
```

Dan `split` tidak mengubah string aslinya, karena string itu immutable. Dia menghasilkan list BARU, jadi kalau tidak ditampung hasilnya hilang. Ini pelajaran lama yang bentuknya beda: sama dengan `int(x)` yang tidak mengubah `x`, dan `sorted` yang hasilnya harus dipakai.

Untuk mengambil ekstensi terakhir, indeks negatif `[-1]` yang dipakai, bukan `[1]` — karena jumlah potongannya tidak pasti.

### Dua tes merah dan sebabnya

| Tes | Hasil saya | Sebabnya |
|---|---|---|
| plain.txt | application/txt | Saya gabungkan .txt dengan .pdf dan .zip, padahal .txt itu text/plain, bukan keluarga application |
| test.txt.pdf | Traceback | split menghasilkan tiga potongan, penampungnya dua |

Kesalahan yang pertama bukan kesalahan Python, tapi kesalahan membaca soal: saya menebak polanya sendiri padahal tipe MIME itu daftar yang sudah ditentukan.

### Kurung tidak membuat tuple, komanya yang membuat

Setelah hijau, baru ketahuan dua baris saya menyesatkan:

```python
elif file_name.endswith((".zip")):
elif file_name.endswith(".txt",):
```

Yang pertama kelihatan seperti tuple padahal isinya string biasa, karena tidak ada koma. Yang kedua komanya berada di panggilan function, bukan di dalam tuple, jadi itu cuma pemisah argumen yang kebetulan boleh menggantung — hasilnya tetap satu string.

```
type((".zip"))     ->  str
type((".zip",))    ->  tuple
```

Ini catatan saya sendiri dari Murojaah 1 yang muncul lagi di soal yang sama sekali lain: yang membuat tuple itu KOMANYA, bukan kurungnya. Kurung jadi dua cuma kalau memang butuh tuple di dalam panggilan function — satu kurung untuk functionnya, satu untuk tuplenya.

### Membandingkan versi lama dan versi murojaah

Kesimpulan yang tidak saya duga: **versi lama lebih baik strukturnya.** Versi murojaah menambah pekerjaan yang tidak perlu.

| | Versi lama (23 Sep) | Versi murojaah (22 Nov) |
|---|---|---|
| Nama variabel | `extensions` padahal isinya nama file utuh | `file_name`, jujur |
| jpg dan jpeg | dua kali endswith disambung or | satu tuple, lebih ringkas |
| Cabang lain | langsung mencetak jawabannya | split lalu ambil [-1] |
| Risiko error | tidak ada unpack sama sekali | kena ValueError dua kali |

Jadi yang saya menangkan di versi baru itu penamaannya, yang saya kalahkan strukturnya.

Sebabnya saya paham sekarang: pengetahuan baru saya (tuple, split, indeks negatif) **terpakai di tempat yang tidak membutuhkannya**. Begitu `endswith(".png")` sudah benar, saya SUDAH TAHU jawabannya `image/png` — tidak perlu memotong string untuk mencari tahu sesuatu yang sudah diketahui. Pertanyaan yang menyelamatkan: apa yang sudah saya ketahui di titik ini.

Dan satu aturan baru yang saya dapat waktu mau menyatukan cabang:

```
Boleh disatukan    kalau HASILNYA sama        .jpg dan .jpeg -> image/jpeg
Tidak boleh        kalau hasilnya beda        .pdf dan .zip, .gif dan .png
```

Saya sempat mau menggabungkan zip dengan pdf karena kodenya kelihatan identik. Ternyata kodenya identik justru karena saya menyuruh program menghitung ulang jawaban yang sudah diketahui. Begitu jawabannya dicetak langsung, kemiripan itu hilang sendiri dan tidak ada yang redundant. Redundant itu kalau hasilnya sama, bukan kalau kodenya mirip.

### Versi akhir setelah dirapikan

Tiga perbaikan: cabang gif dan png dipecah jadi dua (hasilnya memang beda) sehingga split tidak terpakai sama sekali, koma menggantung di .txt dihapus, dan spasi di ujung "application/octet-stream " dibuang. Sesudah itu semua cabang berbentuk sama: periksa lalu cetak, tidak ada satu pun yang bekerja dengan cara berbeda dari tetangganya.

### Yang saya pelajari

- Jumlah penampung harus sama persis dengan jumlah potongan `split`. Satu penampung sah, isinya list.
- `split` menghasilkan list baru dan tidak menyentuh string aslinya.
- `[-1]` dipakai kalau jumlah potongannya tidak pasti.
- Kurung tidak membuat tuple, komanya yang membuat.
- Menyatukan cabang dinilai dari HASILNYA, bukan dari kemiripan kodenya.
- Memakai nama yang sama untuk string lalu untuk list (`file_name = file_name.split(".")`) bikin pembaca harus menelusuri ke atas untuk tahu isinya apa sekarang. Lebih baik nama baru.
- Murojaah tidak selalu menghasilkan versi yang lebih baik. Alat baru bikin gatal ingin dipakai, dan kali ini terpakai di tempat yang tidak membutuhkannya. Tapi sekarang saya tahu KENAPA bentuk yang lama itu yang dipilih.

---

## Murojaah 11: Bank, ditulis ulang dari layar kosong (29 November 2026)

Waktu mengerjakan: 20 menit
Hasil: check50 hijau semua (7/7)

Murojaah tercepat sejauh ini, dan yang pertama hasilnya **sama persis dengan versi lama** — tidak ada satu karakter pun yang beda. Sebabnya soalnya memang kecil dan cuma punya satu bentuk yang wajar; tidak ada alat baru yang gatal ingin dipakai seperti di Murojaah 10.

### Urutan cabang yang menyelamatkan

Yang baru saya sadari justru setelah selesai, waktu membandingkan dua versi:

```
if   startswith("hello")    ditangkap duluan
elif startswith("h")        baru sisanya
```

Kalau dua baris itu ditukar, kata `hello` akan tertangkap `h` lebih dulu dan keluar `$20`. Programnya jalan mulus, tidak ada error sama sekali, jawabannya saja yang salah.

Ini tema lama saya 5 November waktu merapikan regex: **alternatif terpanjang ditaruh di depan.** Waktu itu bentuknya `|` di dalam pola, sekarang bentuknya `if` dan `elif`. Satu aturan, dua tempat berbeda.

### Kode lama hampir hilang

Selesai murojaah saya sadar `bank/bank.py` yang lama ternyata ikut tertimpa, isinya tinggal satu baris. Dua tempat untuk mencarinya, dan dua-duanya berhasil:

```
Timeline di VS Code   panel di bawah Explorer, isinya riwayat penyimpanan lokal
Repo me50 di GitHub   github.com/me50/<username>/tree/<slug soal>
```

Timeline langsung ketemu, versi lamanya muncul sebagai baris merah di tampilan diff dan tinggal disalin.

Yang baru saya tahu: **tiap soal yang pernah di-submit punya branch sendiri** di repo `me50`, namanya persis slug yang saya ketik waktu check50. Jadi semua Pset 0 sampai 8 masih utuh di sana, satu branch satu soal — itu cadangan yang lebih aman daripada Timeline, karena Timeline hilang kalau Codespace dibuat ulang.

### Yang saya pelajari

- Murojaah yang hasilnya identik dengan versi lama bukan berarti sia-sia; artinya bentuk itu memang satu-satunya yang wajar untuk soal sekecil ini.
- Urutan `if` dan `elif` itu bagian dari kebenaran program, bukan sekadar selera. Yang lebih khusus harus diperiksa lebih dulu.
- Kode yang sudah di-submit tersimpan di repo `me50`, satu branch per soal.
- Panel Timeline di VS Code menyimpan riwayat lokal, berguna untuk file yang tertimpa.

---

## Murojaah 12: Coke Machine, ditulis ulang dari layar kosong (6 Desember 2026)

Waktu mengerjakan: 60 menit

Hasil akhir check50 7/7, tapi jalannya paling berliku dibanding murojaah-murojaah terakhir. Yang membuat lama bukan rumusnya — hitungannya cuma kurang-kurangan — tapi **di mana angka itu diurus dan apa yang dicetak**.

## check50 pertama: empat merah

```
:) coke accepts 25 cents
:) coke accepts 10 cents
:) coke accepts 5 cents
:( coke rejects invalid amount of cents
    expected: 'Amount Due: 50'
    actual:   'Amount Due: False'
:) coke accepts continued input
:( coke terminates at 50 cents
    expected: 'Change Owed: 0'
    actual:   'Amount Due: 0'
:( coke provides correct change
    Did not find 'Change Owed: 10' in 'Amount Due: -10'
```

Tiga merah itu ternyata satu penyakit yang sama, cuma tampak di tiga tempat: **programnya mencetak sesuatu yang bukan untuk dicetak.**

## Masalah 1: False ikut tercetak

Waktu koin yang dimasukkan tidak sah, function saya mengembalikan `False`. Lalu di `main` nilai itu langsung masuk ke tempat angka dan ikut tercetak:

```
Insert Coin: 40
Amount Due: False
Change Owed: False
```

Python tidak protes sama sekali. `False` itu nilai yang sah, jadi f-string dengan senang hati mencetaknya. **Salah tanpa error lagi** — dan bentuk barunya: bukan angkanya yang salah, tapi **nilai penanda yang bocor ke tampilan**.

Pelajarannya: kalau sebuah function memakai nilai penanda untuk bilang "ditolak", yang menerima harus **memeriksa penandanya dulu**, bukan langsung memakainya sebagai angka.

## Masalah 2: Amount Due jadi minus

```
Insert Coin: 25
Amount Due: 15
Insert Coin: 25
Amount Due: -10
Insert Coin:
```

Saldonya sudah lewat, tapi programnya tetap menganggap masih kurang dan terus bertanya. Sebabnya pemeriksaan "sudah cukup atau belum" letaknya **sesudah** pencetakan, jadi angka minus terlanjur keluar sebagai Amount Due.

Di REPL saya mencoba dua kandidat untuk mengubah minus jadi jumlah kembalian:

```
>>> a = -15
>>> round(a)
-15
>>> abs(a)
15
```

`round` tidak ada hubungannya dengan tanda, dia cuma membulatkan. Yang membuang tandanya **`abs`**, singkatan dari absolute. Tapi yang akhirnya saya pakai bukan itu — lebih benar memeriksa dulu apakah sudah cukup, baru menghitung kembaliannya.

## Masalah 3: label yang salah di akhir

```
expected: 'Change Owed: 0'
actual:   'Amount Due: 0'
```

Begitu saldonya habis, yang harus dicetak bukan lagi "Amount Due" melainkan "Change Owed", lalu program BERHENTI. Punya saya tetap mencetak label lama dan tetap bertanya "Insert Coin:".

## Dua error yang mengajari saya

**`TypeError: helper() missing 1 required positional argument: 'a'`**

Kursinya dua, penumpangnya satu. Ini pasangan yang sudah saya kenal dari latihan 14–15 November: kadang kursi kurang, kadang penumpang kurang.

**`TypeError: cannot unpack non-iterable int object`**

Ini muncul waktu saya menulis dua penampung padahal functionnya cuma menyerahkan satu angka:

```python
coin, amount = helper(...)   # functionnya cuma return satu int
```

Dan ini **menambah satu baris ke patokan error saya**, karena bunyinya beda dari yang sudah saya catat:

```
jumlahnya tidak cocok, tapi masih bisa dibongkar  ->  ValueError
                                                      too many / not enough values
bendanya tidak bisa dibongkar sama sekali         ->  TypeError
                                                      cannot unpack non-iterable
```

Jadi `int` bukan "kebanyakan atau kekurangan isi" — dia memang tidak punya isi untuk dibagi. Beda sebab, beda nama error.

## Spasi tetap dihitung

Tiga percobaan berturut-turut sebelum hijau:

```
Change Owed:-5     tandanya masih ikut
Change Owed:5      spasinya hilang
Change Owed: 5     baru benar
```

check50 membandingkan karakter demi karakter, jadi satu spasi yang hilang sudah cukup untuk merah. Ini pelajaran lama dari Einstein 15 November yang muncul lagi di soal berbeda.

## Beda versi lama dan murojaah

Yang lama saya kerjakan seluruhnya di dalam `main`, satu loop dengan satu variabel saldo. Yang baru saya pecah jadi `main` dan satu function pembantu — dan justru pemecahan itu yang melahirkan hampir semua error hari ini, karena saya harus memutuskan **apa yang masuk, apa yang keluar, dan siapa yang mencetak.**

Tapi arah itu benar, dan saya baru sadar kenapa: pemecahan yang sama persis sedang saya butuhkan di final project, di mana `main` satu-satunya yang boleh `input` dan `print`. Jadi murojaah ini sebenarnya latihan untuk project, bukan cuma mengulang soal lama.

## Pelajaran

- Nilai penanda seperti `False` harus **diperiksa**, bukan langsung dicetak. Kalau bocor ke layar, Python tidak akan menegur.
- Pemeriksaan "sudah cukup atau belum" harus **mendahului** pencetakan, bukan menyusul.
- `abs` membuang tanda, `round` membulatkan. Dua hal yang sama sekali berbeda.
- `cannot unpack non-iterable` itu TypeError, bukan ValueError. Pembedanya: bendanya memang tidak bisa dibongkar, bukan sekadar jumlahnya meleset.
- Memecah kode jadi function memunculkan pertanyaan baru yang tidak ada waktu semuanya di `main`: siapa yang menghitung, siapa yang mencetak.

---

# Murojaah 13 - Outdated (Pset 3), 13 Desember

Murojaah pertama sesudah sertifikat keluar. Awalnya saya yakin bisa tanpa bertanya apa pun, ternyata stuck juga di beberapa tempat dan akhirnya tanya CS50 Duck. Akhirnya hijau 11/11.

## Yang bikin stuck

Yang paling lama bukan kodenya, tapi **cara membandingkan dua format sekaligus**. Saya sempat mengira satu `split` bisa melayani dua format, padahal pemisahnya beda. Jalan keluarnya: tentukan dulu formatnya yang mana, baru pilih cara memotongnya - jadi bukan satu `split` untuk dua kondisi.

Kekhawatiran saya yang kedua ternyata tidak perlu: kalau user menukar urutan jadi tanggal dulu baru bulan, program memang tidak bisa menebak maksudnya. Keputusannya tidak usah ditebak - cukup pastikan tiap bagian masuk ke rentang yang benar untuk posisinya, dan sisanya ditolak.

## Tiga error yang berurutan

```
1636-09-80    angkanya kebalik, karena :02 saya pasang ke string
1636-08-08    September keluar 08, karena index mulai dari 0
too many values to unpack (expected 3)    potongannya lebih dari tiga
```

Yang nomor tiga itu pelajaran lama dari Murojaah 10 yang muncul lagi di soal berbeda: jumlah penampung harus sama persis dengan jumlah potongan.

## Beda versi lama dan murojaah

Kali ini versi barunya **menang di tiga tempat**, dan yang pertama bukan soal rapi-rapian:

```
batas bawah    lama cuma a <= 12, baru 1 <= m <= 12
nama variabel  lama a b c, baru m d y
format tahun   lama {c:02} untuk tahun, baru {y} polos
```

Yang paling penting yang pertama. Versi lama saya cuma memeriksa batas atas, jadi `0/0/2000` lolos dan keluar `2000-00-00`. Padahal versi lama itu **hijau sebelas-sebelasnya di check50** - lubangnya tidak pernah diuji. Ini tema yang sama dengan yang saya temukan kemarin di gradebook: hijau bukan berarti benar, cuma berarti belum ketahuan.

Dan perbandingan berantai `1 <= m <= 12` itu sudah ada di catatan saya sejak 6 Oktober. Waktu Murojaah 8 saya masih harus diingatkan untuk memakainya; sekarang keluar sendiri.

Soal `{c:02}` untuk tahun: tidak merusak apa pun, tapi itu tanda saya menyalin baris tanpa bertanya apa maksudnya. Tahun 1636 sudah empat digit, minta minimal dua digit tidak ada gunanya.

## Yang masih menggantung

Di versi baru ada satu baris yang Duck sudah menanyakannya tapi belum saya jawab:

```
" " and "," in date
```

Saya mengetesnya dengan input `September 8 2000`, hasilnya ditolak, lalu saya simpulkan barisnya benar. Programnya memang berperilaku benar - tapi pertanyaan Duck sebenarnya lain: apakah pengecekan spasinya ikut bekerja atau tidak.

Ini pola yang kelima kalinya di catatan saya: **jawabannya sampai, buktinya belum.**

## Setelah ditelusuri (14 Desember)

PR tiga baris REPL sudah saya jalankan, dan ternyata dugaan saya salah: `" " and "," in date` **tidak pernah memeriksa spasi sama sekali.**

Python membacanya sebagai dua hal terpisah:

```
(" ")  and  ("," in date)
```

Sebelah kiri cuma string berdiri sendiri, tidak ada `in date` di belakangnya. Yang ditanyakan ke dia cuma satu: kosong atau tidak. Dan `" "` itu berisi - isinya satu spasi, tetap bukan string kosong - jadi selalu lolos.

Buktinya saya ganti-ganti sisi kirinya:

```
" "    and "," in "September8,1636"    hasilnya sama
"xyz"  and "," in "September8,1636"    hasilnya sama
""     and "," in "September8,1636"    baru beda
```

`"xyz"` jelas tidak ada hubungannya dengan tanggal, tapi hasilnya sama persis. Kalau sisi kiri benar-benar diperiksa terhadap `date`, dua baris pertama harusnya berbeda.

## Kenapa split tanpa pemisah tidak error

Pertanyaan saya berikutnya: kalau di `September8,1636` tidak ada spasi, kenapa `split(" ")` tidak meledak?

Karena `split` tidak pernah memeriksa, dia cuma memotong. Tidak ada tempat memotong berarti tidak ada pemotongan, dan yang diserahkan stringnya utuh - tetap dibungkus list.

```
"cat"      0 titik    1 potongan
"a.b"      1 titik    2 potongan
"a.b.c"    2 titik    3 potongan
```

Potongannya selalu satu lebih banyak dari pemisahnya, karena **sebelum ada pemotongan pun potongannya sudah ada satu**, yaitu stringnya sendiri. Itu sebabnya `split` mustahil mengembalikan list kosong.

Ini melengkapi temuan Murojaah 10: dulu saya dapat aturannya (jumlah penampung harus sama persis dengan jumlah potongan), sekarang saya bisa menghitung potongannya sebelum menjalankan.

Catatan cara membaca errornya: saya menyebutnya "kebanyakan penampung", tapi Python menyebutnya dari arah sebaliknya - `not enough values to unpack (expected 3, got 1)`. `expected 3` itu penampung saya, `got 1` itu potongan yang benar-benar datang.

Satu keluarga dengan `int('-5000')` yang saya temukan di final project: alatnya mengerjakan persis yang diminta, tidak menolak apa pun, dan tidak akan menolong saya memeriksa.

## Yang diperbaiki

Pengecekannya saya lengkapi jadi dua pemeriksaan utuh, masing-masing menyebut dicari di mana. Dijalankan ulang untuk sebelas kasus check50, semuanya masih benar.

Tapi kesimpulan pertama saya terlalu menyapu. Saya bilang "sekarang yang mengulang bukan `except ValueError` tapi pemeriksaan saya" - itu benar untuk satu input saja:

```
September8,1636     ditolak pemeriksaan      elif-nya False, tidak pernah masuk
October/9/1701      ditolak except ValueError  masuk, lalu meledak di int()
```

Dua-duanya masih bekerja untuk input yang berbeda. `except ValueError` bukan sisa yang bisa dibuang - dia satu-satunya yang menangani huruf yang menyamar di posisi angka, karena tidak ada satu pun `if` di kode saya yang memeriksa "apakah ini bisa jadi angka".

Yang berubah cuma satu: `September8,1636` dulu ditangani lewat kecelakaan, sekarang lewat pemeriksaan. Satu kasus pindah dari jalur darurat ke jalur yang seharusnya.

---

# Murojaah 14 - Grocery List (Pset 3), 20 Desember

Dua jam, check50 akhirnya hijau semua. Yang paling lama bukan logikanya, tapi **mencari cara mengambil pasangan key dan value dari dictionary** - saya tahu mau apa, tapi tidak tahu nama alatnya.

## Rentetan error sebelum hijau

```
dict.get() takes no keyword arguments       get("banana", default=0)
dict.get() takes no keyword arguments       get(key=item, default=0)
{'banana': 0}                               hitungannya selalu nol
'str' object has no attribute 'uppercase'   harusnya upper()
NameError: name 'result' is not defined     EOF datang sebelum result terisi
2 BANANA/n                                  saya menulis garis miring, bukan backslash
```

Yang nomor tiga itu tanpa error sama sekali: saya menulis `grocery[item] = 0` dulu, baru menghitung. Jadi tiap kata **di-reset ke nol** sebelum ditambah, dan hasilnya selalu 0 atau 1. Programnya jalan mulus, angkanya saja yang salah.

Yang nomor enam juga lucu: saya mengetik `/n` padahal yang dimaksud `\n`, dan yang tercetak di layar memang `2 BANANA/n` apa adanya. Python tidak salah, saya yang salah arah miringnya.

## Temuan terbesar: tanda `/` di dokumentasi

Dua kali saya ditolak oleh error yang sama, dan jawabannya ada di satu karakter di dokumentasi:

```
get(key, default=None, /)
```

Garis miring di ujung itu menandai semua argumen sebelumnya sebagai **positional-only** - harus dikirim berurutan sebagai nilai polos, tidak boleh pakai `nama=nilai`. Jadi masalahnya bukan salah memilih nama keyword; masalahnya **tidak boleh pakai keyword sama sekali**.

Yang benar: nilai pertama jadi `key`, nilai kedua jadi `default`, dipisah koma.

Ini melengkapi urutan yang sudah saya pegang sejak Shirtificate (`dir` untuk namanya, `help` untuk parameternya, dokumentasi untuk celahnya). Sekarang bertambah satu lapis: **tanda bacanya di dokumentasi juga punya arti**, bukan hiasan.

## Beda versi lama dan murojaah

Kali ini hasilnya campur - ada yang menang, ada yang kalah.

**Yang menang: nama variabel.** Dulu `items`, sekarang `grocery`. Yang lama bikin mata tersandung karena `items.items()` memakai kata yang sama untuk dua hal berbeda dalam satu baris.

**Yang kalah: letak laporannya.**

```
lama    except cuma break, laporan dicetak SESUDAH loop
baru    laporan dicetak DI DALAM except, baru break
```

Hasilnya sama, maknanya beda. `except EOFError` menjawab satu pertanyaan saja: input sudah habis, lalu apa? Jawabannya berhenti. Mencetak laporan itu babak berikutnya, bukan bagian dari menangani input yang habis. Versi lama memisahkan keduanya, versi baru menggabungkannya.

Keluarga yang sama dengan keputusan di final project: `save_balance` ditaruh di cabang yang benar-benar mengubah data, bukan di tempat yang kebetulan dilewati.

**Yang kalah juga, dan ini yang paling penting: baris kosong.**

Saya mengubah `print()` jadi `print("\n")` tanpa sadar akibatnya. Dijalankan dengan input `tortilla` dan `sweet potato`, lalu tiap akhir baris ditampilkan sebagai `$`:

```
LAMA                 BARU                 yang diminta soal
$                    $                    1 SWEET POTATO$
1 SWEET POTATO$      $                    1 TORTILLA$
1 TORTILLA$          1 SWEET POTATO$
                     1 TORTILLA$
```

Sebabnya satu karakter:

```
print()        satu baris kosong
print("\n")    DUA - satu dari "\n", satu lagi dari end="\n" bawaan print
```

`print` selalu menambahkan pergantian baris di ujung. Itu catatan saya sejak 17 September, dan hari ini saya menabraknya dari arah yang berbeda.

**Dan check50 tetap hijau.** Dia memaafkan baris kosong di depan, jadi tidak ada yang menegur saya. Keluarannya berubah, nilainya tidak. Sama persis dengan `0/0/2000` di Murojaah 13 minggu lalu: hijau bukan berarti benar, cuma berarti belum ketahuan.

Perhatikan juga: soalnya **tidak meminta baris kosong sama sekali**. Jadi versi lama saya pun sebenarnya sudah kelebihan satu.

## Versi akhir dan keputusannya

Laporannya saya pindahkan ke luar, sesudah `while` selesai, sejajar dengan `grocery = {}`. Pembagiannya jadi: `while` dan `try` mengumpulkan, `except` cuma `break`, laporan dicetak sesudahnya. check50 hijau semua.

Sebelum sampai ke situ saya sempat salah pindah: loop `for`-nya saya taruh **di dalam** `try` dengan isi `pass`, lalu `print`-nya saya pindahkan ke `except`. Diuji dengan banana tiga kali, hasilnya `3 BANANA` dan kelihatan benar. Ternyata lolos karena kebetulan. Tiga percobaan membongkarnya:

```
banana, banana, banana      3 BANANA      benar
mango, sugar, mango         1 SUGAR       MANGO hilang
langsung EOF, tanpa input    NameError: name 'value' is not defined
```

Yang terjadi: loop itu **tetap berputar** tiap kali saya mengetik satu barang, mengurutkan ulang seluruh dictionary, menyusurinya sampai habis, lalu tidak mengerjakan apa-apa karena isinya `pass`. Yang tersisa cuma `key` dan `value` berisi singgahan terakhirnya. Itulah yang dicetak.

Dan "terakhir" di situ artinya **terakhir menurut abjad, bukan terakhir saya ketik** - buktinya saya mengetik mango paling akhir tapi yang keluar sugar.

Dua hal yang dulu saya campur, sekarang terpisah:

```
urutan di dictionary   BANANA, APPLE   sesuai urutan mengetik, tidak dipakai siapa pun
urutan jalannya loop   APPLE, BANANA   dari list baru buatan sorted
```

`sorted` tidak mengubah dictionary-nya sama sekali - dia membuat list BARU, dan list itulah yang menentukan jalur loop. Catatan lama saya sejak 21 November, muncul lagi di bentuk yang berbeda.

Soal NameError-nya, jejak langkah demi langkahnya:

```
Kasus A - mengetik banana dulu, baru Ctrl+D
  input() dapat "BANANA"              jalan
  grocery[item] = ... + 1             jalan
  for key, value in sorted(...)       berputar -> key dan value LAHIR
  input() kedua -> EOFError           lompat ke except
  print(value, key)                   ada isinya, tercetak

Kasus B - langsung Ctrl+D
  input() -> EOFError                 lompat ke except SEKARANG JUGA
  grocery[item] = ... + 1             TIDAK PERNAH DIJALANKAN
  for key, value in sorted(...)       TIDAK PERNAH DIJALANKAN
  print(value, key)                   namanya tidak ada -> NameError
```

Jadi `key` dan `value` itu lahirnya di kepala loop. Loop yang tidak pernah berputar tidak melahirkan apa pun. Bandingkan dengan `grocery` yang lahir di baris pertama, sebelum loop apa pun - dia selalu ada walaupun kosong.

Dan `print` tidak mengambil dari listnya. Listnya sudah bubar. Yang dibaca `print` cuma dua variabel biasa yang kebetulan masih berisi timpaan terakhir loop - sama dengan temuan 2 Desember waktu `print(student)` masih keluar Ron sesudah loop selesai.

## Hasil akhirnya dibandingkan versi lama

Keluarannya **sama persis karakter demi karakter** dengan versi lama saya. Jadi kesimpulan murojaah kali ini: strukturnya dulu memang sudah benar. Yang bertambah hari ini nama variabel yang lebih baik, plus alasan kenapa strukturnya harus begitu. Dulu saya menulisnya benar tanpa tahu sebabnya.

Satu baris kosong di depan dari `print()` di dalam `except` saya **biarkan dengan sengaja** - supaya tampilan di terminal lebih lega. Soalnya sendiri tidak memintanya dan check50 memaafkannya, jadi ini pilihan, bukan kelalaian.
