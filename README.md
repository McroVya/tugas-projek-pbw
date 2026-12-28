# Campus Inventory (Inventaris Kampus)

Aplikasi web manajemen inventaris kampus berbasis **PHP** dan **MySQL** untuk mengelola data barang, kategori, peminjaman, dan pengguna.

## Demo Online (Hosting)

* **URL Aplikasi:** <http://invenkampus.42web.io/>
* **Penyedia Hosting:** InfinityFree (PHP & MySQL)
* **Catatan SSL:** Gunakan `http://` jika sertifikat SSL (`https://`) belum diaktifkan melalui menu *Free SSL Certificates* di dashboard InfinityFree.

---

## Fitur Utama

* **Autentikasi:** Login dan Logout (`login.php`, `logout.php`)
* **Dashboard:** Ringkasan data inventaris (`dashboard.php`)
* **Manajemen Barang:** Tambah, edit, dan daftar barang (`barang.php`, `api/barang_list.php`)
* **Kategori & Peminjaman:** Pengelolaan kategori dan transaksi peminjaman (`kategori.php`, `peminjaman.php`)
* **Manajemen Pengguna:** Pengelolaan akun pengguna (`pengguna.php`)

---

## Struktur Proyek di Hosting (`htdocs/`)

Hanya file dan folder aplikasi berikut yang diunggah langsung ke dalam folder `htdocs/` (tanpa folder pembungkus):

```text
htdocs/
├── api/
│   └── barang_list.php
├── assets/
│   ├── app.js
│   └── style.css
├── includes/
│   ├── header.php
│   └── footer.php
├── barang.php
├── config.php
├── dashboard.php
├── index.php
├── kategori.php
├── login.php
├── logout.php
├── peminjaman.php
├── pengguna.php
└── setup_admin.php
```

> **Catatan:** Folder `sql/` dan file `README.md` tidak perlu diunggah ke `htdocs/` demi keamanan struktur database.

---

## Panduan Deployment ke InfinityFree

### 1. Import Database

1. Buka file `sql/inventaris_kampus.sql` di komputer.
2. **Hapus** baris berikut agar tidak ditolak oleh hosting gratis:

   ```sql
   CREATE DATABASE IF NOT EXISTS inventaris_kampus CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

   *(Hapus juga baris `USE inventaris_kampus;` jika ada).*
3. Buka **phpMyAdmin** melalui Control Panel InfinityFree, pilih database `if0_43794246_Inventaris`.
4. Klik tab **Import**, pilih file `inventaris_kampus.sql` yang sudah diedit, lalu klik **Import**.

### 2. Konfigurasi Koneksi Database (`config.php`)

Sesuaikan konfigurasi di `htdocs/config.php` menggunakan kredensial dari menu **MySQL Databases** InfinityFree (port wajib `3306`):

```php
define('DB_HOST', 'sql212.infinityfree.com');
define('DB_PORT', '3306');
define('DB_NAME', 'if0_43794246_Inventaris');
define('DB_USER', 'if0_43794246');
define('DB_PASS', 'PASSWORD_HOSTING_ANDA');
```

### 3. Setup Akun Admin

Jika akun login bawaan tidak cocok setelah import database, jalankan:

```text
http://invenkampus.42web.io/setup_admin.php
```

> **Penting (Keamanan):** Segera hapus file `setup_admin.php` dari `htdocs/` setelah Anda berhasil masuk ke dashboard agar orang lain tidak dapat mereset akun admin.

---

## Penggunaan Lokal (XAMPP)

Untuk menjalankan di komputer lokal:

1. Pindahkan folder proyek ke `htdocs/inventaris-kampus/`.
2. Import `sql/inventaris_kampus.sql` ke phpMyAdmin lokal.
3. Ubah `config.php` ke pengaturan lokal (`DB_HOST`: `127.0.0.1`, `DB_PORT`: `3306` atau `3308` sesuai XAMPP Anda, `DB_NAME`: `inventaris_kampus`, `DB_USER`: `root`, `DB_PASS`: `''`).
4. Akses melalui `http://localhost/inventaris-kampus/`.