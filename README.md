# Blackstar Next Generation — Cloudflare Pages starter

## File
- `index.html`: halaman preview dengan thumbnail dan tombol PLAY.
- `player.html`: halaman pemutar video.

## Konfigurasi CDN
Di kedua file, cari:
`const MEDIA_BASE = "https://YOUR-R2-CUSTOM-DOMAIN.example";`

Ganti dengan custom domain publik R2 milikmu, tanpa garis miring di akhir.

Struktur objek R2 yang diharapkan:
- `thumbnails/VIDEO001.jpg`
- `videos/VIDEO001.mp4`
- atau `videos/VIDEO001.mov`

Contoh URL:
`https://namasitus.pages.dev/?mov=VIDEO001`

## Deploy
Unggah kedua file ke folder root repository yang terhubung ke Cloudflare Pages, lalu deploy ulang.

Catatan:
- CDN harus mengizinkan akses publik ke file yang memang boleh dibagikan.
- Pastikan konfigurasi CORS CDN mengizinkan domain Pages jika diperlukan.
- Slot iklan sengaja berupa placeholder. Gunakan hanya kode iklan resmi dan patuhi kebijakan jaringan iklan serta batasan usia.
- Pemutar mencoba MP4 terlebih dahulu, lalu MOV jika gagal.
