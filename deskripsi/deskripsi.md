# Deskripsi Use Case — Sistem Manajemen Car Wash
**Studi Kasus:** CleanDrive Car Wash

---

## 1. Deskripsi Umum

Use Case Diagram **Sistem Manajemen Car Wash (CleanDrive Car Wash)** menggambarkan interaksi fungsional antara tiga aktor utama—**Pelanggan**, **Kasir / Admin**, dan **Pemilik Usaha (Owner)**—dengan **12 use case** yang dirancang untuk mendigitalisasi operasional pencucian kendaraan.

Perancangan ini memisahkan akses publik dan akses internal:
- **Pelanggan** dapat langsung mendaftar/booking antrean serta memantau progres pengerjaan kendaraan menggunakan kode nota atau nomor antrean tanpa perlu login.
- **Kasir / Admin** mengelola data paket layanan, data member, pencatatan transaksi dan pembayaran, serta pembaruan tahapan status cucian.
- **Pemilik Usaha (Owner)** memantau rekapitulasi transaksi dan omzet usaha serta mengekspor laporan keuangan secara berkala.

### Relasi Antar Use Case
- **`<<include>>` (Wajib dijalankan):**
  - `Catat Transaksi & Pembayaran`, `Kelola Paket Layanan`, `Kelola Data Member`, `Update Status Cucian`, dan `Lihat Laporan Omzet` wajib melalui **`Login`**.
  - **`Login`** wajib menjalankan **`Validasi Data`** untuk memverifikasi kredensial dan hak akses peran.
- **`<<extend>>` (Opsional / Kondisi tertentu):**
  - **`Terapkan Diskon / Promo`** dan **`Cetak Nota`** memperluas `Catat Transaksi & Pembayaran`.
  - **`Ekspor Laporan`** memperluas `Lihat Laporan Omzet`.

---

## 2. Identifikasi Aktor

| Aktor | Kategori | Peran & Tanggung Jawab Utama |
| :--- | :--- | :--- |
| **Pelanggan** | Aktor Utama | Melakukan registrasi atau *booking* antrean kendaraan serta memantau status pengerjaan cucian secara mandiri melalui kode nota/nomor antrean. |
| **Kasir / Admin** | Aktor Utama | Mengelola paket layanan dan data member, membantu registrasi antrean *walk-in*, mencatat transaksi pembayaran (termasuk diskon/promo dan cetak nota), serta memperbarui status cucian. |
| **Pemilik Usaha (Owner)** | Aktor Utama | Memantau rekapitulasi transaksi, jumlah kendaraan, dan laporan omzet usaha serta mengekspor laporan keuangan. |

---

## 3. Pemetaan Use Case dan Relasi

| Kode | Nama Use Case | Aktor | Relasi UML |
| :--- | :--- | :--- | :--- |
| **UC-01** | Login | Kasir / Admin, Owner | `<<include>>` UC-02; di-`<<include>>` oleh UC-05, UC-08, UC-09, UC-10, UC-11 |
| **UC-02** | Validasi Data | Sistem (via Login) | Di-`<<include>>` oleh UC-01 |
| **UC-03** | Registrasi / Booking Antrean | Pelanggan, Kasir / Admin | — |
| **UC-04** | Pantau Status Cucian | Pelanggan | — |
| **UC-05** | Catat Transaksi & Pembayaran | Kasir / Admin | `<<include>>` UC-01; diperluas (`<<extend>>`) oleh UC-06 & UC-07 |
| **UC-06** | Terapkan Diskon / Promo | Kasir / Admin | `<<extend>>` ke UC-05 |
| **UC-07** | Cetak Nota | Kasir / Admin | `<<extend>>` ke UC-05 |
| **UC-08** | Kelola Paket Layanan | Kasir / Admin | `<<include>>` UC-01 |
| **UC-09** | Kelola Data Member | Kasir / Admin | `<<include>>` UC-01 |
| **UC-10** | Update Status Cucian | Kasir / Admin | `<<include>>` UC-01 |
| **UC-11** | Lihat Laporan Omzet | Owner | `<<include>>` UC-01; diperluas (`<<extend>>`) oleh UC-12 |
| **UC-12** | Ekspor Laporan | Owner | `<<extend>>` ke UC-11 |

---

## 4. Deskripsi Detail Masing-Masing Use Case

### UC-01: Login
- **Aktor:** Kasir / Admin, Pemilik Usaha (Owner)
- **Relasi:** `<<include>>` UC-02 (Validasi Data); di-`<<include>>` oleh UC-05, UC-08, UC-09, UC-10, UC-11
- **Prakondisi:** Pengguna telah memiliki akun terdaftar sesuai perannya.
- **Deskripsi:** Pengguna internal memasukkan *username* dan *password* untuk masuk ke dalam sistem. Setelah terverifikasi, sistem mengarahkan pengguna ke halaman *dashboard* sesuai hak akses masing-masing.
- **Pascakondisi:** Sesi pengguna aktif dan fitur internal sesuai peran dapat diakses.

### UC-02: Validasi Data
- **Aktor:** Sistem (dipanggil oleh UC-01)
- **Relasi:** Di-`<<include>>` oleh UC-01 (Login)
- **Prakondisi:** Pengguna telah mengirimkan kredensial login.
- **Deskripsi:** Sistem memeriksa kecocokan *username* dan *password*, status aktif akun, serta hak akses peran terhadap basis data. Jika tidak valid, sistem menolak akses dan menampilkan pesan kesalahan.
- **Pascakondisi:** Status autentikasi valid/tidak valid dikembalikan ke proses login.

### UC-03: Registrasi / Booking Antrean
- **Aktor:** Pelanggan, Kasir / Admin
- **Relasi:** —
- **Prakondisi:** Data paket layanan dan kategori ukuran kendaraan tersedia di sistem.
- **Deskripsi:** Pelanggan melakukan *booking* mandiri atau dibantu Kasir di lokasi dengan menginput nama pelanggan, plat nomor, ukuran kendaraan (*Small*, *Medium*, *Large*), dan paket layanan. Sistem menerbitkan nomor antrean harian (contoh: `A-001`) serta kode nota unik (contoh: `CW-20261214-001`).
- **Pascakondisi:** Data antrean tersimpan dengan status awal `Menunggu Antrean`.

### UC-04: Pantau Status Cucian
- **Aktor:** Pelanggan
- **Relasi:** —
- **Prakondisi:** Pelanggan memiliki kode nota atau nomor antrean yang valid.
- **Deskripsi:** Pelanggan memasukkan kode nota atau nomor antrean pada halaman pelacakan tanpa perlu login untuk mengetahui posisi dan tahapan pengerjaan kendaraannya secara *real-time*.
- **Pascakondisi:** Informasi progres cucian dan rincian singkat kendaraan ditampilkan kepada pelanggan.

### UC-05: Catat Transaksi & Pembayaran
- **Aktor:** Kasir / Admin
- **Relasi:** `<<include>>` UC-01 (Login); diperluas (`<<extend>>`) oleh UC-06 dan UC-07
- **Prakondisi:** Kasir telah login dan kendaraan sudah terdaftar pada daftar antrean (UC-03).
- **Deskripsi:** Kasir memilih data antrean untuk memproses pembayaran. Sistem menghitung subtotal otomatis berdasarkan paket dan ukuran kendaraan, menerima pilihan metode pembayaran (tunai/non-tunai), dan mengonfirmasi pelunasan.
- **Pascakondisi:** Transaksi tersimpan dengan status `Lunas` dan otomatis terakumulasi ke laporan omzet.

### UC-06: Terapkan Diskon / Promo
- **Aktor:** Kasir / Admin
- **Relasi:** `<<extend>>` UC-05 (Catat Transaksi & Pembayaran)
- **Prakondisi:** Transaksi sedang diproses pada UC-05 dan pelanggan berstatus member aktif atau menggunakan promo yang berlaku.
- **Deskripsi:** Layanan opsional untuk memberikan potongan harga (misalnya diskon member 10% atau kode promo aktif). Sistem memvalidasi ketentuan maksimal satu promo per transaksi dan menghitung ulang total tagihan akhir.
- **Pascakondisi:** Total pembayaran berkurang sesuai nominal atau persentase diskon yang diterapkan.

### UC-07: Cetak Nota
- **Aktor:** Kasir / Admin
- **Relasi:** `<<extend>>` UC-05 (Catat Transaksi & Pembayaran)
- **Prakondisi:** Transaksi pembayaran pada UC-05 telah terkonfirmasi lunas.
- **Deskripsi:** Layanan opsional untuk mencetak struk fisik atau menerbitkan bukti bayar digital yang memuat kode nota, nomor antrean, plat nomor, rincian paket, diskon (jika ada), total bayar, dan waktu transaksi.
- **Pascakondisi:** Pelanggan menerima nota resmi sebagai bukti transaksi dan acuan pelacakan status.

### UC-08: Kelola Paket Layanan
- **Aktor:** Kasir / Admin
- **Relasi:** `<<include>>` UC-01 (Login)
- **Prakondisi:** Kasir / Admin telah login ke sistem.
- **Deskripsi:** Mengelola master data paket cuci (*Cuci Eksterior*, *Cuci Komplit*, *Cuci + Wax*, *Detailing Ringan*), tarif per ukuran kendaraan, serta estimasi durasi pengerjaan (tambah, ubah, atau nonaktifkan paket).
- **Pascakondisi:** Perubahan daftar paket dan tarif tersimpan di basis data dan langsung berlaku untuk transaksi berikutnya.

### UC-09: Kelola Data Member
- **Aktor:** Kasir / Admin
- **Relasi:** `<<include>>` UC-01 (Login)
- **Prakondisi:** Kasir / Admin telah login ke sistem.
- **Deskripsi:** Mendaftarkan pelanggan baru ke program keanggotaan (*member*), memperbarui data kontak dan plat nomor kendaraan, serta mengelola masa aktif status member sebagai dasar pemberian diskon.
- **Pascakondisi:** Data keanggotaan pelanggan tersimpan dan dapat digunakan saat verifikasi diskon transaksi.

### UC-10: Update Status Cucian
- **Aktor:** Kasir / Admin
- **Relasi:** `<<include>>` UC-01 (Login)
- **Prakondisi:** Kasir / Admin telah login dan data antrean kendaraan tersedia di sistem.
- **Deskripsi:** Memperbarui tahapan pengerjaan kendaraan secara berurutan: `Menunggu Antrean` → `Proses Pencucian` → `Pengeringan & Finishing` → `Selesai` → `Sudah Diambil`.
- **Pascakondisi:** Status terbaru tersimpan beserta waktu pembaruannya dan langsung terlihat oleh pelanggan.

### UC-11: Lihat Laporan Omzet
- **Aktor:** Pemilik Usaha (Owner)
- **Relasi:** `<<include>>` UC-01 (Login); diperluas (`<<extend>>`) oleh UC-12
- **Prakondisi:** Pemilik Usaha telah login dan terdapat data transaksi tercatat.
- **Deskripsi:** Menampilkan ringkasan kinerja usaha berdasarkan filter rentang tanggal (harian, mingguan, atau bulanan), meliputi total kendaraan masuk, paket terlaris, total diskon, dan pendapatan bersih.
- **Pascakondisi:** Laporan omzet ditampilkan sesuai periode yang dipilih.

### UC-12: Ekspor Laporan
- **Aktor:** Pemilik Usaha (Owner)
- **Relasi:** `<<extend>>` UC-11 (Lihat Laporan Omzet)
- **Prakondisi:** Laporan omzet pada UC-11 telah ditampilkan sesuai filter periode.
- **Deskripsi:** Layanan opsional untuk mengunduh atau mencetak hasil rekapitulasi laporan omzet ke format dokumen (PDF atau Excel) untuk keperluan arsip dan evaluasi keuangan.
- **Pascakondisi:** File laporan berhasil diunduh atau dicetak oleh Pemilik Usaha.