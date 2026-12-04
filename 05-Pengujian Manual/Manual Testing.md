# MANUAL TESTING – MUTOH2000

## 1. Informasi Pengujian

| Parameter | Keterangan |
|---|---|
| Nama Sistem | MUTOH2000 |
| Website | https://mutoh2000.com/ |
| Jenis Sistem | Website Katalog Produk |
| Jenis Pengujian | Manual Testing |
| Metode | Black Box Testing |
| Environment | Production |
| Browser | Google Chrome |
| Operating System | Windows 10/11 |
| Tester | Artha Mauludani |
| Tanggal Pengujian | Diisi sesuai tanggal pelaksanaan |

## 2. Tujuan Pengujian

Pengujian manual dilakukan untuk memastikan bahwa fitur-fitur pada website MUTOH2000 berjalan sesuai dengan kebutuhan dan fungsi yang telah ditentukan.

Pengujian berfokus pada interaksi pengguna dengan website, mulai dari membuka halaman utama, mencari produk, memilih kategori, melakukan filter, melihat detail produk, hingga menggunakan fitur wishlist dan compare product.

## 3. Metode Pengujian

Metode yang digunakan adalah **Black Box Testing**.

Black Box Testing merupakan metode pengujian perangkat lunak yang berfokus pada fungsi sistem tanpa harus mengetahui struktur kode program di dalamnya.

Pengujian dilakukan dengan memberikan input kepada sistem, kemudian membandingkan hasil aktual dengan hasil yang diharapkan.

## 4. Ruang Lingkup Pengujian

| No. | Modul | Fitur yang Diuji |
|---|---|---|
| 1 | Homepage | Tampilan halaman utama |
| 2 | Navigation | Menu navigasi |
| 3 | Product Catalog | Daftar produk |
| 4 | Product Search | Pencarian produk |
| 5 | Product Search | Pencarian produk tidak ditemukan |
| 6 | Product Category | Pemilihan kategori |
| 7 | Filter | Filter harga |
| 8 | Sorting | Pengurutan produk |
| 9 | Product Catalog | Pagination |
| 10 | Product Detail | Detail informasi produk |
| 11 | Wishlist | Menambahkan produk favorit |
| 12 | Compare Product | Membandingkan produk |
| 13 | Contact | Tautan WhatsApp |
| 14 | Language | Pergantian bahasa |
| 15 | Filter | Validasi rentang harga |
| 16 | Navigation | Halaman tidak ditemukan |

## 5. Test Case Manual

### TC-001 – Pengujian Homepage

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-001 |
| Modul | Homepage |
| Tujuan | Memastikan halaman utama dapat ditampilkan |
| Langkah Pengujian | 1. Buka website MUTOH2000. 2. Tunggu halaman selesai dimuat. |
| Test Data | https://mutoh2000.com/ |
| Expected Result | Homepage tampil dengan banner, kategori, navigasi, dan informasi produk. |
| Actual Result | Belum dilakukan pengujian |
| Status | NOT RUN |

### TC-002 – Pengujian Navigation

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-002 |
| Modul | Navigation |
| Tujuan | Memastikan menu navigasi berfungsi |
| Langkah Pengujian | 1. Buka homepage. 2. Klik menu Produk. 3. Pilih kategori Brankas. |
| Test Data | Menu Produk dan Brankas |
| Expected Result | Sistem mengarahkan pengguna ke halaman kategori yang dipilih. |
| Actual Result | Belum dilakukan pengujian |
| Status | NOT RUN |

### TC-003 – Pengujian Product Catalog

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-003 |
| Modul | Product Catalog |
| Tujuan | Memastikan daftar produk ditampilkan |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Periksa daftar produk. 3. Periksa nama, gambar, dan harga produk. |
| Test Data | Halaman Shop |
| Expected Result | Daftar produk ditampilkan dengan informasi yang sesuai. |
| Actual Result | Belum dilakukan pengujian |
| Status | NOT RUN |

### TC-004 – Pengujian Product Search

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-004 |
| Modul | Product Search |
| Tujuan | Menguji fungsi pencarian produk |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Masukkan kata kunci Brankas. 3. Jalankan pencarian. |
| Test Data | Brankas |
| Expected Result | Sistem menampilkan produk yang relevan dengan kata kunci pencarian. |
| Actual Result | Belum dilakukan pengujian |
| Status | NOT RUN |

### TC-005 – Pengujian Search Data Tidak Ditemukan

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-005 |
| Modul | Product Search |
| Tujuan | Menguji pencarian dengan kata kunci yang tidak tersedia |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Masukkan kata kunci XYZTEST999. 3. Jalankan pencarian. |
| Test Data | XYZTEST999 |
| Expected Result | Sistem menampilkan informasi produk tidak ditemukan atau hasil kosong tanpa error. |
| Actual Result | Belum dilakukan pengujian |
| Status | NOT RUN |

### TC-006 – Pengujian Product Category

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-006 |
| Modul | Product Category |
| Tujuan | Memastikan pemilihan kategori berfungsi |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Pilih kategori Brankas. 3. Periksa produk yang ditampilkan. |
| Test Data | Kategori Brankas |
| Expected Result | Sistem menampilkan produk sesuai kategori yang dipilih. |
| Actual Result | Belum dilakukan pengujian |
| Status | NOT RUN |

### TC-007 – Pengujian Price Filter

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-007 |
| Modul | Filter Harga |
| Tujuan | Memastikan filter harga berfungsi |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Masukkan harga minimum Rp500.000. 3. Masukkan harga maksimum Rp1.000.000. 4. Klik Saring. |
| Test Data | Minimum: 500000, Maksimum: 1000000 |
| Expected Result | Produk yang ditampilkan sesuai dengan rentang harga yang ditentukan. |
| Actual Result | Belum dilakukan pengujian |
| Status | NOT RUN |

### TC-008 – Pengujian Product Sorting

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-008 |
| Modul | Filter & Sorting |
| Tujuan | Memastikan pengurutan produk berfungsi |
| Langkah Pengujian | 1. B
