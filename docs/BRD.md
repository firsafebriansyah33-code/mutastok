# BRD - Mutastok v0.2

## 1. Ringkasan Bisnis

Mutastok adalah aplikasi POS offline untuk UMKM yang menjual produk berbasis resep. Sistem mengelola penjualan, penerimaan pembelian, bahan baku, satuan bertingkat, PPN pembelian, penyesuaian stok, dan riwayat perubahan.

Versi 0.2 meningkatkan pengelolaan pembelian dan audit stok agar stok dapat dicatat melalui satuan yang alami untuk operasional usaha.

## 2. Tujuan Bisnis

- Mengurangi kesalahan pencatatan stok bahan.
- Memungkinkan pembelian satu atau banyak bahan dalam satu transaksi.
- Memungkinkan bahan baru dibuat saat pembelian.
- Menyediakan satuan yang dapat dipakai ulang lintas bahan.
- Menjaga konsistensi konversi satuan ke satuan dasar.
- Mendukung koreksi stok berdasarkan opname atau satuan kemasan.
- Menyediakan audit trail lengkap untuk perubahan stok.
- Menghitung PPN dan biaya pembelian secara konsisten.
- Menyediakan dasar perhitungan HPP berdasarkan biaya per satuan dasar.

## 3. Pemangku Kepentingan

| Pemangku Kepentingan | Kebutuhan utama |
|---|---|
| Pemilik | Mengontrol biaya bahan, HPP, pembelian, stok minimum, dan laporan |
| Manajer | Membeli bahan, koreksi stok, dan memantau peringatan stok |
| Kasir | Menjual produk tanpa harus mengelola pembelian atau satuan |
| Akunting | Memisahkan PPN, diskon, biaya pembelian, dan nilai modal |
| Supplier | Identitas pemasok dan dokumen pembelian |

## 4. Ruang Lingkup Bisnis

### Termasuk

- Inventori bahan dan stok minimum.
- Detail bahan dengan informasi stok dan pengaturan satuan.
- Satuan global yang dapat dipakai lintas bahan.
- Konversi satuan langsung ke satuan dasar per bahan.
- Pembelian bahan lama dan bahan baru melalui form modal.
- Pembelian satu atau banyak bahan dalam satu dokumen.
- Informasi pemasok, tanggal, invoice, dan catatan pembelian.
- Diskon per baris dan diskon pembelian.
- Potongan/tambahan sebelum atau sesudah PPN.
- PPN berbasis persentase.
- Grand total pembelian.
- Penyesuaian stok menggunakan stok tujuan dalam satuan tersedia.
- Deteksi otomatis penambahan atau pengurangan stok.
- Log perubahan stok dengan saldo sebelum/sesudah.
- Mutasi stok penjualan, pembelian, refund, dan penyesuaian.
- HPP dan modal berbasis stok satuan dasar.

### Belum termasuk pada v0.2

- Purchase order dan persetujuan pembelian.
- Pembayaran supplier bertahap.
- Integrasi faktur pajak atau e-Faktur.
- Sinkronisasi akun akuntansi.
- Integrasi PPN otomatis berdasarkan status supplier.
- Depresiasi stok atau biaya per batch.
- Laporan fisik opname cetak.
- Rekonsiliasi lintas outlet secara real-time.

## 5. Kebutuhan Bisnis

| ID | Kebutuhan | Prioritas |
|---|---|---|
| BR-01 | Pembelian dapat menambah stok satu atau banyak bahan | Wajib |
| BR-02 | Bahan baru dapat dibuat saat pembelian | Wajib |
| BR-03 | Satu bahan dapat memiliki banyak satuan konversi | Wajib |
| BR-04 | Semua stok disimpan dalam satuan dasar | Wajib |
| BR-05 | Konversi dapat diedit dan satuan berlebih dapat dihapus | Wajib |
| BR-06 | Penyesuaian stok menerima banyak satuan sebagai stok tujuan | Wajib |
| BR-07 | Sistem mendeteksi penambahan atau pengurangan secara otomatis | Wajib |
| BR-08 | Setiap perubahan stok memiliki alasan dan audit trail | Wajib |
| BR-09 | PPN dihitung sebagai persentase dari dasar kena PPN | Wajib |
| BR-10 | Adjustment dapat ditempatkan sebelum atau sesudah PPN | Wajib |
| BR-11 | Harga modal bahan dapat dibedakan dari PPN kredit | Wajib |
| BR-12 | HPP produk memakai biaya per satuan dasar | Wajib |
| BR-13 | Stok minimum diatur pada detail bahan | Wajib |
| BR-14 | Pembelian memakai modal tanpa mengubah banyak halaman | Tinggi |

## 6. Alur Bisnis Pembelian

1. Pengguna membuka menu Pembelian bahan.
2. Pengguna mengisi tanggal, pemasok, invoice, dan catatan.
3. Pengguna membuka modal untuk menambahkan bahan.
4. Pengguna memilih bahan lama atau bahan baru.
5. Pengguna mengisi jumlah, satuan, konversi, harga, dan diskon.
6. Sistem menambahkan bahan ke daftar ringkas pembelian.
7. Pengguna dapat mengedit atau menghapus item.
8. Sistem menghitung subtotal, diskon, adjustment, PPN, dan grand total.
9. Pengguna menyimpan pembelian.
10. Sistem menambah stok dan membuat mutasi pembelian.

## 7. Alur Penyesuaian Stok

1. Pengguna membuka detail bahan.
2. Pengguna menambah satu atau beberapa baris satuan.
3. Pengguna mengisi stok tujuan.
4. Sistem mengonversi stok tujuan ke satuan dasar.
5. Sistem membandingkannya dengan stok saat ini.
6. Sistem menampilkan penambahan atau pengurangan yang terdeteksi.
7. Pengguna memberi alasan dan menyimpan.
8. Sistem memperbarui stok dan mencatat log.

## 8. Aturan PPN dan HPP

### PPN

- PPN tidak menerima nilai nominal manual.
- Tarif PPN memakai persentase.
- Nilai PPN dihitung dari dasar PPN.
- Adjustment sebelum PPN memengaruhi dasar PPN.
- Adjustment sesudah PPN tidak memengaruhi dasar PPN.

### HPP

Jika PPN dapat dikreditkan:

```text
Biaya modal = subtotal - diskon + biaya pembelian yang dikapitalisasi
PPN masukan = dasar PPN × tarif PPN
HPP = biaya modal / stok dalam satuan dasar
```

Jika PPN tidak dapat dikreditkan:

```text
Biaya modal = subtotal - diskon + PPN + biaya pembelian yang dikapitalisasi
HPP = biaya modal / stok dalam satuan dasar
```

Ongkir dan biaya handling dapat memengaruhi modal sesuai kebijakan biaya pembelian.

## 9. Kriteria Keberhasilan

- Pembelian multi-bahan menyimpan semua stok secara atomik.
- Bahan baru tercatat dengan satuan dasar dan konversi.
- Konversi tetap akurat saat stok masuk atau koreksi stok.
- Penyesuaian tidak menghasilkan perubahan ganda atau saldo negatif.
- PPN dihitung sesuai urutan sebelum dan sesudah pajak.
- HPP tidak berubah akibat PPN kredit secara keliru.
- Pengguna dapat mengoreksi faktor konversi atau menghapus satuan berlebih.
- Setiap perubahan stok dapat ditelusuri ke pembelian atau penyesuaian.

## 10. Risiko dan Mitigasi

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Faktor konversi salah | Stok dan HPP tidak akurat | Validasi faktornya, pratinjau konversi, edit satuan |
| PPN dikapitalisasi saat bisa dikreditkan | Harga modal terlalu tinggi | Status PPN kredit wajib tersimpan |
| Penyesuaian stok tanpa alasan | Audit tidak dapat dipercaya | Wajib alasan dan timestamp |
| Penghapusan konversi dipakai transaksi lama | Riwayat sulit ditafsirkan | Gunakan soft-delete atau snapshot satuan |
| Grand total salah urutan | Pembayaran atau biaya modal salah | Urutan perhitungan otomatis dan unit test |
| Stok negatif saat koreksi | Inventori tidak realistik | Tolak pengurangan melebihi saldo |
