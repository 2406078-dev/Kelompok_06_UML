# Dokumen Analisis dan Desain Berorientasi Objek (ADBO)
## Sistem Presensi & Jurnal Mengajar Kelas

---

### 1. Deskripsi Umum Sistem
**Sistem Presensi & Jurnal Mengajar Kelas** adalah aplikasi yang dirancang untuk mendigitalisasi proses pencatatan kehadiran siswa/mahasiswa serta pendokumentasian materi perkuliahan/pembelajaran pada setiap sesi pertemuan. Sistem ini memastikan validasi kehadiran berjalan akurat dan memudahkan pihak akademik dalam memantau ketercapaian silabus mengajar.

---

### 2. Identifikasi Aktor (3 Aktor)
1. **Admin Akademik:** Bertanggung jawab mengelola data master sistem (akun pengguna, mata pelajaran/mata kuliah, kelas, dan jadwal mengajar).
2. **Guru / Dosen:** Bertanggung jawab membuka sesi pertemuan kelas, mengisi jurnal mengajar (materi & catatan), memvalidasi/mengubah status presensi siswa, serta melihat rekapitulasi kelas.
3. **Siswa / Mahasiswa:** Bertanggung jawab melakukan presensi mandiri saat sesi kelas dibuka oleh pengajar dan memantau riwayat persentase kehadiran pribadi.

---

### 3. Daftar Use Case
| Kode UC | Nama Use Case | Aktor Utama | Deskripsi Singkat |
| :--- | :--- | :--- | :--- |
| **UC-01** | Login / Autentikasi | Semua Aktor | Proses masuk ke sistem sesuai hak akses masing-masing. |
| **UC-02** | Kelola Data Master Akademik | Admin Akademik | Mengelola data Guru, Siswa, Kelas, dan Jadwal Pertemuan. |
| **UC-03** | Buka Sesi Kelas & Isi Jurnal Mengajar | Guru / Dosen | Membuka sesi presensi kelas pada jadwal aktif dan mencatat materi ajar. |
| **UC-04** | Lakukan Presensi Mandiri | Siswa / Mahasiswa | Melakukan pencatatan kehadiran pada sesi kelas yang sedang dibuka. |
| **UC-05** | Kelola & Validasi Presensi Siswa | Guru / Dosen | Mengubah status kehadiran siswa secara manual (misal: Izin, Sakit, atau koreksi Alpha). |
| **UC-06** | Lihat Rekapitulasi Presensi & Jurnal | Guru, Siswa, Admin | Melihat laporan riwayat jurnal mengajar dan persentase kehadiran. |

---

### 4. Skenario Lengkap Use Case (Use Case Specification)

#### A. UC-03: Buka Sesi Kelas & Isi Jurnal Mengajar
* **Aktor Utama:** Guru / Dosen
* **Pre-condition:** Guru telah login ke sistem dan memiliki jadwal mengajar pada hari tersebut.
* **Post-condition:** Objek `JurnalPertemuan` terbentuk dengan status `Dibuka`, sehingga siswa dapat melakukan presensi mandiri.

**Alur Utama (Main Flow):**
1. Guru memilih menu **"Jadwal Mengajar Hari Ini"**.
2. Sistem menampilkan daftar kelas yang diampu guru pada hari tersebut.
3. Guru memilih salah satu kelas dan menekan tombol **"Buka Sesi & Isi Jurnal"**.
4. Sistem menampilkan formulir jurnal mengajar (Pertemuan ke-$n$, Topik/Materi Ajar, Metode Pembelajaran, Catatan Tambahan, dan Batas Waktu Presensi Mandiri).
5. Guru mengisi seluruh data jurnal yang diperlukan dan menekan tombol **"Simpan & Buka Presensi"**.
6. Sistem memvalidasi kelengkapan form, menyimpan data `JurnalPertemuan`, dan mengubah status sesi menjadi `Aktif/Dibuka`.
7. Sistem menampilkan kode/token presensi (opsional) dan daftar siswa di kelas tersebut dengan status awal *Belum Absen*.

**Alur Alternatif (Alternative Flow):**
* **A1 - Mengedit Jurnal Sebelum Sesi Ditutup:**
  1. Pada langkah ke-7, jika terdapat kesalahan penulisan materi, guru menekan tombol **"Edit Jurnal"**.
  2. Guru memperbarui teks materi dan menekan **"Simpan Perubahan"**.
  3. Sistem memperbarui data `JurnalPertemuan`.

**Alur Pengecualian (Exception Flow):**
* **E1 - Formulir Jurnal Tidak Lengkap:**
  1. Pada langkah ke-6, jika kolom Topik/Materi Ajar kosong, sistem menolak penyimpanan.
  2. Sistem menampilkan pesan peringatan: *"Topik materi ajar wajib diisi sebelum membuka sesi kelas."*
  3. Kembali ke langkah ke-4.

---

#### B. UC-04: Lakukan Presensi Mandiri
* **Aktor Utama:** Siswa / Mahasiswa
* **Pre-condition:** Siswa telah login, terdaftar pada kelas terkait, dan sesi kelas telah dibuka oleh Guru (`Status = Aktif`).
* **Post-condition:** Status kehadiran siswa tercatat sebagai `Hadir` beserta stempel waktu (*timestamp*).

**Alur Utama (Main Flow):**
1. Siswa membuka halaman utama (*Dashboard*) setelah login.
2. Sistem menampilkan notifikasi/daftar kelas yang sedang membuka sesi presensi saat ini.
3. Siswa memilih kelas yang sesuai dan menekan tombol **"Isi Presensi"**.
4. Sistem menampilkan detail pertemuan (Nama Guru, Mata Pelajaran, dan Topik Hari Ini) serta tombol konfirmasi kehadiran.
5. Siswa menekan tombol **"Konfirmasi Hadir"**.
6. Sistem memvalidasi waktu presensi terhadap batas waktu sesi, mencatat `DetailPresensi` dengan status `Hadir`, dan menyimpan waktu presensi.
7. Sistem menampilkan pesan sukses: *"Presensi berhasil dicatat pada pukul HH:MM"*.

**Alur Alternatif (Alternative Flow):**
* **A1 - Pengajuan Izin / Sakit Mandiri:**
  1. Pada langkah ke-5, siswa memilih opsi **"Izin / Sakit"** alih-alih Hadir.
  2. Sistem meminta siswa mengisi keterangan singkat atau mengunggah bukti surat.
  3. Siswa menekan **"Kirim Pengajuan"**.
  4. Sistem mencatat status sebagai `Menunggu Validasi` hingga diperiksa oleh Guru pada UC-05.

**Alur Pengecualian (Exception Flow):**
* **E1 - Waktu Presensi Mandiri Telah Habis:**
  1. Pada langkah ke-6, sistem mendeteksi waktu saat ini melewati batas waktu yang ditentukan Guru.
  2. Sistem menolak presensi mandiri dan menampilkan pesan: *"Waktu presensi mandiri telah berakhir. Silakan hubungi Guru/Dosen untuk presensi manual."*
* **E2 - Sesi Kelas Belum Dibuka:**
  1. Pada langkah ke-2, jika Guru belum membuka sesi kelas, tombol presensi dalam keadaan nonaktif (*disabled*) dengan keterangan *"Menunggu Guru membuka kelas"*.

---

#### C. UC-05: Kelola & Validasi Presensi Siswa
* **Aktor Utama:** Guru / Dosen
* **Pre-condition:** Sesi kelas telah dibuka dan data presensi siswa telah tersedia.
* **Post-condition:** Status kehadiran seluruh siswa tervalidasi dan sesi pertemuan ditutup (`Status = Selesai`).

**Alur Utama (Main Flow):**
1. Guru membuka halaman detail sesi kelas yang sedang berlangsung.
2. Sistem menampilkan daftar seluruh siswa di kelas tersebut beserta status kehadiran terkini (`Hadir`, `Menunggu Validasi`, atau `Belum Absen`).
3. Guru memeriksa daftar siswa yang berstatus `Belum Absen` atau `Menunggu Validasi`.
4. Guru mengubah status siswa secara manual melalui *dropdown* menjadi `Hadir`, `Izin`, `Sakit`, atau `Alpha`.
5. Setelah semua status siswa sesuai, Guru menekan tombol **"Tutup Sesi & Finalisasi Presensi"**.
6. Sistem mengubah status seluruh siswa yang masih `Belum Absen` menjadi `Alpha` secara otomatis, mengunci data presensi, dan mengubah status `JurnalPertemuan` menjadi `Selesai`.
7. Sistem menampilkan ringkasan kehadiran pertemuan tersebut (Jumlah Hadir, Izin, Sakit, Alpha).

---

#### D. UC-06: Lihat Rekapitulasi Presensi & Jurnal
* **Aktor Utama:** Guru / Dosen, Siswa / Mahasiswa, Admin Akademik
* **Pre-condition:** Terdapat minimal satu sesi pertemuan yang berstatus `Selesai`.
* **Post-condition:** Sistem menampilkan laporan statistik kehadiran dan riwayat jurnal.

**Alur Utama (Main Flow):**
1. Aktor memilih menu **"Laporan & Rekapitulasi"**.
2. Aktor memilih filter Tahun Ajaran/Semester dan Kelas yang diinginkan.
3. Sistem menghitung persentase kehadiran dengan rumus:
   $$\text{Persentase Kehadiran} = \left( \frac{\text{Total Hadir}}{\text{Total Pertemuan Terlaksana}} \right) \times 100\%$$
4. Sistem menampilkan tabel rekapitulasi presensi dan daftar riwayat jurnal mengajar yang telah dilaksanakan.
5. (Opsional) Aktor menekan tombol **"Unduh Laporan (PDF/Excel)"** untuk menyimpan salinan dokumen.

---

### 5. Rancangan Kandidat Class (Untuk Class Diagram)
Berikut adalah struktur dasar entitas berorientasi objek yang dapat langsung kamu gambar ke dalam **Class Diagram**:

1. **`Pengguna` (Abstract / Parent Class)**
   * *Atribut:* `idPengguna`, `username`, `password`, `namaLengkap`, `email`
   * *Method:* `login()`, `logout()`, `ubahProfil()`
2. **`Admin` (Inherit dari `Pengguna`)**
   * *Atribut:* `idAdmin`, `bagian`
   * *Method:* `kelolaUser()`, `kelolaKelas()`, `aturJadwal()`
3. **`Guru` (Inherit dari `Pengguna`)**
   * *Atribut:* `nip`, `bidangStudi`
   * *Method:* `bukaSesiKelas()`, `isiJurnal()`, `validasiPresensi()`, `tutupSesiKelas()`
4. **`Siswa` (Inherit dari `Pengguna`)**
   * *Atribut:* `nis`, `angkatan`, `statusAktif`
   * *Method:* `lakukanPresensi()`, `ajukanIzin()`, `lihatRekapPribadi()`
5. **`Kelas`**
   * *Atribut:* `idKelas`, `namaKelas`, `mataPelajaran`, `semester`
   * *Method:* `tambahSiswa()`, `hitungRataRataKehadiran()`
6. **`JurnalPertemuan` (Composition dengan `Kelas`)**
   * *Atribut:* `idJurnal`, `pertemuanKe`, `tanggal`, `materiAjar`, `catatan`, `batasWaktuAbsen`, `statusSesi` (`Dibuka` / `Selesai`)
   * *Method:* `updateMateri()`, `tutupSesi()`
7. **`DetailPresensi` (Composition dengan `JurnalPertemuan`, Association dengan `Siswa`)**
   * *Atribut:* `idPresensi`, `waktuCatat`, `statusKehadiran` (`Hadir`, `Izin`, `Sakit`, `Alpha`), `keterangan`
   * *Method:* `ubahStatus()`!