# AgenKonten AI — Creator Studio

Website sederhana untuk mengubah judul/topik menjadi konsep video pendek, naskah narasi, master prompt visual, storyboard, dan paket deskripsi sosial media.

## Fitur
- Generator konsep dan hook berdasarkan judul.
- Naskah narasi untuk video pendek.
- Master prompt visual berformat vertikal 9:16.
- Storyboard lima adegan.
- Deskripsi/caption untuk YouTube Shorts, TikTok, dan Instagram Reels.
- Tombol salin hasil dan draft lokal melalui browser.

## Menjalankan
Buka `index.html` di browser atau aktifkan GitHub Pages dari **Settings → Pages → Deploy from a branch → main → /(root)**.

## Batasan versi awal
Generator konsep berjalan di browser dan tidak memerlukan API key. Generasi gambar dan video otomatis belum terhubung. Untuk mengaktifkannya, integrasikan provider AI gambar/video melalui backend/serverless function dan simpan API key sebagai secret di sisi server. Jangan menaruh API key rahasia di JavaScript frontend publik.

## Teknologi
HTML, CSS, JavaScript vanilla, dan LocalStorage.
