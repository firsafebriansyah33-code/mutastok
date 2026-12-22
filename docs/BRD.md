# BRD - Mutastok v0.1

## 1. Ringkasan Bisnis

Mutastok adalah aplikasi POS offline-first untuk UMKM yang menjual produk melalui satu atau beberapa outlet. Aplikasi mendukung pemotongan stok bahan baku secara otomatis berdasarkan resep setiap produk.

Versi 0.1 difokuskan pada operasi harian yang dapat berjalan tanpa internet. Sinkronisasi pusat, lisensi web, dan beberapa outlet bersifat arsitektural untuk versi ini tetapi implementasi sinkronisasi penuh ditunda setelah MVP stabil.

## 2. Tujuan Bisnis

- Mempermudah pencatatan penjualan dan pembayaran.
- Mengurangi kesalahan pencatatan penggunaan bahan baku.
- Menyediakan stok barang dan bahan secara real-time.
- Mendukung banyak outlet dengan lisensi berbasis paket.
- Menyediakan data yang dapat diaudit melalui riwayat transaksi dan mutasi.
- Tetap dapat beroperasi saat internet mati.

## 3. Sasaran Pengguna

| Pengguna | Kebutuhan utama |
|---|---|
| Pemilik | Mengelola produk, resep, bahan, outlet, laporan, dan penggunaan lisensi |
| Manajer outlet | Mengelola stok, penerimaan, penyesuaian, dan laporan outlet |
| Kasir | Membuat penjualan, pembayaran, refund, dan melihat produk |
| Administrator aplikasi | Mengelola lisensi, perangkat, dan aktivasi outlet |

## 4. Ruang Lingkup

### Termasuk v0.1

- POS penjualan dan struk.
- Produk, kategori, varian harga dasar, dan barcode.
- Bahan baku dan satuan.
- Konversi satuan dasar.
- Resep/komposisi produk.
- Pemotongan stok otomatis saat penjualan berhasil.
- Pengembalian stok saat refund atau void berwenang.
- Penerimaan barang dari supplier.
- Penyesuaian stok bertahap.
- Stok minimum dan peringatan.
- Riwayat mutasi stok.
- Shift kasir dan ringkasan penjualan.
- Hak akses pemilik, manajer, dan kasir.
- Database SQLite lokal per outlet.
- Backup dan restore database lokal.
- Lisensi satu outlet atau beberapa outlet.
- Aktivasi lisensi secara online opsional.
- Pendaftaran organisasi dan outlet.

### Belum termasuk v0.1

- Sinkronisasi real-time lintas outlet.
- Laporan lintas outlet secara real-time.
- Supplier purchase order dan pembayaran supplier.
- Manufacturing atau produksi batch.
- Integrasi QRIS/payment gateway.
- Integrasi akuntansi.
- WhatsApp dan email otomatis.
- Loyalty dan membership.
- Serial number atau nomor batch.
- Sinkronisasi POS offline lewat server pusat.
- Multi-currency dan pajak kompleks.

## 5. Alur Bisnis Utama

### 5.1 Penjualan

1. Kasir membuka shift.
2. Kasir memilih produk dan jumlah.
3. Sistem menghitung total.
4. Kasir menerima pembayaran.
5. Sistem memvalidasi stok bahan.
6. Sistem menyimpan transaksi penjualan dan mutasi stok dalam satu transaksi database.
7. Sistem mencetak atau menampilkan struk.

### 5.2 Stok masuk

1. Manajer mencatat penerimaan barang.
2. Sistem memperbarui stok dan harga pembelian.
3. Sistem mencatat mutasi bertipe `PURCHASE`.

### 5.3 Refund atau void

1. Pengguna berwenang memilih transaksi.
2. Sistem memvalidasi status dan alasan.
3. Sistem membuat mutasi kebalikan bahan.
4. Status transaksi berubah menjadi void/refund.

## 6. Kebutuhan Bisnis

| ID | Kebutuhan | Prioritas |
|---|---|---|
| BR-01 | Setiap penjualan sukses harus mengurangi bahan sesuai resep atomik | Wajib |
| BR-02 | Void/refund harus mengembalikan stok sesuai kebijakan | Wajib |
| BR-03 | Sistem tetap beroperasi ketika internet tidak tersedia | Wajib |
| BR-04 | Setiap outlet memiliki data dan lisensi terpisah | Wajib |
| BR-05 | Perubahan stok harus memiliki audit trail | Wajib |
| BR-06 | Pengguna memiliki hak akses sesuai peran | Wajib |
| BR-07 | Satu bahan dapat dipakai dalam satuan yang berbeda | Wajib |
| BR-08 | Backup dan pemulihan dapat dilakukan | Wajib |
| BR-09 | Lisensi dapat membatasi jumlah outlet dan perangkat | Wajib |
| BR-10 | Sistem dapat diupgrade tanpa mengubah kontrak data utama | Tinggi |

## 7. Kriteria Keberhasilan

- 100% penjualan tanpa kesalahan dapat menghasilkan mutasi stok yang seimbang.
- Tidak ada penjualan sukses dengan mutasi stok yang hilang atau tidak tersimpan.
- Pengguna dapat melakukan penjualan dengan internet tidak tersedia.
- Backup lokal dapat dipulihkan pada perangkat uji.
- Pengujian mencakup stok negatif, refund, void, dan satuan konversi.
- Awal aplikasi tidak memerlukan VPS untuk operasi outlet.

## 8. Kendala dan Risiko

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Database lokal rusak atau hilang | Kehilangan transaksi | Backup otomatis, WAL, cek integritas |
| Pengguna membuka satu database lewat banyak perangkat | Konflik data | Satu server mini/instalasi per outlet |
| Lisensi diterapkan hanya online | Outlet tidak dapat berjualan saat offline | Lisensi lokal bertanda digital dengan masa toleransi |
| Konversi satuan salah | Mutasi stok tidak akurat | Unit master, faktor konversi tervalidasi, pengujian |
| Password atau lisensi bocor | Penyalahgunaan akses | Hash password, signature lisensi, pencabutan perangkat |

## 9. Asumsi

- v0.1 mendukung Windows desktop sebagai paket awal.
- Satu outlet dapat memakai satu aplikasi desktop atau server mini lokal.
- Database utama per outlet adalah SQLite.
- Cloudflare digunakan sebagai portal lisensi/website, bukan dependency POS harian.
- Lisensi permanen atau per paket tidak mematikan operasi POS saat internet mati.
