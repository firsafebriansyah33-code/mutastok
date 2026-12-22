# Mutastok

Template POS dan mutasi stok offline-first untuk UMKM. Versi 0.1 menggunakan **Astro**, komponen atomik, SQLite sebagai konsep database outlet, dan Cloudflare sebagai layanan pusat lisensi masa depan.

Dokumen acuan:

- [BRD](docs/BRD.md)
- [PRD](docs/PRD.md)
- [ERD](docs/ERD.md)

## Menjalankan aplikasi

```bash
npm install
npm run dev
```

Build produksi:

```bash
npm run build
npm run preview
```

## Deploy Cloudflare Pages

Versi ini menggunakan output statis dan tidak memerlukan adapter server, VPS, atau database berbayar.

1. Hubungkan repository ke Cloudflare Pages.
2. Build command: `npm run build`.
3. Build output directory: `dist`.
4. Framework preset: `Astro`.

`public/_redirects` memastikan rute `/dashboard`, `/pos`, dan halaman aplikasi lainnya tersedia sebagai statis.
`trailingSlash: "always"` menghasilkan struktur directory seperti `/dashboard/index.html`.

Pada tahap demo, penggunaan di paket free tier Cloudflare Pages ditujukan untuk biaya **Rp0/bulan**.

## Demo login

Gunakan tombol akun demo di halaman login atau isi kredensial manual.

| Peran | Email | Password |
|---|---|---|
| Owner / Pemilik | `owner@mutastok.demo` | `owner123` |
| Kasir | `kasir@mutastok.demo` | `kasir123` |

Owner masuk ke `/dashboard`. Kasir masuk ke `/pos`.

Demo ini menggunakan penyimpanan browser lokal dan data mock untuk demonstrasi UI. Belum terhubung ke SQLite atau backend lisensi.

## Halaman demo

- `/` — Login
- `/dashboard` — Ringkasan owner
- `/pos` — POS kasir
- `/products` — Master produk
- `/ingredients` — Stok bahan baku
- `/users` — Pengguna outlet
- `/reports` — Laporan
- `/transactions` — Riwayat kasir
- `/settings` — Outlet dan lisensi

## Struktur modular

```text
src/
├── components/
│   ├── atoms/       # Button, Icon, Badge, Avatar
│   ├── molecules/   # SearchBox, StatCard
│   └── modules/     # Sidebar, Topbar
├── layouts/         # Layout aplikasi
├── pages/           # Route Astro
└── styles/          # Design system global
```