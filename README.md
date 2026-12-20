# Tugas Besar UML: Sistem Presensi & Jurnal Mengajar Kelas

**Kelompok 6** | Praktikum Analisis dan Desain Berorientasi Objek | Institut Teknologi Garut

Anggota:
- Muhammad Ihsan Ali (2406078)
- [isi nama dan NIM anggota lain]

## Struktur folder
```
Kelompok_6_UML_Presensi_Jurnal_Mengajar/
├── Deskripsi/    K6_deskripsi_v01.md, K6_skenario_dokumen_sumber.md
├── Usecase/      K6_usecase_v01
├── Skenario/     K6_skenario_<UseCase>_v01
├── Activity/     K6_activity_<UseCase>_v01
├── Sequence/     K6_sequence_<UseCase>_v01
├── Class/        K6_class_v01
├── Component/    K6_component_v01
├── Deployment/   K6_deployment_v01
├── Prototype/    K6_prototype_<Layar>_v01
└── README.md
```
Semua diagram tersedia dalam `.drawio` dan `.png` (nama sama). Buka `.drawio` dengan diagrams.net atau ekstensi Draw.io Integration di VS Code.

## Daftar berkas
| Use case | Nama pada berkas | Skenario | Activity | Sequence |
|---|---|---|---|---|
| UC-01 Login / Autentikasi | Login | ada (draf) | ada | ada |
| UC-02 Kelola Data Master Akademik | KelolaDataMaster | ada (draf) | ada | ada |
| UC-03 Buka Sesi Kelas & Isi Jurnal Mengajar | BukaSesiIsiJurnal | ada | ada | ada |
| UC-04 Lakukan Presensi Mandiri | PresensiMandiri | ada | ada | ada |
| UC-05 Kelola & Validasi Presensi Siswa | ValidasiPresensi | ada | ada | ada |
| UC-06 Lihat Rekapitulasi Presensi & Jurnal | Rekapitulasi | ada | ada | ada |

Skenario UC-01 dan UC-02 belum ada di dokumen sumber kelompok, jadi disusun sebagai **draf** dan perlu ditinjau anggota kelompok. Tambahan di luar dokumen sumber: E2 data sudah terdaftar (NIP/NIS ganda) dan A3 menambahkan siswa ke kelas (`Kelas.tambahSiswa`). Pesan kesalahan login mengikuti pola pesan pada skenario lain.

Prototype (wireframe): Login, DataMaster, JadwalMengajar, FormJurnal, PresensiSiswa, ValidasiPresensi, Rekapitulasi.

## Keputusan desain dan penyesuaian terhadap skenario
1. **Class Diagram:** ditambahkan asosiasi Guru mengampu Kelas (1 ke 1..*) dan Siswa terdaftar pada Kelas (0..* ke 0..*), karena dibutuhkan UC-03 dan UC-04. Nilai `statusKehadiran` ditulis lengkap (Belum Absen, Hadir, Menunggu Validasi, Izin, Sakit, Alpha) sesuai pemakaiannya di skenario.
2. **Component Diagram:** 3 komponen (Antarmuka Presensi, Pengelola Akademik, Pengelola Presensi) dan 2 interface (Layanan Akademik, Layanan Presensi). Nama komponen dan interface adalah keputusan desain.
3. **Deployment Diagram:** 3 node (Perangkat Pengguna, Server Aplikasi dengan execution environment, Server Basis Data). Node dan artifact basis data adalah contoh keputusan desain karena skenario tidak menetapkan penyimpanan. Nama node dan artifact juga keputusan desain.
4. **Sequence Diagram** memakai objek `:Sistem Presensi` sebagai penghubung antara aktor dan class entitas.
5. **Use Case Diagram:** semua aktor dihubungkan ke UC-01 (Login).

## Catatan pada dokumen skenario sumber
- Bagian 5 skenario memakai kata "kamu" dan ada tanda `!` nyasar di akhir file.
- Istilah status sesi belum seragam: "Aktif/Dibuka" (UC-03), `Status = Aktif` (UC-04), sedangkan atribut `statusSesi` hanya Dibuka/Selesai.
- UC-02 mengelola Jadwal dan Mata Pelajaran, tetapi tidak ada class Jadwal atau MataPelajaran (hanya atribut `mataPelajaran` pada Kelas).
- UC-06 melibatkan Guru dan Admin, tetapi hanya class Siswa yang punya method rekapitulasi (`lihatRekapPribadi()`).
