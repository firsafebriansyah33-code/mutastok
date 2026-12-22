# PRD - Mutastok v0.2

## 1. Tujuan Produk

Mutastok menyediakan POS offline untuk UMKM yang mengelola penjualan, resep, bahan baku, pembelian, stok, satuan konversi, dan audit stok dalam satu aplikasi.

## 2. Pengguna

- Pemilik: mengelola bahan, pembelian, produk, resep, supplier, laporan, dan pengaturan.
- Manajer: mencatat pembelian, penyesuaian stok, dan memantau minimum stok.
- Kasir: memproses penjualan dan pembayaran.
- Administrator: mengelola lisensi, perangkat, dan outlet.

## 3. Fitur Bahan Baku

### 3.1 Inventori

- Menampilkan nama bahan, stok dalam satuan dasar, stok minimum, mutasi terakhir, dan status.
- Nama bahan dapat dibuka menuju halaman detail.
- Stok minimum diatur pada halaman detail bahan.

### 3.2 Satuan Global

- Satuan dapat dibuat dari halaman Pengaturan.
- Satuan tersedia lintas bahan dan dapat dipakai kembali.
- Contoh satuan: gram, kg, ml, L, pcs, pack, box, sachet, dan cm.

### 3.3 Konversi Satuan

- Setiap bahan memiliki satu satuan dasar.
- Setiap satuan pembelian memiliki faktor konversi langsung ke satuan dasar.
- Faktor konversi dapat dibuat dan diperbarui pada halaman detail bahan.
- Konversi berlebih dapat dihapus.
- Semua stok internal dihitung dalam satuan dasar.

Contoh:

```text
Teh: satuan dasar kg
1 gram = 0.001 kg
1 sachet = 0.005 kg
1 pack = 0.05 kg
```

### 3.4 Penyesuaian Stok

- Penyesuaian menggunakan satu atau beberapa baris satuan.
- Pengguna memasukkan stok tujuan dalam satuan yang tersedia.
- Sistem mengubah jumlah setiap satuan menjadi satuan dasar.
- Sistem otomatis menentukan apakah perubahan merupakan penambahan atau pengurangan.
- Selisih negatif dan positif ditolak atau diproses sesuai validasi stok.
- Setiap penyesuaian wajib memiliki keterangan.
- Sistem menyimpan saldo sebelum, saldo sesudah, detail satuan, alasan, dan waktu.

## 4. Pembelian Bahan Baku

Pembelian memiliki halaman khusus di `/ingredients/purchase/`.

### 4.1 Informasi pembelian

- Tanggal pembelian.
- Nama pemasok opsional.
- Nomor invoice opsional.
- Catatan opsional.

### 4.2 Daftar bahan melalui modal

Pengguna menambah atau mengedit bahan melalui dialog modal.

Setiap item dapat berupa:

- **Bahan lama**: memilih bahan, satuan, jumlah, harga, dan diskon.
- **Bahan baru**: memasukkan nama, satuan dasar, satuan pembelian, faktor konversi, harga, dan diskon.

Daftar hasil ditampilkan sebagai tabel ringkas berisi nama, jumlah, konversi, harga, diskon, serta aksi edit/hapus.

### 4.3 Nominal pembelian

Ringkasan dapat menghitung:

- Subtotal bahan.
- Diskon per bahan.
- Diskon tambahan pembelian.
- Potongan atau tambahan sebelum PPN.
- PPN.
- Potongan atau tambahan sesudah PPN.
- Grand total.

Setiap potongan/tambahan dapat dipilih sebagai nominal atau persentase.

Urutan perhitungan:

```text
1. Subtotal
2. Kurangi diskon per bahan
3. Kurangi diskon pembelian
4. Terapkan adjustment sebelum PPN
5. Hitung PPN dari dasar PPN
6. Terapkan adjustment sesudah PPN
7. Grand total
```

PPN hanya memakai tarif persentase. Nominal PPN ditampilkan sebagai hasil perhitungan, bukan input manual.

## 5. Dampak PPN pada HPP

PPN tidak boleh otomatis menjadikan seluruh nominal pembelian sebagai biaya bahan. Status PPN kredit memerlukan konfigurasi:

- PPN dapat dikreditkan: PPN dipisahkan dari biaya HPP dan dicatat sebagai pajak masukan.
- PPN tidak dapat dikreditkan: PPN menjadi komponen biaya pembelian dan dapat dimasukkan ke harga pokok bahan.
- Ongkir dan biaya pembelian langsung dapat dialokasikan ke bahan sesuai kebijakan.
- Diskon mengurangi biaya pembelian sebelum alokasi HPP.

Harga modal per satuan dasar dihitung sebagai biaya yang dikapitalisasi dibagi stok dalam satuan dasar.

## 6. Mutasi Stok

Semua perubahan stok dibuat sebagai mutasi audit:

- `PURCHASE`
- `SALE`
- `SALE_REVERSAL`
- `ADJUSTMENT_IN`
- `ADJUSTMENT_OUT`
- `WASTAGE`
- `INITIAL`

Saldo dihitung dari mutasi dan saldo atomik, bukan hanya dari tampilan laporan.

## 7. Persyaratan Fungsional

| ID | Persyaratan | Penerimaan |
|---|---|---|
| FR-01 | Membuat dan mengubah produk | Produk aktif tersedia di POS |
| FR-02 | Membuat resep produk | Semua bahan menunjuk satuan valid |
| FR-03 | Mengonversi resep ke satuan dasar | Faktor konversi dapat diaudit |
| FR-04 | Menyelesaikan penjualan | Penjualan dan stok tersimpan atomik |
| FR-05 | Mencegah stok negatif default | Transaksi ditolak jika stok tidak cukup |
| FR-06 | Membuat bahan baru saat pembelian | Bahan, satuan, dan konversi tersimpan |
| FR-07 | Membeli satu atau banyak bahan | Satu pembelian menyimpan banyak item |
| FR-08 | Mengedit satuan konversi | Faktor lama dapat diperbarui |
| FR-09 | Menghapus konversi berlebih | Konversi tidak digunakan kembali |
| FR-10 | Menyesuaikan stok dengan satuan | Sistem menghitung target dan selisih |
| FR-11 | Membuat log perubahan stok | Saldo sebelum/sesudah dan alasan tersimpan |
| FR-12 | Menghitung PPN persentase | Nominal PPN merupakan hasil perhitungan |
| FR-13 | Menambah biaya sebelum atau sesudah PPN | Urutan perhitungan tidak bertukar |
| FR-14 | Menyesuaikan HPP berdasarkan PPN kredit | PPN tidak dikapitalisasi jika dapat dikreditkan |
| FR-15 | Menampilkan stok minimum | Peringatan muncul pada ambang minimum |
| FR-16 | Membuat laporan mutasi | Filter bahan, tipe, dan tanggal tersedia |
| FR-17 | Melindungi data sensitif | Password dan lisensi aman |

## 8. Persyaratan Non-Fungsional

| ID | Persyaratan | Target |
|---|---|---|
| NFR-01 | Operasi offline | Fungsi inti tetap tersedia |
| NFR-02 | Akurasi konversi | Faktornya memakai desimal dan dicek valid |
| NFR-03 | Konsistensi stok | Mutasi dan saldo memakai transaksi atomik |
| NFR-04 | Audit | Setiap perubahan tersimpan dengan waktu dan pengguna |
| NFR-05 | Respons UI | Pengalaman modal cepat dan tidak menggeser layout |
| NFR-06 | Backup | Riwayat dan stok dapat dipulihkan |
| NFR-07 | Portabilitas | Implementasi desktop dan portal terpisah |

## 9. Pengujian Utama

- Pembelian satu bahan dan banyak bahan.
- Bahan lama dan bahan baru.
- Konversi box, sachet, pack, gram, kg, ml, dan pcs.
- Edit dan hapus konversi satuan.
- Penambahan dan pengurangan stok melalui stok tujuan.
- Pengurangan melebihi stok tersedia.
- PPN 11%, 0%, dan tarif khusus.
- Diskon nominal dan persentase.
- Ongkir sesudah PPN.
- Fee sebelum PPN.
- PPN dapat dikreditkan atau tidak.
- Penjualan menggunakan HPP aktual.
- Refund dan void stok.
