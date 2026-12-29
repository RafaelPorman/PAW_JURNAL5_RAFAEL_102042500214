# CeLOE LMS

CeLOE LMS adalah aplikasi pembelajaran online untuk membantu dosen dan mahasiswa mengelola kegiatan perkuliahan, materi, tugas, pengumpulan jawaban, dan penilaian.

## Fitur untuk Pengguna

### Mahasiswa

- Masuk atau membuat akun mahasiswa.
- Menjelajahi katalog mata kuliah, mencari kelas, memfilter semester, dan mengurutkan daftar.
- Mengajukan pendaftaran mata kuliah dan melihat status persetujuannya.
- Membaca materi dan mengumpulkan jawaban tugas pada kelas yang sudah disetujui.
- Melihat nilai, status kelulusan, dan catatan dosen setelah tugas dinilai.

### Dosen

- Melihat mata kuliah yang diampu serta mengelola kelas, materi, dan tugas.
- Menyetujui atau menolak permintaan pendaftaran mahasiswa.
- Melihat daftar mahasiswa yang sudah/belum mengumpulkan tugas.
- Memberi nilai 0–100 dan catatan pada jawaban mahasiswa.
- Melihat rata-rata nilai yang dihitung otomatis dan mengunduh rekap tugas sebagai CSV.

## Menjalankan Aplikasi

Untuk membuka aplikasi di komputer lokal, siapkan PHP 8.2 atau lebih baru, Composer, dan MySQL/MariaDB (misalnya melalui XAMPP atau Laragon).

1. Pasang dependensi dari folder proyek:

   ```bash
   composer install
   ```

2. Salin `.env.example` menjadi `.env`, lalu isi pengaturan koneksi database (`DB_DATABASE`, `DB_USERNAME`, dan `DB_PASSWORD`). Buat database tersebut terlebih dahulu di MySQL.

   Windows PowerShell:

   ```powershell
   Copy-Item .env.example .env
   ```

3. Siapkan kunci dan database:

   ```bash
   php artisan key:generate
   php artisan migrate:fresh --seed
   ```

   **Catatan:** `migrate:fresh` menghapus tabel aplikasi sebelum membuat ulang database. Gunakan hanya pada database lokal untuk demonstrasi, bukan database berisi data penting.

4. Jalankan server:

   ```bash
   php artisan serve
   ```

5. Buka `http://127.0.0.1:8000` di browser.

## Akun Demo

Seeder menyediakan akun berikut. Gunakan akun mahasiswa tambahan untuk mencoba variasi status pengumpulan.

| Peran | Email | Kata sandi |
| --- | --- | --- |
| Dosen | `dosen@celoe.test` | `dosen123` |
| Mahasiswa | `mahasiswa@celoe.test` | `mahasiswa123` |
| Mahasiswa tambahan | `siti@celoe.test` | `mahasiswa123` |

Pendaftaran dari halaman publik hanya membuat akun mahasiswa. Akun demo ini ditujukan untuk mencoba fitur aplikasi secara lokal.

## Panduan Singkat

1. Masuk menggunakan akun dosen atau mahasiswa.
2. Dari sisi mahasiswa, buka **Katalog Mata Kuliah**, coba pencarian/filter/pengurutan, lalu ajukan pendaftaran. Materi dan tugas dapat dibuka setelah dosen menyetujui permintaan.
3. Dari sisi dosen, buka mata kuliah yang diampu untuk mengelola kelas. Pada daftar pengumpulan, periksa jawaban, isi nilai dan catatan, lalu simpan. Ringkasan rata-rata akan mengikuti nilai yang sudah diberikan.
4. Gunakan tombol **Export CSV** pada halaman daftar pengumpulan untuk mengunduh rekap mahasiswa pada tugas tersebut.
5. Mahasiswa dapat melihat nilai dan catatan dosen pada detail mata kuliah setelah penilaian diberikan.

## Daftar Bukti Screenshot untuk Jurnal

Saya tidak menyertakan screenshot. Ambil bukti **full screen** saat pengujian, dengan **jam dan tanggal sistem terlihat**, untuk poin-poin berikut:

- **A — Halaman Login:** tampilkan halaman login CeLOE LMS.
- **B — Dashboard:** dokumentasikan dashboard setelah login sebagai dosen dan sebagai mahasiswa.
- **C — Katalog Mata Kuliah:** tunjukkan hasil pencarian beserta filter semester dan pengurutan yang sedang dipilih.
- **D — Rekap Pengumpulan (Dosen):** tampilkan kartu rata-rata nilai, form nilai dan catatan dosen, serta tombol **Export CSV**.
- **E — Detail Mata Kuliah (Mahasiswa):** tampilkan nilai dan catatan dosen pada tugas yang sudah dinilai.
- **F — File CSV:** buka file hasil unduhan di Microsoft Excel, LibreOffice Calc, atau Google Sheets dan tampilkan isi rekapnya.
- **G — Tautan repositori:** cantumkan tautan repositori GitHub pribadi berisi kode Modul 4. Ini bukan screenshot fitur, tetapi tetap diminta pada bagian output jurnal.

