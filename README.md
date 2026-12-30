# Panel Control Semua Akun

Panel kontrol satu halaman untuk tim Muse: Panel Utama, Akun 1 job38, Akun 2 kontol (Tim Konten), Akun 3 tai (Bos Tim + Tim Tugas), dan slot Akun 4.

## Struktur

```
control-panel/
├── index.html   # panel lengkap (HTML + CSS + JavaScript dalam satu file)
└── README.md    # file ini
```

## Hosting GitHub Pages

1. Upload `index.html` ke root repo.
2. Di GitHub repo: **Settings > Pages**.
3. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Simpan. Panel tayang di `https://<username>.github.io/<repo>/`.

## Pembagian tugas

- **tai** — Bos Tim + Tim Tugas: PR.SOCIAL, Populix, Fastwork/Projects.co.id, paket jasa, meeting/laporan harian 20.00 WIB, pembagian tugas, pengalihan token.
- **kontol** — Tim Konten: Project Reels Mang, Instagram/YouTube, reels/views, kalender konten, jadwal posting, aturan reels.
- **job38** — anggota tim, menjalankan tugas dari tai dan lapor ke tai.

Data di panel berasal dari laporan tiap akun dan diperbarui manual, bukan live.
