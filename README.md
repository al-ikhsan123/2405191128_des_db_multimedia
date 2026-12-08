# Praktikum CBIR (Content-Based Image Retrieval)

- Nama : ALIKHSAN
- NIM  : 2405191128
- Mata Kuliah : Basis Data

## Deskripsi
CBIR adalah sistem pencarian gambar berdasarkan isi visual (warna, tekstur, bentuk).
Repo ini berisi dua implementasi:
- `laravel-cbir/` : aplikasi web CBIR dengan Laravel + MySQL
- `python-cbir/`  : implementasi CBIR dengan Python

## Cara Menjalankan Laravel CBIR
1. `cd laravel-cbir`
2. `composer install`
3. `cp .env.example .env` lalu atur `DB_DATABASE=db_cbir`
4. `php artisan key:generate`
5. Import `database/db_cbir.sql` lewat phpMyAdmin
6. `php artisan serve`

## Cara Menjalankan Python CBIR
1. `cd python-cbir`
2. `pip install -r requirements.txt`
3. `python [nama_file_utama].py`

## Dataset
[Link Google Drive jika dataset tidak diupload]
