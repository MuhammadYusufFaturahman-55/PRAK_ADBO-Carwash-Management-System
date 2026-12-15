# Analisis dan Perancangan Sistem Manajemen Car Wash
### Studi Kasus: CleanDrive Car Wash

Repositori ini berisi dokumentasi lengkap analisis dan perancangan sistem informasi berorientasi objek untuk **Sistem Manajemen Car Wash (CleanDrive Car Wash)** pada mata kuliah **Praktikum Analisis & Desain Berorientasi Objek (ADBO)**.

---

## 👥 Identitas Kelompok

**Kelompok 8** — Teknik Informatika, Institut Teknologi Garut

| No | NIM | Nama Anggota |
| :-: | :-: | :--- |
| 1 | 2406002 | Muhammad Yusuf Faturahman |
| 2 | 2406005 | Siti Maulida Rahayu |
| 3 | 2406018 | Hilma Putri Andriyani Lestari |
| 4 | 2406033 | Cecep Faisal Ahmad |

---

## 📌 Deskripsi Proyek & Latar Belakang

**CleanDrive Car Wash** adalah unit usaha jasa pencucian dan perawatan kendaraan roda empat yang beroperasi setiap hari pukul 08.00–20.00 dengan kapasitas 4 jalur pencucian aktif. Volume kendaraan rata-rata mencapai 35–50 unit per hari pada hari kerja dan meningkat hingga 70–85 unit per hari saat akhir pekan atau musim hujan.

Hingga saat ini, operasional pencatatan antrean, pengelolaan data member, perhitungan transaksi, pembaruan progres cucian, hingga rekapitulasi omzet masih dilakukan secara manual menggunakan buku catatan dan nota kertas rangkap. Perancangan sistem ini bertujuan menghasilkan model sistem informasi yang terstruktur untuk menyelesaikan kendala operasional tersebut.

### Permasalahan Sistem Berjalan
- **Antrean tidak terstruktur:** Pencatatan pelanggan *walk-in* dan pemesanan jadwal (*booking*) tercampur sehingga rawan salah urutan saat jam sibuk.
- **Minimnya transparansi progres cucian:** Pelanggan tidak dapat memantau status kendaraannya secara mandiri (*menunggu, dicuci, dikeringkan, atau selesai*).
- **Pengelolaan member dan promo rawan keliru:** Pengecekan keanggotaan dan perhitungan potongan harga manual sering memicu selisih kas harian.
- **Arsip transaksi mudah hilang:** Nota fisik rentan rusak atau terselip sehingga menyulitkan penelusuran riwayat transaksi.
- **Pelaporan keuangan lambat:** Pemilik usaha (*Owner*) harus menunggu rekap manual dari kasir dan belum memiliki laporan siap ekspor untuk evaluasi berkala.

---

## 👤 Identifikasi Aktor

| Aktor | Peran & Tanggung Jawab |
| :--- | :--- |
| **Pelanggan** | Melakukan registrasi atau *booking* antrean kendaraan serta memantau status pengerjaan cucian secara mandiri melalui kode nota/nomor antrean tanpa perlu login. |
| **Kasir / Admin** | Mengelola paket layanan dan data member, membantu registrasi antrean *walk-in*, mencatat transaksi dan pembayaran (termasuk penerapan promo dan cetak nota), serta memperbarui status cucian. |
| **Pemilik Usaha (Owner)** | Memantau rekapitulasi transaksi, jumlah kendaraan, paket terlaris, dan laporan omzet usaha serta mengekspor laporan keuangan secara berkala. |

---

## ⚙️ Kebutuhan Fungsional & Pemetaan Use Case

Sistem dirancang dengan **12 kebutuhan fungsional** yang dipetakan secara sinkron ke dalam **12 Use Case**:

| Kode | Nama Use Case | Aktor | Relasi UML |
| :-: | :--- | :--- | :--- |
| **UC-01** | Login | Kasir / Admin, Owner | `«include»` UC-02 |
| **UC-02** | Validasi Data | Sistem (via Login) | Di-`«include»` oleh UC-01 |
| **UC-03** | Registrasi / Booking Antrean | Pelanggan, Kasir / Admin | — |
| **UC-04** | Pantau Status Cucian | Pelanggan | — |
| **UC-05** | Catat Transaksi & Pembayaran | Kasir / Admin | `«include»` UC-01; diperluas UC-06 & UC-07 |
| **UC-06** | Terapkan Diskon / Promo | Kasir / Admin | `«extend»` ke UC-05 |
| **UC-07** | Cetak Nota | Kasir / Admin | `«extend»` ke UC-05 |
| **UC-08** | Kelola Paket Layanan | Kasir / Admin | `«include»` UC-01 |
| **UC-09** | Kelola Data Member | Kasir / Admin | `«include»` UC-01 |
| **UC-10** | Update Status Cucian | Kasir / Admin | `«include»` UC-01 |
| **UC-11** | Lihat Laporan Omzet | Owner | `«include»` UC-01; diperluas UC-12 |
| **UC-12** | Ekspor Laporan | Owner | `«extend»` ke UC-11 |

---

## 📋 Data Acuan Layanan & Aturan Bisnis

### Daftar Paket Layanan dan Tarif
| Nama Paket | Cakupan Layanan | Small (City Car) | Medium (MPV/Sedan) | Large (SUV/Double Cabin) | Estimasi Durasi |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Cuci Eksterior** | Bilas, cuci bodi salju, semir ban, pengeringan | Rp35.000 | Rp40.000 | Rp50.000 | 30 menit |
| **Cuci Komplit** | Cuci eksterior + vakum interior & lap dasbor | Rp50.000 | Rp60.000 | Rp75.000 | 45 menit |
| **Cuci + Wax** | Cuci komplit + pelapisan *liquid wax* pelindung cat | Rp75.000 | Rp90.000 | Rp110.000 | 60 menit |
| **Detailing Ringan** | Cuci komplit + pembersihan jamur kaca & ruang mesin | Rp150.000 | Rp180.000 | Rp220.000 | 90 menit |

### Aturan Operasional Utama
1. **Penomoran Antrean & Nota:** Nomor antrean direset setiap hari (contoh: `A-001`) dan dipasangkan dengan kode nota unik (`CW-YYYYMMDD-001`).
2. **Alur Status Cucian:** `Menunggu Antrean` → `Proses Pencucian` → `Pengeringan & Finishing` → `Selesai` → `Sudah Diambil`.
3. **Ketentuan Member & Promo:** Pelanggan member aktif mendapatkan diskon 10%; hanya berlaku satu jenis diskon/promo per transaksi.
4. **Ketentuan Pembayaran:** Pelunasan dapat dilakukan setelah registrasi atau saat kendaraan berstatus `Selesai` sebelum diserahkan kepada pelanggan.

---

## 📂 Ruang Lingkup & Artefak Dokumentasi

- [x] Studi Kasus & Analisis Kebutuhan Sistem
- [x] Use Case Diagram (Draw.io & PlantUML)
- [x] Deskripsi Use Case (`deskripsi_usecase.md`)
- [ ] Skenario Use Case
- [ ] Activity Diagram
- [ ] Sequence Diagram
- [ ] Class Diagram
- [ ] Mockup Antarmuka

---

## 🛠️ Tools yang Digunakan

- **Draw.io (diagrams.net)** — Pemodelan diagram UML visual
- **Visual Studio Code** — Penyusunan dokumentasi Markdown dan kode diagram
- **Git & GitHub** — Manajemen versi dan penyimpanan repositori proyek
