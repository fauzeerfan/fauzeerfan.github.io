# Website Portfolio — Irfan Fauzi

Website statis satu halaman (HTML + CSS + JavaScript murni, tanpa framework, tanpa server).
Dua bahasa (tombol **ID / EN**), mode terang/gelap, rapi di HP, dan bisa dibuka offline.

```
Website/
├── index.html          ← seluruh halaman (isi, gaya, dan skrip)
├── README.md           ← panduan ini
└── assets/
    ├── img/            ← foto, screenshot SPECTO, logo aplikasi, og-image.jpg (gambar pratinjau link)
    ├── fonts/          ← font (Archivo, IBM Plex, DotGothic16) disimpan lokal
    └── cv/             ← CV PDF yang bisa diunduh pengunjung (ID & EN)
```

## 1. Lihat di komputer sendiri

Klik dua kali `index.html`. Halaman terbuka di browser, tanpa perlu internet.
Tambahkan `?lang=en` di akhir alamat untuk langsung membuka versi Inggris.

## 2. Online-kan gratis di GitHub Pages (± 10 menit, sekali saja)

Alamat akhirnya: **https://fauzeerfan.github.io** (alamat ini sudah tercantum di CV).

1. Login ke github.com dengan akun `fauzeerfan`.
2. Klik **New repository**.
   - Repository name: **`fauzeerfan.github.io`** (harus persis seperti ini)
   - Visibility: **Public**
   - Klik **Create repository**.
3. Di halaman repo baru, klik **uploading an existing file**.
4. Buka folder `Website` ini di Finder, pilih **`index.html`, `README.md`, dan folder `assets`**, lalu seret semuanya ke halaman upload GitHub.
   Pastikan struktur foldernya ikut (`assets/img/...`, `assets/fonts/...`, `assets/cv/...`).
5. Klik **Commit changes**.
6. Buka **Settings → Pages**. Pada *Build and deployment*, pilih **Source: Deploy from a branch**, **Branch: `main` / `(root)`**, lalu **Save**.
7. Tunggu 1–3 menit, lalu buka **https://fauzeerfan.github.io**.

Cara lewat Terminal (kalau lebih nyaman dengan Git):

```bash
cd ~/Documents/"Workspace - Irfan/Cari Kerja/2. Portfolio/Website"
git init && git add . && git commit -m "Portfolio website"
git branch -M main
git remote add origin https://github.com/fauzeerfan/fauzeerfan.github.io.git
git push -u origin main
```

## 3. Memperbarui isi

- **Teks**: buka `index.html` dengan VS Code. Setiap teks punya dua versi:
  `<span data-l="id">…</span>` untuk Bahasa Indonesia dan `<span data-l="en">…</span>` untuk English. Ubah keduanya.
- **CV**: setiap kali CV diperbarui, ekspor ke PDF lalu timpa `assets/cv/Irfan-Fauzi-CV-ID.pdf` dan `assets/cv/Irfan-Fauzi-CV-EN.pdf` (nama file jangan diubah).
- Setelah mengubah file, upload ulang ke repo GitHub (atau `git add . && git commit -m "update" && git push`). Website ikut berubah dalam 1–3 menit.

## 4. Screenshot aplikasi

Setiap studi kasus (Cogito, SPECTO, Conecto, Centrum) sudah memuat screenshot di `assets/img/`.
Nama karyawan dan alamat server sudah disamarkan. Klik gambar di website untuk memperbesar.

- **Mengganti gambar**: timpa file dengan nama yang sama (misalnya `assets/img/cogito-dashboard.webp`). Format `.webp`, lebar ± 1600 px.
- **Menambah gambar**: di `index.html`, cari `<div class="screens` pada proyek yang diinginkan, lalu salin satu blok `<figure class="screen">…</figure>` dan ganti `src` serta keterangannya (ID dan EN).
- Sebelum menambah screenshot baru, **samarkan data sensitif**: nama karyawan, angka keuangan per orang, alamat IP/URL internal, nama pelanggan.

## 5. Opsional

- **Domain sendiri** (mis. `irfanfauzi.dev`, ± Rp150–300 ribu/tahun): beli domain, lalu isi di *Settings → Pages → Custom domain* dan ikuti petunjuk DNS dari GitHub. Setelah aktif, ganti alamat di CV dan LinkedIn.
- **Cek tampilan saat link dibagikan di LinkedIn**: tempel alamat website di https://www.linkedin.com/post-inspector/ .

## Kenapa HTML statis, bukan full stack?

Portfolio adalah halaman baca. Versi statis terbuka dalam hitungan detik, gratis selamanya, tidak bisa "down" karena server tidur, dan tidak punya celah keamanan backend.
Kemampuan full stack Anda dibuktikan lewat studi kasus di dalamnya (Cogito, SPECTO, Conecto, Centrum), bukan lewat teknologi website portfolionya.
