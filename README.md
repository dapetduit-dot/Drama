# DramaKita

Website streaming drama pendek dengan Admin Studio.

## Domain target
https://drama.donldr.my.id

## File utama
- `index.html` — website streaming publik.
- `admin.html` — Admin Studio.
- `robots.txt` — aturan crawler.
- `manifest.webmanifest` — metadata instalasi PWA.
- `favicon.svg`, `icon-192.svg`, `icon-512.svg` — ikon aplikasi.
- `404.html` — halaman untuk URL yang tidak ditemukan.
- `sitemap.xml` — sitemap publik.
- `_headers` — header keamanan Cloudflare Pages.
- `_redirects` — redirect URL sederhana.

## Deployment Cloudflare Pages
- Repository: `dapetduit-dot/Drama`
- Branch staging saat ini: `dramakita-staging`
- Framework preset: None
- Build command: kosong
- Build output directory: `/` (root repository)
- Domain kustom setelah preview lolos: `drama.donldr.my.id`

Jangan arahkan domain produksi sebelum preview diverifikasi.

## Integrasi dan catatan
- API drama mengikuti konfigurasi yang sudah ada di `index.html`.
- Ikon PWA lokal dipakai oleh metadata instalasi aplikasi.
- Saat ini belum ada service worker; jangan menganggap aplikasi sudah mendukung mode offline.
- Admin Studio masih menggunakan PIN sisi-klien bawaan untuk sementara. PIN tersebut bukan autentikasi server-side dan dapat diketahui dari source HTML.
- Aturan `robots.txt` dan `noindex` bukan pengganti autentikasi atau pembatasan akses.
- Jangan menyimpan secret/API key privat di repository publik.

## Status preview
Project Cloudflare Pages: `dramakita` (`dramakita-84l.pages.dev`). Branch staging digunakan sebagai branch produksi khusus project preview ini; domain custom belum diaktifkan.
