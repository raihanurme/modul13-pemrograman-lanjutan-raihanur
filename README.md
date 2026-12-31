# Modul 13: Variabel Class dan Variabel Instance

Dokumen ini adalah panduan belajar untuk contoh-contoh Python di folder Modul 13. Materi utamanya adalah cara menyimpan data yang dipakai bersama oleh banyak object dan data yang hanya dimiliki oleh satu object.

Tidak perlu menghafal semua istilah sekaligus. Coba jalankan contoh-contohnya, ubah beberapa nilai, lalu amati hasilnya.

## Daftar isi

- [Tujuan belajar](#tujuan-belajar)
- [Persiapan dan cara menjalankan](#persiapan-dan-cara-menjalankan)
- [Konsep dasar](#konsep-dasar)
- [Variabel class dan variabel instance](#variabel-class-dan-variabel-instance)
- [Method dan decorator](#method-dan-decorator)
- [Penjelasan setiap file](#penjelasan-setiap-file)
- [Urutan belajar dan latihan mandiri](#urutan-belajar-dan-latihan-mandiri)
- [Ringkasan](#ringkasan)

## Tujuan belajar

Setelah mempelajari contoh di folder ini, kamu diharapkan bisa:

1. menjelaskan hubungan antara class dan object;
2. membedakan variabel class dengan variabel instance;
3. memahami peran `self` dan `__init__`;
4. membedakan method biasa, `@classmethod`, dan `@staticmethod`;
5. membuat program sederhana yang menghitung data dari beberapa object, seperti jumlah mahasiswa, jumlah buku, atau total gaji.

## Persiapan dan cara menjalankan

Contoh-contoh ini menggunakan Python dan tidak memerlukan paket tambahan. Gunakan Python 3.6 atau versi yang lebih baru.

Buka terminal di folder ini. Jalankan satu file dengan perintah berikut:

```powershell
py VariabelStatis.py
```

Jika perintah `py` tidak tersedia, coba:

```powershell
python VariabelStatis.py
```

Ganti `VariabelStatis.py` dengan nama file lain yang ingin dicoba. Beberapa program, seperti `Tugas.py`, akan menampilkan menu dan meminta masukan. Masukkan angka atau nilai sesuai petunjuk di terminal.

## Konsep dasar

### Class dan object

**Class** adalah cetak biru. **Object** adalah benda/data nyata yang dibuat dari cetak biru tersebut.

Contoh sederhananya: class `Mobil` adalah cetak biru, sedangkan mobil Toyota dan Honda adalah dua object yang berbeda.

```python
class Mobil:
    def __init__(self, merek):
        self.merek = merek

mobil1 = Mobil("Toyota")
mobil2 = Mobil("Honda")
```

`mobil1` dan `mobil2` sama-sama dibuat dari class `Mobil`, tetapi mereknya berbeda.

### `__init__` dan `self`

`__init__` adalah method khusus yang dijalankan saat object baru dibuat. Parameter `self` merujuk ke object yang sedang dibuat atau digunakan.

Pada contoh di atas, `self.merek = merek` menyimpan merek ke object tersebut. Ketika baris `Mobil("Toyota")` dijalankan, Python mengisi `self.merek` milik object baru dengan `"Toyota"`.

Nama `self` adalah kebiasaan yang digunakan Python. Saat memanggil method, kita tidak perlu mengisi `self` sendiri; Python mengirimkan object yang sesuai secara otomatis.

## Variabel class dan variabel instance

### Variabel instance: data tiap object

Variabel instance dibuat dengan `self`, biasanya di dalam `__init__`. Setiap object memiliki nilainya sendiri.

```python
class Mahasiswa:
    def __init__(self, nama):
        self.nama = nama

mhs1 = Mahasiswa("Adi")
mhs2 = Mahasiswa("Debian")
```

`mhs1.nama` berisi `"Adi"`, sedangkan `mhs2.nama` berisi `"Debian"`. Mengubah nama di satu object tidak otomatis mengubah nama object lainnya.

### Variabel class: data bersama

Variabel class ditulis langsung di dalam class, di luar method. Semua object dari class itu dapat membaca nilai yang sama.

```python
class Mobil:
    jumlah_roda = 4

mobil1 = Mobil()
mobil2 = Mobil()

print(Mobil.jumlah_roda)   # 4, diakses melalui class
print(mobil1.jumlah_roda)  # 4, diakses melalui object
print(mobil2.jumlah_roda)  # 4, diakses melalui object
```

Di Python, istilah yang lebih umum untuk variabel seperti `jumlah_roda` adalah **variabel class**. Materi atau bahasa pemrograman lain kadang menyebutnya **variabel statis**.

### Cara memilih jenis variabel

| Pertanyaan | Gunakan | Contoh |
|---|---|---|
| Apakah nilainya berbeda untuk setiap object? | Variabel instance (`self`) | nama mahasiswa, harga buku, gaji karyawan |
| Apakah nilainya merupakan informasi bersama atau hitungan seluruh object? | Variabel class | jumlah mahasiswa, nama perusahaan, total gaji |

### Mengubah variabel class dan membuat nilai khusus object

Untuk mengubah nilai yang dipakai bersama, akses class-nya secara langsung:

```python
Mobil.jumlah_roda = 6
```

Object yang belum memiliki nilai `jumlah_roda` sendiri akan membaca nilai baru dari class.

Berhati-hatilah jika menulis `mobil1.jumlah_roda = 6`. Penulisan itu biasanya membuat nilai khusus untuk `mobil1`; nilai variabel class tidak berubah. Object `mobil2` masih membaca nilai dari class. Object yang memiliki nilai sendiri seperti ini dikatakan **menutupi** (shadow) nilai class saat atribut dibaca melalui object tersebut.

## Method dan decorator

Method adalah fungsi yang berada di dalam class. Decorator berikut menentukan informasi apa yang diterima method secara otomatis.

| Jenis method | Parameter pertama otomatis | Kapan digunakan |
|---|---|---|
| Method biasa | `self` (object) | Bekerja dengan data milik satu object |
| `@classmethod` | `cls` (class) | Membaca atau mengubah data bersama milik class |
| `@staticmethod` | Tidak ada | Fungsi yang terkait dengan class, tetapi tidak perlu menerima object atau class secara otomatis |

Contoh method biasa:

```python
class Mahasiswa:
    def __init__(self, nama):
        self.nama = nama

    def perkenalan(self):
        print(f"Halo, nama saya {self.nama}")
```

`perkenalan` menggunakan `self.nama`, sehingga bisa menampilkan nama milik object yang memanggilnya.

Contoh sederhana `@classmethod`:

```python
class Mahasiswa:
    jumlah = 0

    @classmethod
    def tambah_satu(cls):
        cls.jumlah += 1
```

`cls` merujuk pada class `Mahasiswa`, sehingga `cls.jumlah` mengakses data bersama. Di `Tugas.py`, pola ini dipakai untuk mencatat jumlah karyawan dan total gaji.

Contoh sederhana `@staticmethod`:

```python
class Kalkulator:
    pi = 3.14159

    @staticmethod
    def luas_lingkaran(jari_jari):
        return Kalkulator.pi * jari_jari ** 2
```

Method tersebut tidak membutuhkan data dari object kalkulator. Nilai `jari_jari` diberikan sebagai masukan, lalu method menggunakan nilai `pi` milik class.

## Penjelasan setiap file

| File | Isi dan hal yang perlu diamati |
|---|---|
| [`VariabelStatis.py`](./VariabelStatis.py) | Class `Mobil` memiliki `jumlah_roda` bersama, sedangkan setiap object memiliki `merek` sendiri. Amati bahwa kedua mobil menampilkan jumlah roda yang sama. |
| [`VariabelInstance.py`](./VariabelInstance.py) | Setiap object mobil diberi warna berbeda. `mobil1.warna` tidak sama dengan `mobil2.warna`. |
| [`AksesStaticVariable_InstanceVariable.py`](./AksesStaticVariable_InstanceVariable.py) | Setiap object `Mahasiswa` menyimpan nama sendiri, sementara `jumlah_mahasiswa` menghitung jumlah object yang dibuat. |
| [`StudiKasus.py`](./StudiKasus.py) | Menunjukkan perubahan `Pegawai.perusahaan` yang dibaca bersama, lalu perubahan `pegawai1.perusahaan` yang hanya berlaku untuk satu object. |
| [`Latihan.py`](./Latihan.py) | Menggunakan variabel class `pi` dan `@staticmethod` untuk menghitung luas serta keliling lingkaran. |
| [`ImplementasiStaticVariabledanPenggunaannya.py`](./ImplementasiStaticVariabledanPenggunaannya.py) | Menyimpan judul, penulis, dan harga pada tiap buku, serta menghitung jumlah buku dan rata-rata harga secara bersama. |
| [`Tugas.py`](./Tugas.py) | Program menu karyawan. Mencoba menambah karyawan, melihat data perusahaan, menampilkan daftar karyawan, dan menaikkan gaji. |

### Alur penting di `Tugas.py`

1. Saat object `Karyawan` dibuat, `__init__` menyimpan nama, posisi, dan gaji pada object itu.
2. `Karyawan.id_terakhir` dipakai untuk membuat ID yang bertambah setiap kali karyawan baru dibuat.
3. `Perusahaan.tambah_karyawan()` menambah jumlah karyawan dan total gaji perusahaan.
4. Daftar `daftar_karyawan` menyimpan object-object karyawan agar dapat ditampilkan atau dicari lagi.
5. Saat gaji dinaikkan, gaji pada object karyawan dan total gaji perusahaan sama-sama diperbarui.

## Urutan belajar dan latihan mandiri

1. Jalankan `VariabelStatis.py`. Sebelum melihat hasilnya, tebak apa yang akan dicetak.
2. Jalankan `VariabelInstance.py`. Ubah warna salah satu mobil; pastikan warna mobil lain tidak ikut berubah.
3. Baca `AksesStaticVariable_InstanceVariable.py`. Tambahkan satu object mahasiswa dan perhatikan jumlahnya.
4. Jalankan `StudiKasus.py`. Bedakan akibat mengubah `Pegawai.perusahaan` dengan mengubah `pegawai1.perusahaan`.
5. Coba `Latihan.py`. Ubah jari-jari dan periksa bagaimana luas serta keliling berubah.
6. Jalankan program buku dan karyawan. Gunakan menu yang tersedia, lalu amati nilai bersama yang diperbarui.

Pertanyaan untuk mengecek pemahaman:

- Mengapa nama mahasiswa disimpan dengan `self.nama`, bukan sebagai variabel class?
- Mengapa jumlah mahasiswa cocok disimpan sebagai variabel class?
- Jika `mobil1.warna` diubah, apakah warna `mobil2` ikut berubah? Mengapa?
- Apa perbedaan tugas `self` dan `cls`?
- Apakah `@staticmethod` menerima object secara otomatis?

## Ringkasan

- **Class** adalah cetak biru; **object** adalah hasil yang dibuat dari class.
- **Variabel instance** (`self.nama`) menyimpan data milik satu object.
- **Variabel class** (`jumlah`) menyimpan data yang digunakan bersama oleh object-object dari class.
- Method biasa menerima `self`; `@classmethod` menerima `cls`; `@staticmethod` tidak menerima keduanya secara otomatis.
- Gunakan variabel class untuk data bersama, dan variabel instance untuk data yang nilainya dapat berbeda pada setiap object.
