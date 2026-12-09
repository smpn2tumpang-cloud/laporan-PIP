# LaporPIP — SMP Negeri 2 Tumpang

Aplikasi web pelaporan mandiri **Aktivasi Rekening Simpanan Pelajar (SimPel)** dan **Pencairan Dana Program Indonesia Pintar (PIP)** untuk **SMP Negeri 2 Tumpang**, Kabupaten Malang. Aplikasi ini terintegrasi secara *real-time* dengan **Google Spreadsheet** sebagai basis data dan **Google Drive** sebagai penyimpanan berkas foto/dokumen melalui **Google Apps Script**.

---

## Fitur Utama

### 1. Beranda & Rekapitulasi Laporan
- **Ringkasan Statistik *Real-Time*:** Menampilkan jumlah *Total Masuk*, *Sudah Aktivasi*, *Sudah Pencairan*, *Terverifikasi*, dan *Menunggu Verifikasi* sesuai Tahun Anggaran dan Tahap aktif.
- **Unduhan Dokumen Pendukung:** Menyediakan tautan unduh **Surat Keterangan Aktivasi Rekening Tabungan SimPel** (`SuketPIP1.pdf`, `SuketPIP2.pdf`, `SuketPIP3.pdf`) khusus bagi siswa yang baru melakukan aktivasi rekening.
- **Pencarian, Filter & Paginasi:** Filter laporan berdasarkan *Kelas*, *Tahap*, *Status Verifikasi*, atau kata kunci nama/NISN/tahap.
- **Ekspor Data & Dokumen Resmi:**
  - **Export Excel/CSV** (UTF-8 BOM).
  - **Export PDF (.pdf) & Word (.doc)** lengkap dengan Kop Surat resmi **SMP Negeri 2 Tumpang** dan kolom tanda tangan Kepala Sekolah.

### 2. Formulir Pelaporan Semi-Otomatis
- **Pemisahan Kategori Pelaporan:** Membedakan daftar pencarian siswa kategori **Pencairan Dana (SK Pemberian)** dan **Aktivasi Rekening (SK Nominasi)** agar terhindar dari kesalahan input.
- **Tombol Khusus Siswa Aktivasi yang Langsung Cair:** Menyediakan tombol **Tampilkan Siswa Aktivasi** pada kolom pencarian kategori Pencairan Dana apabila terdapat siswa dari tahap Aktivasi yang langsung menerima pencairan tanpa tahap baru.
- **Pengisian Otomatis & Penguncian Kolom Database:** Identitas siswa (Nama, Kelas, Tahap, Tahun Anggaran, Nomor SK Penetapan, Pengusul, NISN, Jenis Kelamin, NIK, Nama Orang Tua, No. Rekening, dan Virtual Account) terisi otomatis dan dikunci (`readonly`/`disabled`) sesuai database sekolah. Pengguna cukup mengisi/memperbarui **No. HP/WA**, **Tanggal**, **Nominal** (khusus pencairan), **Upload Foto**, dan **Keterangan**.
- **Kompresi Foto Otomatis:** Foto dari kamera/galeri HP otomatis dikompresi di browser hingga `< 700 KB` sebelum diunggah ke Google Drive (mendukung PDF maks. 5 MB).
- **Upload Bukti Pencairan Opsional pada Aktivasi:** Kotak unggah *Bukti Pencairan* tetap tersedia secara opsional di formulir Aktivasi bagi siswa yang langsung mencairkan dana.

### 3. Statistik & Tracking Siswa Belum Lapor
- Menampilkan persentase progres pelaporan keseluruhan, jumlah siswa **Belum Aktivasi**, dan jumlah siswa **Belum Pencairan** berdasarkan Tahun Anggaran & Tahap yang diaktifkan Admin.
- **Progres Per Tahap Aktif** (dibedakan warna Cyan untuk *Aktivasi* dan Amber untuk *Pencairan*) serta **Ringkasan Per Kelas** yang dapat diklik untuk memfilter daftar.
- Dilengkapi tautan **WhatsApp** pada nomor HP siswa, tombol **Laporkan** cepat langsung ke formulir, serta tombol **Export CSV**.

### 4. Panduan Pelaporan Bergambar & Pop-up
- Menu **Panduan** terpisah yang menyajikan langkah demi langkah secara visual (beserta contoh foto Buku Tabungan, Struk ATM/Slip Penarikan, dan Mutasi Buku) untuk kategori **Aktivasi Rekening** dan **Pencairan Dana**.
- Muncul otomatis sebagai **pop-up** saat aplikasi dibuka (disertai opsi *Jangan tampilkan lagi*).

### 5. Panel Admin & Verifikasi
- Dilindungi dengan **PIN Admin**.
- **Pengaturan Tahun Anggaran & Tahap Aktif:** Admin dapat mengaktifkan Tahun Anggaran dan memilih satu atau beberapa **Tahap Aktif** (daftar tahap diambil otomatis dari sheet `Database_Siswa`).
- **Verifikasi Satuan & Massal:** Mengubah status laporan menjadi *Terverifikasi*, *Perlu Perbaikan* (dengan catatan untuk siswa agar dapat melakukan *Edit Laporan*), atau *Menunggu Verifikasi*.
- **Indikator Sinkronisasi:** Menampilkan status proses sinkronisasi dengan Spreadsheet secara jelas pada bilah atas dan banner aplikasi.

---

## Struktur Berkas Repositori

```text
├── index.html              # Aplikasi web frontend (HTML + Tailwind CSS + Vanilla JS)
├── Code.gs                 # Backend Google Apps Script (API Spreadsheet & Google Drive)
├── README.md               # Dokumentasi repositori
├── icon_pip.png            # Ikon aplikasi
├── hero-pip.webp           # Ilustrasi banner beranda
├── aktivasi-simpel.webp    # Ilustrasi kartu Aktivasi Rekening
├── pencairan-pip.webp      # Ilustrasi kartu Pencairan Dana
├── Buku-tabungan.webp      # Contoh gambar buku tabungan SimPel
├── Struk.webp              # Contoh gambar struk/slip penarikan
├── mutasi-buku.webp        # Contoh gambar mutasi buku tabungan
├── SuketPIP1.pdf           # Surat Keterangan Aktivasi Rekening (File 1)
├── SuketPIP2.pdf           # Surat Keterangan Aktivasi Rekening (File 2)
└── SuketPIP3.pdf           # Surat Keterangan Aktivasi Rekening (File 3)
```

---

## Cara Deployment

### 1. Backend (Google Apps Script)
1. Buka Google Spreadsheet database PIP sekolah, lalu pilih menu **Extensions > Apps Script**.
2. Salin seluruh isi file `Code.gs` ke editor Apps Script dan sesuaikan ID Spreadsheet, ID Folder Google Drive, serta PIN Admin bila diperlukan.
3. Klik **Deploy > New deployment** (atau **Manage deployments > New version** jika memperbarui), pilih tipe **Web app** dengan akses **Anyone**, lalu salin URL Web App yang dihasilkan.

### 2. Frontend (GitHub Pages)
1. Pastikan konstanta `GAS_URL` di dalam `index.html` sudah mengarah ke URL Web App Google Apps Script Anda.
2. Unggah `index.html` beserta seluruh aset gambar dan PDF pendukung ke repositori GitHub.
3. Aktifkan **Settings > Pages** dari branch `main` (root `/`) agar aplikasi dapat diakses secara publik.

---

## Kontak Pengelola PIP

- **Nama:** Fitri Yulianto
- **WhatsApp:** `085-755-900-175`
- **Email:** `antovia23@gmail.com`

---

&copy; 2026 **opit_espero** — SMP Negeri 2 Tumpang.
