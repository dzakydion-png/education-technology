# Education Technology Platform

Platform pembelajaran online berbasis web yang memungkinkan guru dan siswa untuk berinteraksi melalui sistem kursus dan latihan soal.

## Fitur Utama

### 1. Sistem Autentikasi & Manajemen Pengguna

#### Registrasi
- Pendaftaran akun baru dengan role **Student** atau **Teacher**
- Validasi email (format & unique)
- Validasi password (minimal 8 karakter)
- Password otomatis di-hash menggunakan bcrypt untuk keamanan

#### Login
- Login menggunakan email dan password
- Validasi kredensial dengan password terenkripsi
- Session management untuk menjaga status login
- Redirect otomatis berdasarkan role:
  - Student → Dashboard Student
  - Teacher → Dashboard Teacher

#### Logout
- Menghapus session dan mengakhiri sesi login

---

### 2. Fitur untuk Student

#### Dashboard Student
- Menampilkan semua kategori kursus yang tersedia
- Navigasi mudah untuk memilih kategori pembelajaran

#### Penjelajahan Kursus
- **Lihat Kategori**: Browse semua kategori kursus
- **Kursus per Kategori**: Melihat daftar kursus berdasarkan kategori yang dipilih
- **Search Kursus**: Mencari kursus berdasarkan nama (case-insensitive)

#### Sistem Latihan & Quiz
- **Akses Latihan Soal**: Melihat semua latihan/soal dalam sebuah kursus
- **Mengerjakan Quiz**: 
  - Form interaktif untuk menjawab soal
  - Evaluasi otomatis menggunakan quiz helper
  - Pencocokan jawaban case-insensitive
- **Hasil & Skor**:
  - Menampilkan skor total (skala 0-100)
  - Detail jawaban per soal (benar/salah)
  - Perbandingan jawaban siswa dengan jawaban yang benar
  - Penyimpanan skor ke database untuk tracking progress

#### Manajemen Profil
- **Lihat Profil**: Menampilkan informasi profil lengkap
- **Edit Profil**: 
  - Nama Lengkap (Full Name)
  - Alamat
  - Pendidikan Terakhir (Last Education)
  - Validasi otomatis dengan Sequelize
  - Pembuatan profil baru jika belum ada

---

### 3. Fitur untuk Teacher

#### Dashboard Teacher
- **Statistik & Analytics**:
  - Menampilkan skor siswa secara agregat
  - Pengelompokan skor per kategori
  - Akumulasi nilai per siswa per kategori
  - Data terurut berdasarkan waktu terbaru
- **Visualisasi Data**:
  - Data chart per kategori
  - Perbandingan performa siswa
  - Labels dan scores untuk visualisasi grafik

#### Manajemen Soal/Latihan (CRUD)
- **Tambah Soal Baru**:
  - Form untuk membuat soal baru
  - Pilih kategori dan kursus terkait
  - Input pertanyaan dan kunci jawaban
  - Validasi course selection
  
- **Edit Soal**:
  - Update pertanyaan yang sudah ada
  - Ubah kunci jawaban
  - Pindah soal ke kursus/kategori lain
  
- **Hapus Soal**:
  - Menghapus soal dari database
  - Mendukung method GET dan POST untuk kompatibilitas
  - Auto redirect ke dashboard setelah delete

#### Manajemen Profil
- Fitur sama dengan student:
  - Lihat dan edit profil lengkap
  - Update informasi personal

---

### 4. Sistem Kursus & Kategori

#### Browsing & Navigation
- **Halaman Utama (Home)**:
  - Browse semua kursus dengan informasi kategori
  - Fitur search untuk filter kursus by name
  - Akses tanpa perlu login (public view)
  
- **Halaman Kategori**:
  - Daftar semua kategori dengan jumlah kursus
  - Include relasi course untuk informasi lengkap

#### Relasi Data
- Category has many Courses
- Course has many Exercises
- Exercise belongs to Course
- Course belongs to Category

---

### 5. Sistem Penilaian & Tracking

#### Score Management
- **Penyimpanan Otomatis**:
  - Setiap jawaban siswa disimpan ke database
  - Foreign key ke User dan Exercise
  - Final Score: 0 (salah) atau 1 (benar)
  
- **Perhitungan Skor**:
  - Skor mentah: jumlah jawaban benar
  - Skor tampilan: persentase × 10 (skala 0-100)
  - Getter method untuk konversi otomatis
  
- **Reporting untuk Teacher**:
  - Aggregate score per student per category
  - Historical data dengan timestamp
  - Grouping untuk analisis performa

---

### 6. Fitur Keamanan

#### Authentication & Authorization
- **Session-based Authentication**:
  - Session middleware dengan secret key
  - Session data tersimpan selama user login
  - Auto destroy session saat logout

- **Route Protection**:
  - Middleware `isLoggedIn` untuk route protection
  - Redirect ke home jika belum login
  - Session tersedia di semua EJS views

- **Role-based Access Control**:
  - Pemisahan route `/student/*` dan `/teacher/*`
  - Validasi role saat login
  - Akses sesuai dengan hak akses masing-masing role

#### Password Security
- Bcrypt hashing dengan salt rounds 10
- Hash otomatis via Sequelize hooks
- Compare password untuk validasi login

---

### 7. Validasi & Error Handling

#### Validasi Level Database (Sequelize)
- **User Model**:
  - Email: not empty, valid format, unique
  - Password: not empty, minimum 8 characters
  - Role: not empty, only 'student' or 'teacher'

#### Error Messages
- Custom error messages dalam Bahasa Indonesia
- SequelizeValidationError handling
- User-friendly error display di form

#### 404 & Fallback
- Custom 404 handler untuk invalid routes
- Method dan URL display untuk debugging

---

### 8. Helper & Utilities

#### Quiz Helper (`helpers/quiz.js`)
- **Create**: Transform exercises menjadi quiz format
- **Evaluate**: 
  - Automatic answer checking
  - Case-insensitive comparison
  - Detail breakdown per question
  - Score calculation

---

## Teknologi yang Digunakan

- **Backend**: Node.js, Express.js
- **Database**: PostgreSQL dengan Sequelize ORM
- **View Engine**: EJS (Embedded JavaScript)
- **Authentication**: express-session, bcryptjs
- **CSS Framework**: (sesuai implementasi di views)

---

## Struktur Role & Akses

| Role | Dashboard | Profile | Courses | Exercises | Manage Exercises | View Scores |
|------|-----------|---------|---------|-----------|------------------|-------------|
| Student | ✅ | ✅ | ✅ Browse | ✅ Take Quiz | ❌ | ✅ Own Scores |
| Teacher | ✅ | ✅ | ✅ View | ✅ View All | ✅ CRUD | ✅ All Students |
| Guest | ❌ | ❌ | ✅ Browse | ❌ | ❌ | ❌ |

---

## Alur Kerja Aplikasi

### Untuk Student:
1. Register/Login → Student Dashboard
2. Pilih Kategori → Lihat Kursus dalam Kategori
3. Pilih Kursus → Lihat Latihan/Soal
4. Kerjakan Quiz → Submit Jawaban
5. Lihat Hasil & Skor → Skor tersimpan otomatis

### Untuk Teacher:
1. Register/Login → Teacher Dashboard
2. Lihat Statistik Skor Siswa (Chart & Table)
3. Kelola Soal: Tambah/Edit/Hapus
4. Monitor Progress Siswa per Kategori
5. Analisis Performa melalui Dashboard
