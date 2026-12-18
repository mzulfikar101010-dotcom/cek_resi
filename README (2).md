# Cari Resi

Aplikasi web sederhana untuk mencari dan mengunduh label resi dari file PDF.

## Fitur
- Unggah satu atau beberapa file PDF resi, atau file ZIP berisi PDF resi, (bisa seret-lepas).
- Mengenali resi **Shopee (SPX)**, **J&T Express**, dan **J&T Cargo** secara otomatis.
- Cari berdasarkan nomor resi atau nomor pesanan / Order ID (bisa pakai scanner barcode, tekan Enter).
- Lihat label resi yang dicari dan unduh satuannya sebagai PDF (`RESI_<nomor>.pdf`).

## Cara pakai
Buka `index.html` di browser (Chrome, Edge, Firefox), atau lewat GitHub Pages.
Butuh koneksi internet untuk memuat pustaka PDF (pdf.js dan pdf-lib dari cdnjs).
File PDF hanya dibaca di browser, tidak dikirim ke server mana pun.
