# Aplikasi Layanan BPMSPH

Aplikasi web untuk mendukung layanan publik Balai Pengujian Mutu dan Sertifikasi Produk Hewan (BPMSPH). Masyarakat dapat mengakses informasi layanan, mengirim pengaduan, dan mengisi Pakta Integritas. Petugas mengelola pengaduan, data Pakta Integritas, serta konten website melalui dashboard admin.

## Fitur utama

- Halaman publik untuk informasi layanan, kontak, dan konten website.
- Form pengaduan beserta pengelolaan status, penerusan kepada kepala bagian, dan jawaban pengaduan.
- Form Pakta Integritas, dokumen PDF, dan penilaian.
- Dashboard admin untuk statistik, ekspor data, serta pengelolaan akun, kategori pengaduan, kepentingan Pakta, banner, dan layanan website.
- Akses dashboard dibatasi sesuai role pengguna.

## Role pengguna

- **Super Admin** — mengelola akun, pengaduan, Pakta Integritas, pilihan form, dan konten website.
- **Admin Pengaduan** — menangani pengaduan dan kategori pengaduan.
- **Admin Pakta** — mengelola data serta penilaian Pakta Integritas dan pilihan kepentingan.
- **Kepala Bagian** — menangani pengaduan yang diteruskan kepadanya.

## Teknologi

- PHP 8.3 atau lebih baru dan Laravel 13.
- SQLite sebagai database bawaan; MySQL juga tersedia melalui konfigurasi Laravel.
- Composer untuk dependensi PHP.
- Node.js dan npm untuk aset frontend melalui Vite.
- Dompdf untuk dokumen PDF dan PhpSpreadsheet untuk ekspor Excel.

## Menjalankan aplikasi

Pastikan PHP, Composer, Node.js, dan npm telah terpasang. Dari direktori proyek jalankan:

```bash
composer run setup
php artisan db:seed
php artisan serve
```

Perintah setup memasang dependensi, menyiapkan file environment dan application key, menjalankan migrasi, serta membangun aset frontend. Secara bawaan, SQLite menggunakan `database/database.sqlite`. Sesuaikan konfigurasi database di `.env` jika menggunakan MySQL.

Seeder membuat akun awal untuk **Super Admin**, **Admin Pengaduan**, dan **Admin Pakta**. Username akun dapat dilihat di `database/seeders/DatabaseSeeder.php`. Ganti password awal sebelum aplikasi digunakan di lingkungan produksi.

Buka alamat yang ditampilkan oleh `php artisan serve`. Halaman login admin tersedia di `/admin/login`.

Untuk pengembangan aset frontend, jalankan `npm run dev`. Untuk menjalankan tes aplikasi:

```bash
php artisan test
```

## Perbaikan terbaru

- Seeder kini membuat atau memperbarui akun Super Admin, Admin Pengaduan, dan Admin Pakta sehingga aman dijalankan berulang kali.
- Garis bawah pada tombol logout di sidebar admin dihilangkan.
- Judul dan deskripsi halaman admin dirapikan pada tampilan responsif agar berada di tengah dan tidak tertutup tombol hamburger.
- Jarak dan padding footer halaman publik dipadatkan pada layar kecil.
- Pengaturan posisi horizontal dan vertikal banner dihapus sesuai permintaan; unggah dan pratinjau banner tetap tersedia.

**© 2026 Kaysan Tech (KT). Dikembangkan oleh Kaysan Tech**