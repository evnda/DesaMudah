# DesaMudah

**Sistem Informasi Pelayanan Administrasi Desa Berbasis Web**

## Deskripsi Proyek

DesaMudah merupakan aplikasi berbasis web yang dikembangkan untuk membantu proses pelayanan administrasi desa secara online. Aplikasi ini dirancang agar masyarakat dapat mengajukan layanan administrasi tanpa harus selalu datang langsung ke kantor desa.

Melalui DesaMudah, masyarakat dapat melihat informasi layanan, mengirim pengajuan, mengunggah dokumen persyaratan, serta memantau perkembangan pengajuan. Di sisi lain, petugas desa dapat mengelola pengajuan dan memproses permohonan masyarakat secara lebih terstruktur.

Aplikasi ini juga dilengkapi chatbot berbasis aturan untuk membantu memberikan informasi seputar layanan dan prosedur administrasi desa.

## Fitur Aplikasi

### 1. Masyarakat
- Registrasi dan login akun.
- Melihat daftar layanan administrasi desa.
- Melihat informasi dan persyaratan setiap layanan.
- Mengajukan layanan secara online.
- Mengunggah dokumen persyaratan.
- Memantau status pengajuan.
- Melihat riwayat pengajuan.
- Menerima notifikasi perubahan status.
- Mengunduh dokumen hasil layanan.
- Menggunakan chatbot untuk memperoleh informasi layanan.

### 2. Admin Desa
- Mengelola informasi layanan administrasi.
- Melihat dan memeriksa pengajuan masyarakat.
- Memverifikasi kelengkapan dokumen.
- Meminta perbaikan dokumen kepada masyarakat.
- Menolak pengajuan yang tidak memenuhi ketentuan.
- Meneruskan pengajuan kepada Kepala Desa apabila membutuhkan persetujuan.
- Memproses pengajuan yang telah disetujui.
- Mengunggah dokumen hasil layanan.
- Melihat riwayat aktivitas dan proses pengajuan.

### 3. Kepala Desa
- Melihat daftar pengajuan yang diteruskan oleh admin.
- Memeriksa informasi pengajuan masyarakat.
- Melihat dokumen persyaratan.
- Melihat riwayat proses pengajuan.
- Memberikan keputusan persetujuan atau penolakan.
- Melihat rekap pelayanan desa.

## Chatbot

DesaMudah dilengkapi chatbot berbasis Rule-Based yang digunakan untuk membantu masyarakat memperoleh informasi mengenai pelayanan administrasi desa.

Chatbot bekerja dengan mencocokkan kata kunci dari pesan pengguna dengan informasi yang tersedia di dalam basis pengetahuan.

Metode yang digunakan meliputi:
- Rule-Based untuk menentukan pola jawaban berdasarkan aturan yang telah dibuat.
- Keyword Matching untuk mencocokkan kata kunci dari pertanyaan pengguna.
- Intent Classification untuk mengelompokkan pertanyaan berdasarkan maksudnya.
- Scoring untuk menentukan kecocokan antara pertanyaan dan informasi yang tersedia.
- Knowledge Base sebagai tempat penyimpanan pertanyaan, kata kunci, kategori, dan jawaban chatbot.

Chatbot ini tidak menggunakan Large Language Model (LLM) atau AI generatif. Jawaban diberikan berdasarkan aturan dan data pengetahuan yang telah disiapkan.

## Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| Python | Bahasa pemrograman utama |
| Flask | Framework pengembangan web |
| MySQL | Pengelolaan basis data |
| HTML | Struktur halaman web |
| CSS | Pengaturan tampilan aplikasi |
| JavaScript | Interaksi pada halaman web |
| XAMPP | Menjalankan layanan MySQL secara lokal |

## Alur Pelayanan

1. Masyarakat membuat akun dan melakukan login.
2. Masyarakat memilih layanan administrasi yang dibutuhkan.
3. Masyarakat mengisi formulir pengajuan dan mengunggah dokumen persyaratan.
4. Admin memeriksa pengajuan dan kelengkapan dokumen.
5. Jika dokumen perlu diperbaiki, admin dapat mengirimkan permintaan perbaikan kepada masyarakat.
6. Jika layanan membutuhkan persetujuan Kepala Desa, pengajuan diteruskan untuk diperiksa dan diputuskan.
7. Setelah disetujui, admin melanjutkan proses pelayanan.
8. Admin mengunggah dokumen hasil layanan.
9. Masyarakat menerima notifikasi dan dapat mengunduh dokumen hasil layanan.

## Struktur Basis Data

Aplikasi DesaMudah menggunakan MySQL sebagai sistem pengelolaan basis data.

Beberapa tabel yang digunakan antara lain:

- `users` – menyimpan data pengguna dan hak akses.
- `layanan` – menyimpan informasi jenis layanan desa.
- `persyaratan` – menyimpan persyaratan setiap layanan.
- `pengajuan` – menyimpan data pengajuan masyarakat.
- `dokumen_pengajuan` – menyimpan informasi dokumen yang diunggah.
- `riwayat_status` – mencatat perubahan status pengajuan.
- `persetujuan` – menyimpan data keputusan persetujuan.
- `notifikasi` – menyimpan pemberitahuan kepada pengguna.
- `knowledge_base` – menyimpan basis pengetahuan chatbot.
- `chat_logs` – menyimpan riwayat percakapan chatbot.

## Instalasi dan Menjalankan Aplikasi

### 1. Persiapan

Pastikan perangkat sudah memiliki:
- Python
- XAMPP
- MySQL
- Git (jika mengunduh melalui repository)

### 2. Clone Repository

```bash
git clone https://github.com/evnda/DesaMudah.git
```

Masuk ke direktori proyek:

```bash
cd DesaMudah
```

### 3. Membuat Virtual Environment

python -m venv venv

Aktifkan virtual environment melalui PowerShell:

.\venv\Scripts\Activate.ps1

4. Instalasi Dependencies

pip install -r requirements.txt

5. Konfigurasi Database

Jalankan Apache dan MySQL melalui XAMPP.

Buka phpMyAdmin melalui http://localhost/phpmyadmin.

Buat database sesuai nama yang digunakan pada konfigurasi aplikasi.

Impor file SQL yang tersedia di folder kodeSQL.

Sesuaikan konfigurasi koneksi database pada file konfigurasi proyek.

6. Menjalankan Aplikasi

Pastikan virtual environment sudah aktif, kemudian jalankan:

python app.py

Buka aplikasi melalui browser:

http://127.0.0.1:5000

Penggunaan AI dalam Pengembangan

Dalam proses pengembangan DesaMudah, AI digunakan sebagai alat bantu untuk mendukung beberapa tahapan, seperti perencanaan fitur, pemahaman kode program, pencarian solusi terhadap error, pemberian saran tampilan antarmuka, dan penyusunan dokumentasi.

Implementasi, penyesuaian kode, pengujian fitur, serta pengambilan keputusan pengembangan tetap dilakukan oleh pengembang.

Status Pengembangan

DesaMudah dikembangkan sebagai proyek akhir aplikasi web dengan fokus pada digitalisasi pelayanan administrasi desa. Pengembangan dilakukan secara bertahap, mulai dari perancangan basis data, implementasi fitur, pengelolaan hak akses pengguna, hingga penyempurnaan tampilan dan pengujian aplikasi.
