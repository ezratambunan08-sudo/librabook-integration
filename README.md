# LibraBook Sistem Informasi Manajemen Perpustakaan

LibraBook adalah aplikasi sistem informasi manajemen perpustakaan
berbasis web yang dikembangkan untuk membantu pengelolaan data koleksi
dan transaksi perpustakaan secara terstruktur. Aplikasi ini mencakup
pengelolaan kategori, rak, buku, serta proses peminjaman, persetujuan,
serah terima, pengembalian, dan perpindahan rak.

Aplikasi dikembangkan sebagai proyek Ujian Akhir Semester mata kuliah
**Pemrograman Perangkat Lunak Praktikum**.

## Daftar Isi

-   [Fitur Utama](#fitur-utama)
-   [Peran Pengguna](#peran-pengguna)
-   [Teknologi](#teknologi)
-   [Struktur Basis Data](#struktur-basis-data)
-   [Alur Transaksi](#alur-transaksi)
-   [Persyaratan Sistem](#persyaratan-sistem)
-   [Instalasi dan Menjalankan
    Aplikasi](#instalasi-dan-menjalankan-aplikasi)
-   [Aplikasi Produksi](#aplikasi-produksi)
-   [Catatan Keamanan](#catatan-keamanan)
-   [Tim Pengembang](#tim-pengembang)

## Fitur Utama

### 1. Autentikasi dan Hak Akses

-   Registrasi akun.
-   Login dan logout.
-   Pembatasan akses halaman dan fitur berdasarkan role pengguna.

### 2. Pengelolaan Data Master

Petugas dapat melakukan operasi pengelolaan data (*create, read,
update,* dan *delete/CRUD*) pada: - **Kategori:** mengelola nama dan
deskripsi kategori buku. - **Rak:** mengelola kode rak, lokasi,
kapasitas, dan status rak. - **Buku:** mengelola kode buku, ISBN, judul,
penulis, penerbit, tahun terbit, kategori, rak, stok total, dan stok
tersedia.

### 3. Transaksi Perpustakaan

-   Anggota mengajukan peminjaman buku.
-   Petugas menyetujui atau menolak pengajuan.
-   Petugas mencatat serah terima buku.
-   Petugas mencatat pengembalian, keterlambatan, dan denda sesuai
    aturan aplikasi.
-   Petugas mencatat perpindahan buku dari satu rak ke rak lainnya.
-   Sistem menyimpan data transaksi dan riwayat yang diperlukan.

## Peran Pengguna

  -----------------------------------------------------------------------
  Peran                               Hak Akses
  ----------------------------------- -----------------------------------
  **Guest**                           Melihat halaman publik, melakukan
                                      registrasi, dan login.

  **Anggota**                         Mengajukan peminjaman buku dan
                                      melihat data peminjamannya sendiri.

  **Petugas**                         Mengelola kategori, rak, dan buku;
                                      memproses pengajuan, serah terima,
                                      pengembalian, perpindahan rak,
                                      serta melihat informasi transaksi.
  -----------------------------------------------------------------------

> Guest merupakan pengunjung yang belum login dan bukan role yang
> disimpan pada tabel pengguna. Role pengguna yang digunakan pada
> aplikasi adalah Anggota dan Petugas.

## Teknologi

  Komponen                     Teknologi
  ---------------------------- ------------
  Bahasa pemrograman backend   PHP
  Framework backend            Laravel
  Basis data                   PostgreSQL
  Template antarmuka           Blade
  Framework CSS                Bootstrap
  Platform deployment          Railway

Versi PHP, Laravel, PostgreSQL, dan Bootstrap mengikuti versi yang
digunakan pada repository dan lingkungan deployment. Periksa konfigurasi
proyek sebelum menentukan nomor versi yang dicantumkan.

## Struktur Basis Data

Basis data menggunakan model relasional. Tabel utama yang digunakan
meliputi:

  Tabel              Kegunaan
  ------------------ ---------------------------------------------------
  `roles`            Menyimpan role pengguna.
  `users`            Menyimpan data akun pengguna.
  `categories`       Menyimpan kategori buku.
  `shelves`          Menyimpan informasi rak penyimpanan.
  `books`            Menyimpan data koleksi dan informasi stok buku.
  `loans`            Menyimpan data utama pengajuan peminjaman.
  `loan_details`     Menyimpan rincian buku pada transaksi peminjaman.
  `handovers`        Menyimpan catatan serah terima buku.
  `return_records`   Menyimpan catatan pengembalian buku.
  `book_transfers`   Menyimpan riwayat perpindahan buku antar-rak.

Relasi utamanya antara lain: - Satu role dapat dimiliki oleh banyak
pengguna. - Satu kategori dan satu rak dapat berhubungan dengan banyak
buku. - Satu anggota dapat memiliki banyak transaksi peminjaman. - Satu
transaksi peminjaman dapat memiliki beberapa detail buku. - Detail
peminjaman menghubungkan transaksi dengan buku. - Catatan serah terima
terhubung dengan transaksi peminjaman. - Catatan pengembalian terhubung
dengan detail buku yang dipinjam. - Riwayat perpindahan menghubungkan
buku, rak asal, rak tujuan, dan petugas.

ERD aplikasi dapat dilihat pada laporan proyek di bagian **Perancangan
Basis Data**.

## Alur Transaksi

### Pengajuan dan Persetujuan Peminjaman

1.  Anggota memilih buku dan jumlah yang akan dipinjam.
2.  Sistem menyimpan pengajuan beserta detail buku dengan status
    `diajukan`.
3.  Petugas memeriksa pengajuan.
4.  Jika ditolak, status menjadi `ditolak` dan alasan penolakan
    disimpan. Stok tidak berubah.
5.  Jika disetujui, sistem memeriksa ketersediaan stok.
6.  Jika stok mencukupi, `stock_available` dikurangi sesuai jumlah yang
    disetujui dan status menjadi `disetujui`.

### Serah Terima Buku

1.  Petugas memilih transaksi yang telah disetujui.
2.  Sistem memeriksa status transaksi dan memastikan belum ada catatan
    serah terima.
3.  Petugas mencatat serah terima.
4.  Sistem menyimpan catatan serah terima dan mengubah status peminjaman
    menjadi `dipinjam`.

**Catatan stok:** stok tersedia sudah dikurangi pada saat pengajuan
disetujui. Oleh karena itu, proses serah terima tidak mengurangi stok
untuk kedua kalinya.

### Pengembalian Buku

1.  Petugas memilih transaksi atau detail buku yang dikembalikan.
2.  Petugas memasukkan jumlah dan tanggal pengembalian.
3.  Sistem mencatat pengembalian serta informasi keterlambatan dan denda
    sesuai aturan aplikasi.
4.  `stock_available` bertambah sesuai jumlah buku yang dikembalikan.

### Perpindahan Rak

1.  Petugas memilih buku dan rak tujuan.
2.  Sistem memeriksa data buku, rak asal, dan rak tujuan.
3.  Perpindahan hanya dapat dilakukan apabila seluruh stok buku tersedia
    (`stock_available` sama dengan `stock_total`).
4.  Sistem menyimpan riwayat perpindahan dan memperbarui lokasi rak pada
    data buku.

## Persyaratan Sistem

Persyaratan umum untuk menjalankan proyek secara lokal:

-   PHP dengan ekstensi yang dibutuhkan oleh versi Laravel pada proyek.
-   Composer.
-   PostgreSQL.
-   Git.
-   Node.js dan npm apabila aset frontend proyek dikelola menggunakan
    Vite atau npm.

Gunakan versi perangkat lunak yang kompatibel dengan file
`composer.json`, `composer.lock`, dan konfigurasi proyek.

## Instalasi dan Menjalankan Aplikasi

### 1. Clone Repository

Ganti `<URL-REPOSITORY>` dengan alamat repository GitHub proyek.

``` bash
git clone <URL-REPOSITORY>
cd librabook-integration
```

### 2. Instal Dependensi PHP

``` bash
composer install
```

### 3. Siapkan File Environment

Salin file environment contoh:

``` bash
cp .env.example .env
```

Pada Windows PowerShell, perintah alternatif:

``` powershell
Copy-Item .env.example .env
```

Kemudian buka file `.env` dan sesuaikan konfigurasi aplikasi serta
koneksi PostgreSQL. Contoh konfigurasi basis data:

``` env
APP_NAME=LibraBook
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=nama_database
DB_USERNAME=nama_pengguna
DB_PASSWORD=password_database
```

Sesuaikan nilai host, port, nama database, username, dan password dengan
PostgreSQL lokal yang digunakan. Jangan menggunakan kredensial produksi
pada konfigurasi lokal.

### 4. Buat Application Key

``` bash
php artisan key:generate
```

### 5. Jalankan Migrasi Database

Pastikan database PostgreSQL sudah dibuat dan konfigurasi `.env` sudah
benar, kemudian jalankan:

``` bash
php artisan migrate
```

Jika repository menyediakan seeder untuk data awal seperti role atau
akun awal, jalankan sesuai kebutuhan:

``` bash
php artisan db:seed
```

Perintah seeder hanya digunakan apabila seeder yang diperlukan memang
tersedia dan telah dikonfigurasi pada proyek.

### 6. Siapkan Aset Frontend

Jika proyek menggunakan Vite/npm, jalankan:

``` bash
npm install
npm run build
```

Untuk pengembangan frontend, dapat digunakan:

``` bash
npm run dev
```

### 7. Jalankan Aplikasi

``` bash
php artisan serve
```

Buka alamat berikut pada browser:

``` text
http://127.0.0.1:8000
```

## Aplikasi Produksi

Aplikasi LibraBook telah dipublikasikan melalui Railway dan menggunakan
PostgreSQL pada lingkungan produksi.

**URL aplikasi:**\
https://librabook-integration-production.up.railway.app/

## Catatan Keamanan

-   Jangan mengunggah file `.env` ke repository.
-   Jangan mencantumkan `APP_KEY`, password database, token, atau
    kredensial layanan pada README.
-   Simpan konfigurasi rahasia melalui environment variables pada
    lingkungan deployment.
-   Pastikan file `.env` tercantum dalam `.gitignore`.
-   Gunakan kredensial masing-masing anggota untuk pengembangan lokal.

## Tim Pengembang

**Kelompok 9 -- Pemrograman Perangkat Lunak Praktikum**\
Program Studi D4 Teknik Informatika\
Fakultas Vokasi, Universitas Airlangga

  NIM         Nama
  ----------- ------------------------------
  434251075   Muhammad Naufal Khoirulloh
  434251xxx   Muhammad Irfan
  434251069   Ezra Debora Agnesia Tambunan
  434251063   Haydan Omar

> Perbarui NIM yang masih berupa placeholder dan pastikan seluruh
> identitas anggota sudah benar sebelum repository dipublikasikan.
