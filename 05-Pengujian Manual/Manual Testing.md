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
| Browser target | Google Chrome |
| Operating System | Windows 10/11 |
| Tester | Artha Mauludani |
| Tanggal Pengujian | 4 Desember 2026 |

## 2. Tujuan Pengujian

Pengujian manual dilakukan untuk memastikan fitur-fitur pada website MUTOH2000 berjalan sesuai dengan fungsi yang diharapkan.

Pengujian berfokus pada halaman utama, navigasi, katalog produk, pencarian, kategori, filter, detail produk, wishlist, dan fitur perbandingan produk.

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

## 5. Hasil Test Case Manual

### TC-001 – Pengujian Homepage

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-001 |
| Modul | Homepage |
| Tujuan | Memastikan halaman utama dapat ditampilkan |
| Langkah Pengujian | 1. Buka website MUTOH2000. 2. Tunggu halaman selesai dimuat. |
| Test Data | https://mutoh2000.com/ |
| Expected Result | Homepage tampil dengan banner, kategori, navigasi, dan informasi produk. |
| Actual Result | Halaman utama berhasil diakses. Navigasi, kategori produk, promosi, dan informasi kontak dapat ditemukan. |
| Status | PASS (pemeriksaan akses halaman) |

### TC-002 – Pengujian Navigation

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-002 |
| Modul | Navigation |
| Tujuan | Memastikan menu navigasi berfungsi |
| Langkah Pengujian | 1. Buka homepage. 2. Akses menu Shop. 3. Periksa halaman tujuan. |
| Test Data | Menu Shop |
| Expected Result | Sistem mengarahkan pengguna ke halaman katalog produk. |
| Actual Result | Tautan Shop berhasil membuka halaman katalog produk pada URL /shop/. |
| Status | PASS (pemeriksaan navigasi) |

### TC-003 – Pengujian Product Catalog

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-003 |
| Modul | Product Catalog |
| Tujuan | Memastikan daftar produk ditampilkan |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Periksa daftar produk. 3. Periksa nama, gambar, dan harga produk. |
| Test Data | Halaman Shop |
| Expected Result | Daftar produk ditampilkan dengan informasi yang sesuai. |
| Actual Result | Katalog menampilkan nama produk, gambar, harga, informasi stok, dan pagination. Halaman pertama menunjukkan produk 1–12 dari 155 hasil. |
| Status | PASS (pemeriksaan katalog) |

### TC-004 – Pengujian Product Search

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-004 |
| Modul | Product Search |
| Tujuan | Menguji fungsi pencarian produk |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Masukkan kata kunci Brankas. 3. Jalankan pencarian. |
| Test Data | Brankas |
| Expected Result | Sistem menampilkan produk yang relevan dengan kata kunci pencarian. |
| Actual Result | Belum dilakukan pengujian interaktif. |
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
| Actual Result | Belum dilakukan pengujian interaktif. |
| Status | NOT RUN |

### TC-006 – Pengujian Product Category

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-006 |
| Modul | Product Category |
| Tujuan | Memastikan pemilihan kategori berfungsi |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Akses kategori Brankas. 3. Periksa produk yang ditampilkan. |
| Test Data | Kategori Brankas |
| Expected Result | Sistem menampilkan produk sesuai kategori yang dipilih. |
| Actual Result | Halaman kategori Brankas berhasil diakses. Judul kategori dan produk brankas ditampilkan, termasuk subkategori yang tersedia. |
| Status | PASS (pemeriksaan halaman kategori) |

### TC-007 – Pengujian Price Filter

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-007 |
| Modul | Filter Harga |
| Tujuan | Memastikan filter harga berfungsi |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Masukkan harga minimum Rp500.000. 3. Masukkan harga maksimum Rp1.000.000. 4. Klik Saring. |
| Test Data | Minimum: 500000, Maksimum: 1000000 |
| Expected Result | Produk yang ditampilkan sesuai dengan rentang harga yang ditentukan. |
| Actual Result | Belum dilakukan pengujian interaktif. |
| Status | NOT RUN |

### TC-008 – Pengujian Product Sorting

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-008 |
| Modul | Filter & Sorting |
| Tujuan | Memastikan pengurutan produk berfungsi |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Pilih opsi harga terendah. 3. Periksa urutan produk. |
| Test Data | Harga terendah ke tertinggi |
| Expected Result | Produk ditampilkan berdasarkan harga dari terendah ke tertinggi. |
| Actual Result | Belum dilakukan pengujian interaktif. |
| Status | NOT RUN |

### TC-009 – Pengujian Pagination

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-009 |
| Modul | Product Catalog |
| Tujuan | Memastikan perpindahan halaman produk berfungsi |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Akses halaman 2. 3. Periksa daftar produk. |
| Test Data | Halaman 2 |
| Expected Result | Sistem menampilkan daftar produk pada halaman berikutnya tanpa error. |
| Actual Result | Halaman kedua berhasil diakses dan menampilkan produk 13–24 dari 155 hasil. |
| Status | PASS (pemeriksaan pagination) |

### TC-010 – Pengujian Product Detail

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-010 |
| Modul | Product Detail |
| Tujuan | Memastikan detail produk ditampilkan |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Akses produk BRANKAS HOTEL TOPAS FD-250. 3. Periksa informasi produk. |
| Test Data | TOPAS FD-250 |
| Expected Result | Sistem menampilkan nama, gambar, harga, spesifikasi, dan informasi produk. |
| Actual Result | Halaman detail produk menampilkan nama produk, SKU FD-250, kategori, harga, gambar, dan informasi spesifikasi. |
| Status | PASS (pemeriksaan halaman detail) |

### TC-011 – Pengujian Wishlist

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-011 |
| Modul | Wishlist |
| Tujuan | Memastikan produk dapat ditambahkan ke wishlist |
| Langkah Pengujian | 1. Buka halaman produk. 2. Klik Add to Wishlist. 3. Periksa daftar wishlist. |
| Test Data | Produk TOPAS FD-250 |
| Expected Result | Produk berhasil ditambahkan dan muncul pada daftar wishlist. |
| Actual Result | Belum dilakukan pengujian interaktif. |
| Status | NOT RUN |

### TC-012 – Pengujian Compare Product

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-012 |
| Modul | Compare Product |
| Tujuan | Memastikan produk dapat dibandingkan |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Tambahkan dua produk ke Compare. 3. Buka halaman perbandingan. |
| Test Data | Dua produk berbeda |
| Expected Result | Kedua produk muncul pada halaman perbandingan dengan informasi yang sesuai. |
| Actual Result | Belum dilakukan pengujian interaktif. |
| Status | NOT RUN |

### TC-013 – Pengujian WhatsApp Contact

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-013 |
| Modul | Contact |
| Tujuan | Memastikan tautan WhatsApp mengarah ke tujuan yang benar |
| Langkah Pengujian | 1. Buka halaman produk. 2. Klik tombol WA Admin. 3. Periksa nomor tujuan dan pesan awal. |
| Test Data | Tombol WA Admin |
| Expected Result | WhatsApp terbuka dengan nomor tujuan dan pesan awal yang sesuai. |
| Actual Result | Belum dilakukan pengujian interaktif. |
| Status | NOT RUN |

### TC-014 – Pengujian Language

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-014 |
| Modul | Language |
| Tujuan | Memastikan pergantian bahasa berfungsi |
| Langkah Pengujian | 1. Buka homepage. 2. Pilih bahasa Inggris apabila tersedia. 3. Periksa perubahan bahasa halaman. |
| Test Data | English |
| Expected Result | Konten halaman berubah ke bahasa Inggris sesuai dukungan sistem. |
| Actual Result | Belum dilakukan pengujian. |
| Status | NOT RUN |

### TC-015 – Pengujian Filter Harga Tidak Valid

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-015 |
| Modul | Filter Harga |
| Tujuan | Menguji validasi rentang harga tidak valid |
| Langkah Pengujian | 1. Buka halaman Shop. 2. Masukkan harga minimum Rp1.000.000. 3. Masukkan harga maksimum Rp500.000. 4. Klik Saring. |
| Test Data | Minimum: 1000000, Maksimum: 500000 |
| Expected Result | Sistem menangani input rentang harga tidak valid dengan benar melalui validasi atau hasil kosong yang sesuai. |
| Actual Result | Belum dilakukan pengujian interaktif. |
| Status | NOT RUN |

### TC-016 – Pengujian Halaman Tidak Ditemukan

| Parameter | Keterangan |
|---|---|
| Test Case ID | TC-016 |
| Modul | Navigation |
| Tujuan | Memastikan sistem menangani halaman yang tidak tersedia |
| Langkah Pengujian | 1. Masukkan URL halaman yang tidak tersedia pada domain website. 2. Tekan Enter. |
| Test Data | URL halaman tidak tersedia |
| Expected Result | Sistem menampilkan halaman 404 atau informasi halaman tidak ditemukan. |
| Actual Result | Belum dilakukan pengujian. |
| Status | NOT RUN |

## 6. Rekapitulasi Hasil Pengujian

| Keterangan | Jumlah |
|---|---:|
| Total Test Case | 16 |
| PASS | 6 |
| FAIL | 0 |
| NOT RUN | 10 |
| BLOCKED | 0 |

Catatan: Enam pengujian PASS merupakan hasil pemeriksaan akses halaman, navigasi, kategori, katalog, pagination, dan detail produk melalui akses web publik. Pengujian interaktif melalui browser secara langsung belum seluruhnya dilakukan.


## 7. Kesimpulan

Berdasarkan pemeriksaan awal terhadap website MUTOH2000, enam dari enam belas test case telah memperoleh hasil PASS pada pemeriksaan akses halaman dan navigasi publik.

Sepuluh test case lainnya masih berstatus NOT RUN karena memerlukan pengujian interaktif atau pemeriksaan lebih lanjut.

Pengujian selanjutnya difokuskan pada fungsi pencarian produk, filter harga, sorting, wishlist, compare product, kontak WhatsApp, pergantian bahasa, serta penanganan halaman yang tidak ditemukan.

Hasil akhir akan diperbarui setelah seluruh test case dijalankan dan bukti pengujian dikumpulkan.
