# PRD - Mutastok v0.1

## 1. Tujuan Produk

Menyediakan template POS offline dengan mutasi stok otomatis berbasis resep untuk UMKM dan menjadikannya dapat dijual sebagai lisensi berbasis outlet.

## 2. Target Pengguna

- Pemilik restoran, kafe, toko makanan, atau outlet produk dengan resep.
- Manajer yang mengelola stok bahan.
- Kasir yang memproses penjualan harian.
- Penyedia implementasi yang menginstal aplikasi ke setiap outlet.

## 3. Pengalaman Pengguna Utama

### 3.1 Setup Outlet

Pengguna memasukkan nama outlet, alamat, mata uang, satuan default, dan informasi shift.

### 3.2 Aktivasi Lisensi

Pada tahap dengan internet:

1. Pengguna memasukkan license key.
2. Sistem mengirim identitas perangkat ke API pusat.
3. Sistem menyimpan lisensi bertanda digital.
4. Aplikasi memvalidasi batas outlet dan perangkat.
5. Aplikasi dapat digunakan offline dalam masa toleransi.

### 3.3 Penjualan

Kasir dapat mencari produk, menambahkan ke keranjang, memilih pembayaran, menyelesaikan transaksi, dan mencetak struk.

Penjualan harus menolak produk yang stok bahan utamanya tidak mencukupi kecuali pengguna berwenang memilih `ALLOW_NEGATIVE_WITH_REASON`.

### 3.4 Mutasi Stok

Setiap perubahan stok dicatat sebagai mutation immutabel:

- `PURCHASE`
- `SALE`
- `SALE_REVERSAL`
- `ADJUSTMENT`
- `TRANSFER`
- `WASTAGE`
- `INITIAL`

Saldo stok dihitung dari data inventory dan diperbarui atomik dalam transaksi yang sama dengan penjualan.

## 4. Persyaratan Fungsional

| ID | Persyaratan | Penerimaan |
|---|---|---|
| FR-01 | Admin dapat membuat, mengubah, dan menonaktifkan produk | Produk aktif tersedia di POS |
| FR-02 | Admin dapat membuat resep produk | Semua item resep menunjuk bahan valid |
| FR-03 | Sistem mengubah satuan resep ke satuan stok | Konversi dapat diaudit |
| FR-04 | Kasir dapat menyelesaikan transaksi penjualan | Penjualan dan mutasi tersimpan atomik |
| FR-05 | Sistem mencegah stok negatif default | Transaksi ditolak jika bahan tidak cukup |
| FR-06 | Refund/void membuat mutasi kebalikan | Saldo dan laporan seimbang |
| FR-07 | Admin dapat mencatat penerimaan pembelian | Harga dan kuantitas tersimpan |
| FR-08 | Manajer dapat menyesuaikan stok dengan alasan | Tidak dapat menyesuaikan tanpa alasan |
| FR-09 | Sistem menampilkan stok minimum | Peringatan muncul saat stok melewati ambang |
| FR-10 | Sistem menyediakan laporan penjualan harian | Filter tanggal dan outlet tersedia |
| FR-11 | Sistem menyediakan laporan mutasi | Filter bahan, tipe, dan tanggal tersedia |
| FR-12 | Sistem menyimpan riwayat pengguna pada perubahan sensitif | Nama pengguna dan waktu tercatat |
| FR-13 | Sistem membuat backup otomatis | Backup dibuat sesuai jadwal dan dapat dipulihkan |
| FR-14 | Sistem dapat validasi lisensi offline | Lisensi ditandatangani dan masa toleransi tercatat |
| FR-15 | Sistem membatasi jumlah outlet/perangkat | Aktivasi melebihi batas ditolak |

## 5. Persyaratan Non-Fungsional

| ID | Persyaratan | Target v0.1 |
|---|---|---|
| NFR-01 | Operasi POS tanpa internet | 100% fungsi inti tetap tersedia |
| NFR-02 | Respons pencarian produk | < 300 ms pada dataset normal |
| NFR-03 | Penyimpanan terdistribusi | SQLite per outlet |
| NFR-04 | Konsistensi | Transaksi database memakai `BEGIN/COMMIT/ROLLBACK` |
| NFR-05 | Backup | Otomatis harian dan restore tersertifikasi |
| NFR-06 | Keamanan lokal | Password hash dan lisensi bertanda digital |
| NFR-07 | Availability | Tidak bergantung pada Cloudflare untuk POS |
| NFR-08 | Observability | Log aplikasi lokal dan error report opsional |
| NFR-09 | Portability | Kontrak API lisensi terpisah dari implementasi pusat |
| NFR-10 | Recoverability | Backup dapat dipulihkan ke perangkat baru |

## 6. Model Lisensi v0.1

| Paket | Outlet | Perangkat | Operasi offline |
|---|---:|---:|---|
| Starter | 1 | 1–2 | Ya |
| Multi-outlet | Sesuai lisensi | Sesuai lisensi | Ya per outlet |
| Enterprise | Sesuai kontrak | Sesuai kontrak | Ya |

Lisensi permanen dapat dicabut sebagai perangkat, tetapi tidak boleh mematikan operasi POS lokal tanpa masa toleransi dan pencatatan yang jelas.

## 7. API Pusat Minimum

```text
POST   /api/v1/licenses/activate
POST   /api/v1/licenses/validate
POST   /api/v1/devices/register
GET    /api/v1/updates/manifest
GET    /api/v1/health
```

Belum ada endpoint sinkronisasi data outlet pada v0.1.

## 8. Batasan Pengujian

- Penjualan satu produk dan beberapa produk.
- Resep dengan satuan gram, kilogram, mililiter, dan liter.
- Stok cukup dan stok tidak cukup.
- Void/refund penuh.
- Penerimaan barang.
- Penyesuaian stok positif dan negatif.
- Gagal aplikasi saat transaksi berlanjut.
- Internet mati saat transaksi.
- Aktivasi lisensi berhasil dan gagal.
- Restore backup.
- Hak akses kasir dan manajer.

## 9. Rencana Deliverable

1. Skema database lokal dan migrasi.
2. Modul master produk, bahan, resep, dan satuan.
3. Modul POS dan pembayaran.
4. Modul mutasi stok.
5. Modul refund/void.
6. Modul shift kasir dan laporan.
7. Modul backup/restore.
8. Modul lisensi offline.
9. Portal lisensi Cloudflare.
10. Installer desktop Windows.

## 10. Metode Stack Target

- Frontend desktop: Astro dengan komponen interaktif.
- Runtime: Tauri.
- Database lokal: SQLite.
- Backend lokal: Rust/Tauri atau service lokal Node.js.
- Pusat lisensi: Astro + Cloudflare Pages Functions.
- Database pusat: Cloudflare D1 untuk v0.1.
- Update dan installer: R2 atau CDN.
