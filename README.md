# Modul 10 - Magic Methods Python

Folder ini berisi contoh dan latihan tentang **magic methods** di Python. Materi ini membantu kita mengatur bagaimana objek dari class buatan sendiri ditampilkan, dibandingkan, dan digunakan dengan operator seperti `+`.

## Apa itu magic method?

Magic method adalah method khusus yang namanya diawali dan diakhiri dengan dua garis bawah, contohnya `__init__` dan `__add__`. Python akan memanggil method ini secara otomatis saat kita melakukan operasi tertentu.

Contoh: ketika menulis `angka1 + angka2`, Python mencari method `__add__` pada objek yang ada di sebelah kiri tanda `+`.

## Isi folder

| File | Materi |
|---|---|
| `MagicMethod_init.py` | Mengisi data awal objek dengan `__init__` |
| `MagicMethod_str.py` | Mengatur tampilan objek yang mudah dibaca dengan `__str__` |
| `MagicMethod_repr.py` | Menampilkan informasi objek yang lebih jelas dengan `__repr__` |
| `MagicMethod_len.py` | Menentukan hasil fungsi `len()` dengan `__len__` |
| `MagicMethod_eq.py` | Menentukan cara membandingkan objek dengan `==` melalui `__eq__` |
| `MagicMethod_add.py` | Menentukan cara menjumlahkan objek dengan `+` melalui `__add__` |
| `Implementasi_MagicMethods.py` | Contoh beberapa magic method pada class `Rectangle` |
| `StudiKasus_ImplementasiMagicMethods.py` | Studi kasus magic method pada class `Time` |
| `Latihan_MagicMethod.py` | Contoh latihan magic method pada class `Vector` |
| `Tugas_MagicMethod.py` | Contoh tugas magic method pada class `Vector` |

## Persiapan

Pastikan Python sudah terpasang. Contoh-contoh di folder ini hanya memakai fitur bawaan Python, jadi tidak perlu memasang paket tambahan.

Untuk memeriksa apakah Python tersedia, buka Terminal atau Command Prompt lalu jalankan:

```text
python --version
```

Jika perintah `python` tidak ditemukan di Windows, coba:

```text
py --version
```

## Cara menjalankan contoh

1. Buka Terminal atau Command Prompt.
2. Pindah ke folder `Modul10_Elda`.
3. Jalankan salah satu file, misalnya:

```text
python MagicMethod_init.py
```

Di Windows, perintah berikut juga bisa digunakan:

```text
py MagicMethod_init.py
```

Setiap file dapat dijalankan sendiri-sendiri. Coba ubah nilai yang diberikan saat membuat objek, lalu jalankan kembali file untuk melihat perubahan hasilnya.

## Penjelasan singkat magic method

- `__init__(self, ...)`: menyiapkan data saat objek dibuat. Pada contoh `Person`, data nama dan umur disimpan ke dalam objek.
- `__str__(self)`: menentukan teks yang ditampilkan untuk pengguna, misalnya saat objek diberikan ke `print()`.
- `__repr__(self)`: menentukan representasi objek yang lebih informatif, sering berguna saat memeriksa objek ketika belajar atau mencari kesalahan.
- `__len__(self)`: menentukan nilai yang dikembalikan oleh `len(objek)`.
- `__eq__(self, other)`: menentukan aturan untuk membandingkan dua objek dengan `==`.
- `__add__(self, other)`: menentukan aturan untuk menjumlahkan objek dengan `+`.
- `__mul__(self, nilai)`: digunakan pada contoh `Vector` dan `Rectangle` untuk mengalikan objek dengan suatu nilai.

Kata `self` merujuk pada objek yang sedang menjalankan method. Parameter `other` biasanya merujuk pada objek lain yang terlibat dalam operasi, seperti objek di sebelah kanan tanda `+`.

## Hal yang perlu diperhatikan

Magic method mengikuti aturan yang dibuat di dalam class. Sebagai contoh, pada class `Rectangle`, `+` menjumlahkan panjang dan lebar dari dua objek; ini adalah aturan contoh, bukan aturan khusus dari Python tentang persegi panjang.

Beberapa contoh menganggap objek yang diberikan memiliki atribut yang sesuai. Misalnya, `__add__` pada `Point` mengharapkan objek lain memiliki atribut `x` dan `y`. Karena itu, gunakan objek dengan tipe yang sesuai saat mencoba contoh-contohnya.
