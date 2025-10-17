# Pemrograman Berbasis Website

## Informasi Dosen
*Nama Dosen:* Bambang Riono

## Mahasiswa
*Nama:* Kezia Annabel Sinaga
*NPM:* 4523210134

### Praktikum 4 : Autentikasi Laravel di LaraPress (Aplikasi Blog Sederhana)
Aplikasi ini dibuat untuk memenuhi tugas praktikum dasar PHP. Aplikasi ini merupakan aplikasi blog press sederhana dengan informasi fiktif.

#### Langkah-langkah
1. Buka Terminal: Masuk ke direktori proyek LaraPress Anda.
2. Instalasi Breeze via Composer: Perintah ini akan mengunduh paket Breeze dan
dependensinya.
3. Jalankan Perintah Instalasi Breeze: Perintah ini akan mempublikasikan semua file
yang dibutuhkan (Controllers, Views, Routes) ke dalam aplikasi Anda.
4. Instalasi Dependensi Frontend: Breeze menggunakan Tailwind CSS. Perintah ini akan
menginstal dependensi JavaScript dari file package.json.
5. Kompilasi Aset: Perintah ini akan meng-compile file CSS dan JS agar bisa digunakan
oleh browser.
6. Jalankan Migrasi: Breeze perlu menambahkan kolom remember_token ke tabel users
dan membuat tabel password_reset_tokens.
7. Buka file routes/web.php.
8. Cari semua rute yang berhubungan dengan manajemen postingan (membuat,
menyimpan, mengedit, memperbarui, menghapus).
9. Bungkus semua rute tersebut di dalam sebuah route group dengan middleware('auth').

#### Tampilan Aplikasi
**Tampilan Login Blog**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b8f353a1-f6bd-46d7-ba76-8dbae00ebe34" />



