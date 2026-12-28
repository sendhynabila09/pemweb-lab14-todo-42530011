
# TaskFlow — Full-Stack Todo List

## Identitas
- Nama: Sendhy Nabila Pramesty
- NIM: 42530011
- Mata Kuliah: Pemrograman Web
- Praktikum: Pertemuan 14

## Deskripsi
TaskFlow merupakan aplikasi pengelola tugas kuliah berbasis
RESTful JSON API dan Fetch API yang mendukung operasi CRUD
tanpa memuat ulang halaman secara penuh.

## Teknologi
- Node.js
- Express.js
- MySQL
- HTML dan CSS
- JavaScript ES6+
- Fetch API

## Fitur
- Tambah, tampilkan, edit, dan hapus tugas.
- Penandaan status tugas selesai.
- Pencarian real-time dan filter status.
- Statistik tugas.
- Loading, Success, Empty, Idle, dan Error State.
- Custom Modal dan notifikasi Toast.
- Lab Challenge: Overdue Highlight.

## Cara Menjalankan
1. Clone repository.
2. Jalankan npm install.
3. Import database.sql melalui MySQL Workbench.
4. Salin .env.example menjadi .env.
5. Sesuaikan konfigurasi database.
6. Jalankan npm run dev.
7. Buka http://localhost:3000.

## Endpoint API

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | /api/tasks | Mengambil semua tugas |
| GET | /api/tasks/:id | Mengambil detail tugas |
| POST | /api/tasks | Menambah tugas |
| PUT | /api/tasks/:id | Memperbarui tugas |
| DELETE | /api/tasks/:id | Menghapus tugas |

## Lab Challenge
Overdue Highlight memberikan badge Terlambat dan sorotan
merah pada tugas yang belum selesai dan sudah melewati
tanggal tenggat waktu.
