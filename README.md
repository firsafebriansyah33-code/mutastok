# Mutastok

Mutastok adalah prototipe POS dan manajemen stok offline-first untuk UMKM. Aplikasi saat ini dibangun dengan Astro dan menggunakan penyimpanan browser sebagai data demo.

Dokumen rancangan:

- [BRD](docs/BRD.md)
- [PRD](docs/PRD.md)
- [ERD](docs/ERD.md)

## Fitur saat ini

### Akun dan PWA

- Pendaftaran akun melalui email dengan simulasi verifikasi OTP.
- Password akun tersimpan dalam bentuk hash SHA-256 pada penyimpanan browser demo.
- Login pemilik atau kasir menggunakan akun demo atau akun terdaftar.
- Manifest PWA agar aplikasi dapat dipasang sebagai aplikasi desktop/mobile.
- Service worker untuk menyimpan shell aplikasi dan aset yang pernah dibuka.
- Indikator mode offline saat koneksi perangkat tidak tersedia.

### POS dan manajemen

- Login demo pemilik dan kasir.
- Dashboard ringkasan.
- POS/kasir dan keranjang penjualan.
- Master produk.
- Inventori bahan baku.
- Riwayat transaksi.
- Laporan.
- Pengaturan dan pengguna outlet.

### Bahan baku

- Daftar bahan beserta stok, stok minimum, status, dan mutasi terakhir.
- Halaman detail untuk setiap bahan.
- Pengaturan nama, satuan dasar, dan stok minimum pada detail bahan.
- Satuan global yang dapat digunakan lintas bahan.
- Konversi satuan per bahan, seperti:
  - `1 gram = 0.001 kg`
  - `1 sachet = 0.005 kg`
  - `1 pack = 0.05 kg`
- Pratinjau konversi saat pembelian atau penyesuaian.
- Edit dan hapus konversi satuan.
- Penyesuaian stok melalui satu atau beberapa satuan.
- Deteksi otomatis penambahan atau pengurangan stok.
- Log penyesuaian berisi alasan, saldo sebelum, saldo sesudah, satuan, dan konversi.

### Pembelian bahan

Pembelian dapat menampung banyak bahan dalam satu transaksi melalui halaman khusus `/ingredients/purchase/`.

Setiap bahan dapat:

- Dipilih dari bahan yang sudah ada.
- Dibuat sebagai bahan baru saat pembelian.
- Memilih jumlah dan satuan pembelian.
- Menggunakan konversi ke satuan dasar.
- Memiliki harga dan diskon.

Ringkasan pembelian mendukung:

- Subtotal.
- Diskon per bahan.
- Diskon tambahan pembelian.
- Potongan atau tambahan sebelum PPN.
- PPN berbasis persentase.
- Potongan atau tambahan sesudah PPN.
- Grand total.

PPN dihitung otomatis dari dasar kena PPN. Tarif default adalah 11%, tetapi dapat diubah sesuai kebutuhan.

## Penyimpanan demo

Data saat ini tersimpan pada `localStorage` browser:

| Key | Isi |
|---|---|
| `mutastok_user` | Sesi demo yang aktif |
| `mutastok_demo_role` | Peran akun demo |
| `mutastok_registered_accounts` | Akun pendaftaran demo beserta hash password |
| `mutastok_demo_accounts` | Akun demo terbaru dengan nama, email, role, status, dan hash password |
| `mutastok_ingredients` | Bahan, stok, satuan dasar, konversi, dan mutasi terakhir |
| `mutastok_units` | Master satuan global |
| `mutastok_stock_logs` | Riwayat penyesuaian stok |

Data demo bukan database produksi. Implementasi target menggunakan SQLite per outlet.

## Menjalankan aplikasi

Persyaratan:

- Node.js
- npm

Install dan jalankan pengembangan:

```bash
npm install
npm run dev
```

Untuk Codespaces:

```bash
npm run dev:codespaces
```

Build produksi:

```bash
npm run build
npm run preview
```

## Deploy Cloudflare

Konfigurasi Cloudflare sudah tersedia melalui `wrangler.jsonc`.

```json
{
  "name": "mutastok",
  "assets": {
    "directory": "./dist",
    "html_handling": "auto-trailing-slash"
  },
  "compatibility_date": "2026-12-22"
}
```

Konfigurasi build Astro menggunakan output statis:

- Build output: `dist`
- Trailing slash: `always`
- Format build: `directory`

Perintah:

```bash
npm run build
npm run deploy
```

Deploy Cloudflare sebagai Static Assets:

```bash
npx wrangler deploy
```

Deploy Cloudflare Pages:

```bash
npm run deploy:pages
```

Pengaturan Cloudflare Dashboard:

1. Hubungkan repository.
2. Build command: `npm run build`.
3. Deploy command: `npx wrangler deploy`.
4. Build output: `dist`.
5. Jangan membuat `_redirects` khusus yang dapat menyebabkan loop routing.

URL Astro dibuat sebagai route folder, contohnya:

- `/dashboard/`
- `/ingredients/`
- `/ingredients/purchase/`
- `/ingredients/detail/`

Cloudflare menangani route tanpa slash dengan redirect ke format trailing slash.

## Demo login

Gunakan tombol akun demo di halaman login atau isi kredensial manual.

| Peran | Email | Password |
|---|---|---|
| Owner / Pemilik | `owner@mutastok.demo` | `owner123` |
| Kasir | `kasir@mutastok.demo` | `kasir123` |

Pemilik diarahkan ke `/dashboard/`. Kasir diarahkan ke `/pos/`.

## Halaman demo

- `/` — Login
- `/register/` — Pendaftaran akun dan simulasi verifikasi OTP email
- `/dashboard/` — Ringkasan pemilik
- `/pos/` — POS kasir
- `/products/` — Master produk
- `/ingredients/` — Inventori bahan baku
- `/ingredients/detail/?id=<ingredient-id>` — Detail, konversi, penyesuaian, dan log stok
- `/ingredients/purchase/` — Pembelian bahan multi-bahan
- `/users/` — Pengguna outlet
- `/reports/` — Laporan
- `/transactions/` — Riwayat kasir
- `/settings/` — Outlet, lisensi, dan master satuan

## Struktur proyek

```text
src/
├── components/
│   ├── atoms/       # Badge, Button, Icon, Avatar
│   ├── molecules/   # SearchBox, StatCard
│   └── modules/     # Sidebar, Topbar
├── layouts/         # Layout aplikasi
├── pages/           # Route Astro
│   └── ingredients/
│       ├── detail.astro
│       └── purchase.astro
└── styles/
    └── global.css

docs/
├── BRD.md
├── PRD.md
└── ERD.md
```

## Rencana implementasi produksi

- Pindahkan data `localStorage` ke SQLite outlet.
- Gunakan transaksi atomik untuk pembelian, penjualan, refund, dan penyesuaian.
- Pisahkan PPN masukan dari HPP jika dapat dikreditkan.
- Tambahkan supplier dan dokumen pembelian permanen.
- Tambahkan autentikasi backend dan peran pengguna.
- Tambahkan snapshot faktor konversi pada mutasi.
- Tambahkan backup dan restore.
- Tambahkan sinkronisasi lisensi dan outlet.
