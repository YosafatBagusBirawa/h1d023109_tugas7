# h1d023109_tugas7

## Penjelasan Kode

### 1\. main.dart

Ini adalah pintu gerbang aplikasi. File ini mengatur tema warna aplikasi menjadi Indigo dan memerintahkan aplikasi untuk membuka halaman Login terlebih dahulu saat pertama kali dijalankan.

### 2\. login\_page.dart

Ini adalah halaman tempat user memasukkan username dan password.

  * **Logika Login:** Saya mengatur username menjadi "mahasiswa" dan password "123".
  * **Penyimpanan:** Jika login berhasil, fungsi `_saveUsername` akan menyimpan nama user ke memori handphone (Local Storage) menggunakan `SharedPreferences`.
  * **Desain:** Menggunakan kotak input di dalam kartu (Card) agar terlihat rapi.

### 3\. home\_page.dart

Ini adalah halaman utama setelah berhasil login.

  * **Fungsi Load:** Saat halaman dibuka, aplikasi membaca memori handphone untuk mencari siapa nama user yang sedang login tadi.
  * **Tampilan:** Menampilkan pesan selamat datang sesuai nama user yang tersimpan.

### 4\. sidemenu.dart

Ini adalah menu geser yang muncul dari kiri.

  * **Header:** Menampilkan profil mahasiswa dengan foto ikon.
  * **Navigasi:** Berisi tombol untuk ke Dashboard dan Pengaturan.
  * **Fitur Logout:** Saya menambahkan tombol Logout. Tombol ini spesial karena tidak hanya pindah halaman, tapi juga menghapus data user dari memori handphone agar sesi login benar-benar berakhir.

## Screenshot Aplikasi

Berikut adalah tampilan aplikasi yang sudah dijalankan:

**1. Halaman Login**
![login](login.png)

**2. Halaman Home (Dashboard)**
![home](home.png)

**3. Side Menu (Drawer)**
![sidemenu](side.png)