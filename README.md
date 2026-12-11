# Dokumentasi Alumetri Serpihan

Repository ini berisi dokumentasi pengguna sistem **Alumetri Serpihan** dalam
format situs VitePress dan PDF. Dokumentasi disusun berdasarkan tanggung jawab
enam role:

| Role | Fokus utama |
| --- | --- |
| Super Admin | Pengelolaan pengguna, hak akses, konfigurasi, dan seluruh modul operasional |
| Estimator | Penyusunan quotation, project, estimasi, dan data referensi |
| Purchasing | Pengadaan material, Purchase Order, dan pemantauan persediaan |
| Production Plus Warehouse | Koordinasi produksi, penerimaan stok, dan aktivitas gudang |
| Warehouse | Penerimaan barang, pengelolaan stok, dan pengiriman barang jadi |
| Management | Pemantauan proyek, produksi, laporan, dan aktivitas operasional |

Dokumentasi web berada di direktori `docs/`, sedangkan versi PDF dibuat dari
seluruh halaman role dengan skrip `generate_full_documentation_pdf.py`.

## Prasyarat

- Node.js dan npm
- Python 3
- Paket Python `beautifulsoup4`, `markdown`, dan `reportlab`

## Instalasi

Pasang dependensi VitePress dari root repository:

```bash
npm ci
```

Pasang dependensi Python untuk ekspor PDF:

```bash
python -m pip install beautifulsoup4 markdown reportlab
```

## Menjalankan Dokumentasi

Jalankan server pengembangan:

```bash
npm run docs:dev
```

VitePress menampilkan alamat lokal saat server berhasil dijalankan, biasanya
`http://localhost:5173`.

Untuk membuat versi produksi:

```bash
npm run docs:build
```

Hasil build tersimpan di `.vitepress/dist`. Untuk melihat hasil build secara
lokal:

```bash
npm run docs:preview
```

## Membuat PDF

Pastikan font `Inter-Regular.ttf` dan `Inter-Bold.ttf` tersedia di
`docs/public/fonts`, lalu jalankan:

```bash
python generate_full_documentation_pdf.py
```

Script membaca halaman role dan modul dari `docs/index.md` serta
`docs/roles`, lalu menghasilkan
`dokumentasi-komprehensif-corporate.pdf` di root repository.

## Struktur Proyek

```text
.
├── .vitepress/
│   ├── config.mts                  # Navigasi, sidebar, judul, dan tema
│   └── theme/                      # Kustomisasi tampilan
├── docs/
│   ├── index.md                    # Halaman beranda dan daftar role
│   ├── public/
│   │   ├── fonts/                  # Font untuk PDF
│   │   ├── images/                 # Gambar dokumentasi
│   │   ├── role-icons/             # Ikon role
│   │   ├── alumetri-logo.png
│   │   └── logo.png
│   └── roles/
│       ├── super-admin/
│       ├── estimator/
│       ├── purchasing/
│       ├── production-warehouse/
│       ├── warehouse/
│       └── management/
├── generate_full_documentation_pdf.py
├── dokumentasi-komprehensif-corporate.pdf
├── package.json
└── package-lock.json
```

## Menambah atau Mengubah Dokumentasi

1. Tambahkan atau ubah halaman Markdown di `docs/roles/<role>/`.
2. Tambahkan tautan modul pada halaman role di `docs/roles/<role>.md`.
3. Tambahkan tautan halaman detail pada bagian **Halaman** setiap modul agar
   ikut dimasukkan ke PDF.
4. Perbarui navigasi dan sidebar pada `.vitepress/config.mts`.
5. Simpan gambar di `docs/public/images/<role>/<modul>/` dan gunakan URL
   seperti `/images/<role>/<modul>/nama-gambar.png`.
6. Jalankan `npm run docs:build` untuk memeriksa seluruh tautan dan halaman.
