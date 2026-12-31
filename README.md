# Modul 13: Variabel Class dan Variabel Instance

Folder ini berisi contoh program Python untuk mempelajari data yang digunakan bersama oleh satu class dan data yang dimiliki oleh masing-masing object.

## Tujuan belajar

Setelah mencoba contoh-contoh di folder ini, kamu diharapkan memahami:

- perbedaan **class** dan **object**;
- perbedaan **variabel class** (sering juga disebut variabel statis) dan **variabel instance**;
- cara menggunakan `self`, `@classmethod`, dan `@staticmethod`;
- cara mengumpulkan data dari beberapa object, seperti jumlah buku atau total gaji.

## Istilah penting

- **Class** adalah cetak biru untuk membuat object. Contohnya, `Mobil` adalah cetak biru mobil.
- **Object** adalah hasil yang dibuat dari class. Contohnya, `mobil1` dan `mobil2` adalah object dari class `Mobil`.
- **Variabel instance** dibuat dengan `self`, misalnya `self.nama`. Setiap object dapat memiliki nilai yang berbeda.
- **Variabel class** ditulis langsung di dalam class, di luar method. Nilainya digunakan bersama oleh object-object dari class tersebut.
- **Method** adalah fungsi yang ditulis di dalam class. Method biasa menerima `self`; `@classmethod` menerima class melalui `cls`; sedangkan `@staticmethod` tidak menerima `self` atau `cls` secara otomatis.

## Contoh program

| File | Yang dipelajari |
|---|---|
| `VariabelStatis.py` | Class `Mobil` dengan variabel class `jumlah_roda` dan variabel instance `merek`. |
| `VariabelInstance.py` | Setiap object mobil bisa mempunyai warna yang berbeda. |
| `AksesStaticVariable_InstanceVariable.py` | Menghitung jumlah mahasiswa melalui variabel class dan menyimpan nama tiap mahasiswa pada object masing-masing. |
| `StudiKasus.py` | Melihat pengaruh perubahan variabel class serta nilai yang ditetapkan khusus untuk satu object. |
| `Latihan.py` | Menggunakan variabel class `pi` dan `@staticmethod` untuk menghitung luas serta keliling lingkaran. |
| `ImplementasiStaticVariabledanPenggunaannya.py` | Mengelola jumlah buku dan rata-rata harga dari beberapa object buku. |
| `Tugas.py` | Program menu sederhana untuk mengelola karyawan dan informasi gaji perusahaan. |

## Cara menjalankan

Pastikan Python sudah terpasang. Buka terminal di folder ini, lalu jalankan salah satu file, misalnya:

```powershell
py Latihan.py
```

Jika perintah `py` tidak tersedia, coba:

```powershell
python Latihan.py
```

Sebagian program menampilkan menu dan meminta masukan. Ikuti petunjuk di terminal; untuk pilihan menu, masukkan angka yang tersedia.

## Cara belajar yang disarankan

1. Mulai dari `VariabelStatis.py` dan `VariabelInstance.py`.
2. Perhatikan perbedaan data yang ditulis dengan `self` dan data yang ditulis langsung di dalam class.
3. Jalankan `AksesStaticVariable_InstanceVariable.py`, lalu amati bagaimana jumlah object dihitung.
4. Lanjutkan ke contoh method statis dan program buku.
5. Terakhir, coba `Tugas.py` dan ikuti menu untuk menambah karyawan atau melihat informasi perusahaan.

Kamu juga bisa mengubah nilai atau menambah object, lalu menjalankan ulang program untuk melihat perbedaannya.
