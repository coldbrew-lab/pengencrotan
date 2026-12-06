# Pembuat Kartu Video Link

Alat untuk membuat gambar bertombol play dan halaman kecil yang langsung membuka link affiliate.
Link halaman itu diposting di X, dan yang tampil di timeline adalah gambar besar. Kalau gambarnya diklik, pengunjung langsung pindah ke produk.

## 1. Pasang alatnya di GitHub Pages (sekali saja)

1. Login ke github.com, klik **+ → New repository**.
2. Isi nama repo `kartu-video`, pilih **Public**, lalu klik **Create repository**.
3. Klik **uploading an existing file**, seret `index.html` dan `README.md`, lalu klik **Commit changes**.
4. Buka **Settings → Pages**. Pilih **Source: Deploy from a branch**, **Branch: main**, folder **/(root)**, lalu klik **Save**.
5. Tunggu 1–2 menit, lalu buka `https://USERNAME.github.io/kartu-video/`.

## 2. Membuat halaman produk

1. Buka alatnya. Kolom **Alamat situs** terisi otomatis, misalnya `https://USERNAME.github.io/kartu-video`.
2. Pilih video, atur tampilan, isi link affiliate, lalu isi nama halaman, misalnya `produk-1`.
3. Klik **Unduh ZIP**, lalu ekstrak. Hasilnya folder `produk-1` berisi `index.html` dan `thumb.jpg`.
4. Di repo, klik **Add file → Upload files**, seret **folder** `produk-1`, lalu klik **Commit changes**.
5. Tunggu 1–2 menit, lalu buka `https://USERNAME.github.io/kartu-video/produk-1/`. Halaman itu harus langsung pindah ke Shopee.
6. Posting link itu di X bersama caption. Jangan lampirkan foto atau video lain di posting yang sama.

Untuk produk berikutnya, ulangi bagian 2 dengan nama halaman baru (`produk-2`, `produk-3`, dan seterusnya).

Isi repo nantinya:

```
kartu-video/
├── index.html      ← alatnya
├── README.md
├── produk-1/
│   ├── index.html  ← halaman pengalih ke Shopee
│   └── thumb.jpg   ← gambar yang tampil di X
└── produk-2/
    └── ...
```

## Catatan

- Kalau gambarnya tidak muncul atau masih versi lama, itu karena X menyimpan pratinjau lama. Pakai nama halaman baru.
- Yang tampil di X adalah gambar mendatar, bukan video yang bisa diputar.
- Aturan GitHub Pages melarang situs gratis yang tujuan utamanya jualan atau transaksi. Halaman pengalih ke link affiliate bisa dianggap melanggar aturan ini dan diturunkan. Lebih aman taruh halaman produk di Cloudflare Pages (`.pages.dev`), dan biarkan alatnya saja di GitHub.
