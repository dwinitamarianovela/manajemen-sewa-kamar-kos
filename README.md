# 🏠 Sistem Manajemen Sewa Kamar Kos (Berbasis Konsol)

Aplikasi berbasis konsol (*Command Line Interface*) yang dibangun menggunakan **Bahasa C** dengan pendekatan **Pemrograman Modular** untuk membantu pengelolaan operasional rumah kos secara efisien, terstruktur, dan tersimpan secara permanen.

## 👥 Anggota Kelompok 2
* **Alfarabi Rasebdriya Citarre        (26071100444)**
* **Dwinita Maria Novela               (26071102777)**
* **Irfan Islami Parsa                 (26071100299)**
* **Nadira Syafiyah Hasibuan           (26071102880)**
* **Rizky Dwi Putra                    (26071103137)**

---

## 🎯 Latar Belakang & Tujuan Pembuatan
Latar Belakang
Pengelolaan kos yang masih mengandalkan pencatatan manual di buku kas sering kali menyulitkan pemilik kos dalam mengecek kamar mana yang masih kosong, melacak riwayat pembayaran penghuni, serta mencari data saat dibutuhkan. Oleh karena itu, dibuatlah aplikasi ini sebagai solusi pencatatan terpusat yang mudah digunakan melalui komputer.
Tujuan Pembuatan Program
1. **Digitalisasi Pencatatan Kos:** Menggantikan pencatatan manual agar data kamar, penghuni, dan transaksi tersimpan secara terstruktur di dalam memori program.
2. **Mempermudah Pengelolaan & Transaksi:** Membantu pengelola kos memantau ketersediaan kamar, mengelola data penghuni aktif, dan mencetak bukti pembayaran (struk) secara cepat.
3. **Penerapan Konsep Pemrograman C:** Mengimplementasikan materi perkuliahan ke dalam studi kasus nyata, meliputi:
Struct & Array of Struct: Mengelompokkan data yang saling berkaitan (seperti data kamar atau data transaksi) ke dalam satu cetakan tipe data dan menyimpannya dalam bentuk daftar (array).
Fungsi Modular (.h dan .c): Memecah program besar menjadi beberapa bagian kecil berdasarkan fungsinya agar kode rapi dan mudah dikerjakan bersama dalam tim.
Pointer: Mengirimkan alamat memori variabel penghitung jumlah data (jk, jp, jt/jmlT) antar fungsi agar setiap penambahan data selalu ter-update secara akurat.
Perulangan (Looping) & Percabangan (Conditionals): Mengatur tampilan menu yang terus berulang (while), menampilkan seluruh isi daftar data (for), serta menyeleksi pilihan menu dan validasi login (if-else dan switch-case).

## 🔄 Alur Kerja Program (Workflow)
Secara sederhana, alur penggunaan aplikasi dari awal dibuka hingga selesai berjalan seperti berikut:
[Mulai Program] 
       │
       ▼
[Halaman Login Admin] ──(Salah Password)──► [Ulangi Input Login]
       │ (Berhasil)
       ▼
[Menu Utama Aplikasi]
  ├──► 1. Kelola Data Kamar     (Tambah / Lihat / Update Kamar)
  ├──► 2. Kelola Data Penghuni  (Tambah / Lihat / Cari / Hapus Penghuni)
  ├──► 3. Kelola Transaksi      (Catat Bayar / Lihat Riwayat / Cetak Struk)
  └──► 0. Keluar Program ──► [Selesai]


## ✨ Daftar Fitur & Kegunaannya
1. **Autentikasi Login Admin (login.c)
Login Admin:** Memeriksa kecocokan username dan password menggunakan percabangan (if-else) dan perbandingan teks (strcmp) agar hanya pengelola kos yang berwenang yang bisa masuk ke dalam sistem.
Proteksi Akses: Menggunakan perulangan untuk memastikan pengguna tidak dapat masuk ke menu utama sebelum memasukkan akun yang valid.
2. **Manajemen Data Kamar (kamar.c)
Tambah Data Kamar:** Mendaftarkan kamar baru dengan mengisi nomor kamar, tipe/fasilitas, harga sewa per bulan, serta status ketersediaan kamar (Kosong/Terisi).
Lihat Daftar Kamar: Menampilkan seluruh kamar yang terdaftar dalam bentuk tabel menggunakan perulangan agar pengelola langsung mengetahui kamar mana yang kosong dan terisi.
Update / Ubah Data Kamar: Memperbarui harga sewa atau mengubah status ketersediaan kamar ketika kamar ditempati penghuni baru maupun saat ditinggalkan.
3. **Manajemen Data Penghuni (penghuni.c)
Tambah Data Penghuni:** Mencatat identitas penyewa baru (ID Penghuni, nama lengkap, nomor HP, serta nomor kamar yang ditempati).
Lihat Daftar Penghuni: Menampilkan seluruh daftar penghuni aktif beserta nomor kamar masing-masing secara rapi menggunakan perulangan.
Cari / Hapus Data Penghuni: Mempermudah pencarian data penyewa tertentu dan menghapus data penyewa yang sudah berhenti menyewa (check-out).
4. **Manajemen Transaksi & Struk (transaksi.c)
Tambah Transaksi Pembayaran:** Mencatat pembayaran sewa kamar baru dengan menginput ID Transaksi (contoh: TRX101), ID Penghuni/nomor kamar, bulan/tanggal bayar, serta nominal pembayaran.
Lihat Riwayat Transaksi: Menampilkan seluruh daftar transaksi pembayaran yang pernah dilakukan dalam bentuk tabel menggunakan perulangan.
Cetak Struk Pembayaran: Mencetak bukti pembayaran resmi (kwitansi) di layar berdasarkan transaksi yang dipilih untuk diberikan kepada penghuni kos sebagai tanda lunas.
5. **Navigasi Menu Utama (main.c)
Pusat Kendali Menu:** Menjadi penghubung utama seluruh modul di atas menggunakan perulangan (while) dan percabangan (switch-case) sehingga pengguna dapat berpindah antar menu dengan mudah.

## 📁 Struktur & Daftar File Proyek
Proyek ini disusun secara modular dengan memisahkan file deklarasi (include/) dan file kode utama (src/). Total terdapat 10 file kode utama (5 file .h dan 5 file .c):
manajemen-sewa-kamar-kos/
├── include/               # Folder berisi file Header (.h) untuk deklarasi struct & fungsi
│   ├── model.h            # Definisi struktur data (User, Kamar, Penghuni, Transaksi)
│   ├── login.h            # Deklarasi fungsi proses login
│   ├── kamar.h            # Deklarasi fungsi-fungsi manajemen kamar
│   ├── penghuni.h         # Deklarasi fungsi-fungsi manajemen penghuni
│   └── transaksi.h        # Deklarasi fungsi-fungsi transaksi & cetak struk
│
├── src/                   # Folder berisi file Source Code (.c) untuk logika program
│   ├── main.c             # Program utama dan pusat navigasi menu
│   ├── login.c            # Implementasi logika validasi login admin
│   ├── kamar.c            # Implementasi logika tambah, lihat, dan update kamar
│   ├── penghuni.c         # Implementasi logika tambah, lihat, cari, dan hapus penghuni
│   └── transaksi.c        # Implementasi logika tambah transaksi, riwayat, & cetak struk
│
├── kos.exe                # File aplikasi hasil compile yang siap dijalankan (Windows)
└── README.md              # Dokumentasi lengkap proyek (pengganti laporan)


## 🚀 Panduan Instalasi & Cara Menjalankan

### Prasyarat
Komputer/Laptop sudah terinstal kompiler bahasa C (GCC / MinGW).
Terminal (Command Prompt, PowerShell, atau Terminal VS Code) sudah diarahkan ke dalam folder utama proyek (manajemen-sewa-kamar-kos).
Langkah 1: Menggabungkan & Meng-compile Kode
Ketik perintah berikut di terminal untuk menggabungkan seluruh file di folder include dan src menjadi satu file aplikasi (kos.exe):
gcc -Iinclude src/*.c -o kos.exe

(Jika tidak muncul pesan error berwarna merah, berarti proses compile berhasil).
Langkah 2: Menjalankan Program
Setelah berhasil di-compile, jalankan aplikasi menggunakan perintah berikut:
pengguna windows:
./kos.exe

pengguna Linus/MacOs:
./kos


### Panduan Penggunaan & Contoh Simulasi
Agar alur data saling terhubung dengan benar saat aplikasi digunakan, ikuti urutan langkah berikut:
1. **Login ke Sistem**
Masukkan akun default admin saat aplikasi pertama kali terbuka:
Username: admin
Password: admin123
2. **Tambahkan Data Kamar Terlebih Dahulu**
Masuk ke menu Manajemen Kamar \rightarrow pilih Tambah Kamar.
Contoh input: Nomor Kamar 101, Harga 750000, Status Kosong.
3. **Daftarkan Data Penghuni Baru**
Masuk ke menu Manajemen Penghuni \rightarrow pilih Tambah Penghuni.
Contoh input: ID Penghuni P001, Nama Budi Santoso, Nomor Kamar 101.
4. **Catat Transaksi Pembayaran & Cetak Struk**
Masuk ke menu Manajemen Transaksi \rightarrow pilih Tambah Transaksi.
Contoh input: ID Transaksi TRX101 (disesuaikan dengan nomor kamar), ID Penghuni P001, Nominal 750000.
Setelah transaksi tersimpan, pilih menu Cetak Struk dan masukkan TRX101 untuk menampilkan pembuktian di layar