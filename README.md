# Modul 2 — Dasar Pemrograman Python

Kumpulan contoh dan latihan praktikum untuk belajar dasar-dasar Python, terutama pengolahan **string** (teks). Program-program di sini dibuat sebagai contoh belajar: sebagian menampilkan hasil langsung, sementara sebagian lainnya meminta masukan dari pengguna melalui terminal.

## Tujuan pembelajaran

Dengan mencoba file-file di project ini, kamu dapat berlatih untuk:

- mengenali string, variabel, dan fungsi `print()` serta `input()`;
- mengambil karakter atau bagian teks dengan indeks dan slicing;
- memeriksa isi, awalan, dan akhiran string;
- menghitung panjang dan jumlah kemunculan teks;
- menggabungkan, mengulang, memecah, dan menyambungkan teks;
- mengubah huruf besar-kecil, mencari, mengganti, dan merapikan teks;
- menyisipkan nilai ke teks menggunakan format string;
- menggunakan kondisi `if`/`else`, fungsi, dan validasi input sederhana.

## Persiapan

1. Pasang Python 3.
2. Buka terminal di folder project ini.
3. Jalankan salah satu file, misalnya:

   ```text
   python Latihan1.py
   ```

   Di beberapa komputer Windows, perintahnya mungkin `py Latihan1.py`.
4. Jika program meminta input, ketik jawaban di terminal lalu tekan Enter.

Setiap file dapat dijalankan sendiri. Coba ubah teks atau masukan untuk melihat perubahan hasilnya.

## Isi project

### Ringkasan dan latihan gabungan

| File | Materi utama |
| --- | --- |
| `String.py` | Ringkasan contoh konsep string: escape character, operator `in`, slicing, format, dan berbagai metode string. |
| `ManipulasiString.py` | Latihan terarah untuk memanipulasi teks. |
| `Latihan1.py` | Menerima nama dan alamat, lalu menampilkannya dengan f-string, baris baru, dan tab. |
| `Latihan2.py` | Memeriksa awalan teks dan apakah teks mengandung kata `Python`. |
| `Latihan3.py` | Menghitung kemunculan karakter atau potongan teks dengan `count()`. |
| `Latihan4.py` | Memecah kalimat menjadi kata, lalu menyambungkannya dengan tanda hubung. |
| `Latihan5.py` | Mengubah teks menjadi huruf kecil, huruf besar, dan kebalikan kapitalisasi. |
| `Latihan6.py` | Mengganti teks tertentu di dalam kalimat. |
| `RegisterApps.py` | Contoh fungsi pendaftaran sederhana yang menggabungkan input, validasi panjang password, kondisi, dan string. |

### Contoh satu konsep per file

| File | Konsep yang dicontohkan |
| --- | --- |
| `StringCombine.py` | Menggabungkan string dengan operator `+`. |
| `StringCount.py` | Menghitung kemunculan dengan `count()`. |
| `StringEndswith.py` | Memeriksa akhiran dengan `endswith()`. |
| `StringEscape.py` | Escape character seperti `\n` (baris baru) dan `\t` (tab). |
| `StringF-Strings.py` | Menyisipkan variabel menggunakan f-string. |
| `StringFind.py` | Mencari posisi teks dengan `find()`. |
| `StringFormat.py` | Memformat teks menggunakan `str.format()`. |
| `StringFormatSpecifiers.py` | Format lama menggunakan penanda seperti `%s` dan `%d`. |
| `StringIn.py` | Mengakses karakter dengan indeks dan memeriksa teks menggunakan `in`. |
| `StringLEN.py` | Menghitung panjang dengan `len()`. |
| `StringLowerCase.py` | Mengubah teks menjadi huruf kecil dengan `lower()`. |
| `StringPerkalian.py` | Mengulang string menggunakan operator `*`. |
| `StringReplace.py` | Mengganti bagian teks dengan `replace()`. |
| `StringReverseCase.py` | Membalik kapitalisasi dengan `swapcase()`. |
| `StringSlicing.py` | Mengambil bagian string menggunakan slicing. |
| `StringSplitJoin.py` | Memecah string dengan `split()` dan menyambungkan list dengan `join()`. |
| `StringStartswith.py` | Memeriksa awalan dengan `startswith()`. |
| `StringStrip.py` | Merapikan spasi di pinggir dengan `strip()`, `lstrip()`, dan `rstrip()`. |
| `StringUpperCase.py` | Mengubah teks menjadi huruf besar dengan `upper()`. |

## Urutan belajar yang disarankan

1. Mulai dari `String.py` untuk melihat gambaran materi.
2. Pelajari string dan karakter khusus melalui `StringEscape.py`, `StringIn.py`, `StringLEN.py`, serta `StringSlicing.py`.
3. Lanjutkan ke operasi dan metode teks: `StringCombine.py`, `StringPerkalian.py`, `StringFind.py`, `StringCount.py`, `StringReplace.py`, `StringStrip.py`, `StringUpperCase.py`, dan `StringLowerCase.py`.
4. Pelajari pemformatan dan pemisahan teks melalui `StringF-Strings.py`, `StringFormat.py`, `StringFormatSpecifiers.py`, dan `StringSplitJoin.py`.
5. Kerjakan `Latihan1.py` sampai `Latihan6.py`, lalu lihat cara beberapa konsep digabungkan di `RegisterApps.py`.

## Catatan penting

- Indeks string dimulai dari `0`. Dalam slicing `teks[awal:batas]`, posisi `batas` tidak ikut diambil.
- Pemeriksaan string seperti `in`, `find()`, `startswith()`, dan `endswith()` peka terhadap huruf besar-kecil.
- Metode seperti `upper()`, `lower()`, dan `replace()` menghasilkan string baru; metode tersebut tidak mengubah string awal.
- Di `Latihan2.py`, mengambil `teks[0]` akan menimbulkan kesalahan jika pengguna hanya menekan Enter tanpa memasukkan teks.
- `RegisterApps.py` hanya contoh pembelajaran: program ini tidak menyimpan password. Jangan gunakan contoh tersebut sebagai sistem pendaftaran sungguhan atau untuk menangani password nyata.
