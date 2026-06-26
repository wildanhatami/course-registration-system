# 📚 Sistem Informasi KRS (Kartu Rencana Studi)

Aplikasi berbasis **Command Line Interface (CLI)** yang dibangun menggunakan **C++** untuk membantu mahasiswa dalam melakukan pengisian Kartu Rencana Studi (KRS) secara digital. Proyek ini merupakan implementasi konsep **Struktur Data** dalam konteks sistem informasi akademik nyata.

## 📋 Deskripsi

Sistem KRS ini mensimulasikan proses pengisian KRS mahasiswa di perguruan tinggi. Mahasiswa dapat mendaftar, login, memilih mata kuliah, membatalkan mata kuliah, serta melihat riwayat nilai dan IPK. Administrator dapat mengelola data mahasiswa, mata kuliah, dan menginput nilai.

## ✨ Fitur Utama

### 🎓 Fitur Mahasiswa
- **Registrasi & Login** — Autentikasi akun menggunakan hashing password
- **Lihat & Pilih Mata Kuliah** — Browse dan daftar mata kuliah yang tersedia
- **Tambah/Batal MK** — Tambah atau batalkan mata kuliah dari KRS
- **Undo Aksi** — Batalkan aksi terakhir (tambah/batal MK) menggunakan struktur **Stack**
- **Validasi Prasyarat** — Sistem otomatis mengecek prasyarat sebelum mengambil MK
- **Validasi SKS** — Batasan SKS maksimum berdasarkan semester
- **Lihat KRS** — Tampilkan daftar mata kuliah yang sudah diambil
- **Export KRS** — Export Kartu Rencana Studi ke file `.txt`
- **Riwayat Nilai & IPK** — Lihat transkrip nilai dan hitung IPK

### 🛠️ Fitur Administrator
- **Kelola Mata Kuliah** — Tambah, edit, dan hapus data mata kuliah
- **Kelola Mahasiswa** — Tambah, edit, hapus, dan reset password mahasiswa
- **Input Nilai** — Memasukkan nilai akhir mahasiswa per mata kuliah
- **Laporan KRS** — Laporan statistik pengisian KRS dan kuota mata kuliah

## 🧩 Struktur Data yang Digunakan

| Struktur Data | Penggunaan |
|---|---|
| **Stack** | Menyimpan riwayat aksi untuk fitur undo tambah/batal MK |
| **Sorting** (std::sort) | Mengurutkan daftar mata kuliah berdasarkan kode atau nama |
| **Hash Map** (unordered_map) | Penyimpanan data mahasiswa dan mata kuliah (hashing login) |
| **Vector** | Menyimpan daftar KRS, prasyarat, dan riwayat nilai |
| **Map** | Menyimpan nilai mutu per mahasiswa per mata kuliah |

## 🗂️ Struktur Proyek

```
academic-registration-system/
├── .github/
│   └── workflows/
│       └── cmake-single-platform.yml   # CI/CD dengan GitHub Actions
├── include/                            # Header files
│   ├── models.h                        # Definisi struct: Mahasiswa, MataKuliah, dll.
│   ├── globals.h                       # Variabel global (akun, matkul, sesi)
│   ├── utils.h                         # Deklarasi fungsi utilitas
│   ├── data_manager.h                  # Deklarasi fungsi baca/tulis file
│   ├── menu.h                          # Deklarasi menu utama
│   ├── student_manager.h               # Deklarasi fungsi manajemen mahasiswa
│   ├── course_manager.h                # Deklarasi fungsi manajemen mata kuliah
│   ├── krs_manager.h                   # Deklarasi fungsi KRS (lihat, export, undo)
│   └── grade_manager.h                 # Deklarasi fungsi nilai & IPK
├── src/                                # Source files
│   ├── main.cpp                        # Entry point program
│   ├── menu.cpp                        # Implementasi menu utama & login
│   ├── student_manager.cpp             # Implementasi manajemen mahasiswa & admin
│   ├── course_manager.cpp              # Implementasi manajemen mata kuliah
│   ├── krs_manager.cpp                 # Implementasi KRS, export, undo
│   ├── grade_manager.cpp               # Implementasi input nilai & simulasi IPK
│   ├── data_manager.cpp                # Implementasi baca/tulis file .dat
│   ├── globals.cpp                     # Definisi variabel global
│   └── utils.cpp                       # Implementasi fungsi utilitas & hashing
├── CMakeLists.txt                      # Build configuration
├── .gitignore
└── README.md
```

## 🚀 Cara Menjalankan

### Persyaratan
- Compiler C++17 atau lebih baru (g++ / clang++)
- CMake 3.10+

### Build dengan CMake (Direkomendasikan)

```bash
# Clone repository
git clone https://github.com/wildanhatami/academic-registration-system.git
cd academic-registration-system

# Build
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build

# Jalankan
./build/krs_app
```

### Build Manual dengan g++

```bash
g++ -std=c++17 -Iinclude src/*.cpp -o krs_app
./krs_app
```

## 🔐 Akun Default

| Role | NIM / Username | Password |
|---|---|---|
| Administrator | `admin` | `admin123` |
| Mahasiswa | (daftar sendiri) | (ditentukan saat registrasi) |

> **Catatan:** Saat pertama kali dijalankan, sistem akan otomatis membuat data mata kuliah default untuk semester 1–4 program Ilmu Komputer.

## 💾 Penyimpanan Data

Data disimpan secara lokal dalam format file teks terdelimitasi (`|`):

| File | Isi |
|---|---|
| `mahasiswa.dat` | Data akun mahasiswa |
| `matakuliah.dat` | Data mata kuliah beserta kuota dan prasyarat |
| `krs.dat` | Data KRS (mata kuliah yang diambil tiap mahasiswa) |
| `nilai.dat` | Riwayat nilai mahasiswa |

> File-file `.dat` tidak di-track oleh Git (lihat `.gitignore`).

## 📌 Kontributor

Dikembangkan sebagai **Proyek Mata Kuliah Struktur Data** oleh:
- Wildan Hatami
- Naufal Akmal Rizqulloh

---

> *Sistem ini dikembangkan untuk keperluan akademik dan pembelajaran konsep Struktur Data.*
