# Bisa — demo QR lapak

Prototype statis untuk uji alur pembeli, pedagang, dan admin. QR lapak berisi kode merchant khusus aplikasi Bisa. Saldo dan transaksi hanya simulasi lokal di browser.

## Publikasikan dengan GitHub Pages

1. Buat repository baru di GitHub, misalnya `bisa-demo`. Untuk akun GitHub Free, repository harus Public agar dapat memakai GitHub Pages.
2. Upload `index.html` ini ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**, branch **main**, folder **/(root)**, lalu **Save**.
5. Tunggu proses deployment dan buka tautan yang tampil pada halaman Pages.

GitHub Pages adalah situs publik. Jangan masukkan data pribadi, kredensial, atau informasi pembayaran sungguhan ke demo.

## Uji scan QR

Buka **Pedagang → Cetak QR**, cetak atau tampilkan QR itu pada perangkat lain, lalu di perangkat pembeli pilih **Scan QR lapak → Buka kamera**. Beri izin kamera. Fitur scan memakai BarcodeDetector; perlu browser yang mendukungnya (umumnya Chrome/Edge terbaru). Jika tidak tersedia, pemilihan lapak demo tetap bisa digunakan.

Aplikasi ini belum memiliki backend. Saldo hanya tersimpan di browser/perangkat yang sedang digunakan dan tidak memindahkan uang.
