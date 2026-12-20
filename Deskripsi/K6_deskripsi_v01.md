# Deskripsi Sistem: Sistem Presensi & Jurnal Mengajar Kelas

Kelompok 6 | Tugas Besar Praktikum Analisis dan Desain Berorientasi Objek

## 1. Deskripsi Umum
Sistem Presensi & Jurnal Mengajar Kelas adalah aplikasi yang mendigitalisasi pencatatan kehadiran siswa/mahasiswa dan pendokumentasian materi pembelajaran pada setiap sesi pertemuan. Sistem memastikan validasi kehadiran berjalan akurat dan memudahkan pihak akademik memantau ketercapaian silabus.

## 2. Aktor
| Aktor | Tanggung jawab |
|---|---|
| Admin Akademik | Mengelola data master: akun pengguna, mata pelajaran/mata kuliah, kelas, dan jadwal mengajar. |
| Guru / Dosen | Membuka sesi pertemuan, mengisi jurnal mengajar (materi dan catatan), memvalidasi atau mengubah status presensi siswa, dan melihat rekapitulasi kelas. |
| Siswa / Mahasiswa | Melakukan presensi mandiri saat sesi dibuka dan memantau riwayat persentase kehadiran pribadi. |

## 3. Daftar Use Case
| Kode | Nama | Aktor utama | Deskripsi singkat |
|---|---|---|---|
| UC-01 | Login / Autentikasi | Semua aktor | Masuk ke sistem sesuai hak akses. |
| UC-02 | Kelola Data Master Akademik | Admin Akademik | Mengelola data Guru, Siswa, Kelas, dan Jadwal Pertemuan. |
| UC-03 | Buka Sesi Kelas & Isi Jurnal Mengajar | Guru / Dosen | Membuka sesi presensi pada jadwal aktif dan mencatat materi ajar. |
| UC-04 | Lakukan Presensi Mandiri | Siswa / Mahasiswa | Mencatat kehadiran pada sesi yang sedang dibuka. |
| UC-05 | Kelola & Validasi Presensi Siswa | Guru / Dosen | Mengubah status kehadiran secara manual (Izin, Sakit, koreksi Alpha) dan menutup sesi. |
| UC-06 | Lihat Rekapitulasi Presensi & Jurnal | Guru, Siswa, Admin | Melihat riwayat jurnal mengajar dan persentase kehadiran. |

Persentase Kehadiran = (Total Hadir / Total Pertemuan Terlaksana) x 100%

## 4. Class utama
Pengguna (abstrak) dengan turunan Admin, Guru, Siswa; Kelas; JurnalPertemuan (komposisi dengan Kelas); DetailPresensi (komposisi dengan JurnalPertemuan, asosiasi dengan Siswa).

Dokumen skenario asli kelompok disimpan sebagai `K6_skenario_dokumen_sumber.md` (sumber untuk semua diagram).
