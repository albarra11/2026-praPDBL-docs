# Sistem Peminjaman Ruangan Kampus (Pinjam Ruangan)

## Description
Project ini adalah aplikasi web sederhana untuk mengelola **peminjaman ruangan kampus**.  
Pengguna dapat membuat pengajuan peminjaman ruangan, melihat riwayat peminjaman, melakukan pencarian/filter, melihat detail, mengubah status peminjaman (menunggu/disetujui/ditolak), dan melakukan delete (soft delete di backend).

## Features
- Create peminjaman ruangan
- Validasi bentrok jadwal
- List riwayat peminjaman
- Search & filter (keyword + status)
- Detail peminjaman
- Update status peminjaman (enum: Menunggu/Disetujui/Ditolak)
- Delete peminjaman (soft delete)

## Tech Stack
**Backend**
- ASP.NET Core Web API
- Entity Framework Core
- MySQL

**Frontend**
- HTML
- CSS
- JavaScript (Fetch API)
- Live Server (untuk menjalankan static files)

## Installation

### 1. Set up backend
- masuk ke folder backend : cd <folder-backend>
- Install dependencies (restore): dotnet restore
- Siapkan konfigurasi environment (lihat bagian Environment Variables). Lalu jalankan migration (jika menggunakan EF migration): dotnet ef database update
- Jalankan backend: dotnet run

### 2. Set up frontend
- Frontend menggunakan static files. Jalankan dengan Live Server:
  - buka folder frontend di VScode
  - klik kanan index.html -> open with live server

## Usage
1. pastikan dotnet berjalan (backend)
2. buka frontend melalui live server
3. di halaman list:
    - lihat daftar peminjaman
    - gunakan search/filter
    - klik detail untuk melihat detail
    - klik delete untuk menghapus
4. di halaman buat peminjaman
    - isi form dan submit
5. di halaman detail
    - update status (Menunggu/Disetujui/Ditolak)

## Environment Variables
Backend membutuhkan konfigurasi database MySQL. Isi sesuai .env.example
Contoh (sesuaikan dengan repo backend kamu):
DB_HOST = localhost
DB_PORT = 3306
DB_NAME = pinjamruangan
DB_USER = root
DB_PASSWORD = your_password
