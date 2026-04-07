# Aplikasi Web Jurnal Kegiatan PKL Siswa

Aplikasi web untuk pencatatan kegiatan PKL siswa di Lab PPLG BBPPMPV BMTI.

Teknologi:
- PHP 8.2
- Laravel 12
- MySQL
- Bootstrap 5

## Fitur Utama

- Login admin
- Dashboard ringkasan data
- CRUD + pencarian data siswa
- CRUD + pencarian data jurnal kegiatan
- CRUD + pencarian data presensi
- CRUD + pencarian data laporan PKL
- Upload file laporan dan file project

## Struktur Data

- Siswa: `nis`, `nama_siswa`, `jenis_kelamin`, `asal_sekolah`, `tanggal_mulai`, `tanggal_selesai`, `no_hp`, `alamat`
- Jurnal: `nis`, `tanggal_kegiatan`, `uraian_kegiatan`, `catatan_pembimbing`, `paraf_pembimbing`
- Presensi: `nis`, `tanggal`, `keterangan` (`masuk`, `ijin`, `alpha`)
- Laporan PKL: `nis`, `file_laporan`, `file_project`, `nilai_akhir_pkl`

Relasi:
- Satu siswa memiliki banyak jurnal
- Satu siswa memiliki banyak presensi
- Satu siswa memiliki banyak laporan PKL

## Cara Menjalankan

1. Install dependency

```bash
composer install
```

2. Atur koneksi database di `.env`

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=jurnal_pkl
DB_USERNAME=root
DB_PASSWORD=
```

3. Generate key aplikasi

```bash
php artisan key:generate
```

4. Jalankan migrasi + seeder

```bash
php artisan migrate --seed
```

5. Aktifkan link storage untuk file upload

```bash
php artisan storage:link
```

6. Jalankan server

```bash
php artisan serve
```

## Akun Admin Default

- Email: `admin@pkl.local`
- Password: `admin123`

## Catatan

- Semua halaman manajemen data dilindungi middleware `auth` dan `admin`.
- Upload file laporan/project disimpan di storage publik (`storage/app/public`).
