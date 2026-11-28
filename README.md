# KantinKita — Sistem Informasi & Antrian Kantin

Aplikasi berbasis web yang dikembangkan menggunakan PHP dan Laravel untuk mempermudah informasi menu, pemantauan antrean, serta layanan pemesanan di Kantin FIT (Gedung Selaru, Telkom University).

## 📸 Tangkapan Layar
<img width="1600" height="760" alt="WhatsApp Image 2026-11-29 at 00 01 11" src="https://github.com/user-attachments/assets/be180a73-f0f4-4d50-b016-76ea76fa7500" />


## 🎯 Masalah (Problem)
Pencatatan pesanan dan pemantauan antrean kantin secara manual sering menyebabkan antrean menumpuk, keterlambatan informasi ketersediaan menu, serta risiko akses tidak sah jika sistem tidak memiliki pembatasan autentikasi.

## 💡 Solusi (Solution)
Membangun platform web terintegrasi dengan penerapan dasar keamanan aplikasi:
- **Sistem Informasi & Antrian Real-time:** Menyediakan halaman Beranda, Daftar Menu, dan status Antrian agar pembeli maupun pengelola dapat memantau pesanan dengan rapi.
- **Autentikasi Pengguna (Masuk):** Membatasi akses pengelolaan data hanya untuk pengguna yang terautentikasi.
- **Keamanan Input & Konfigurasi:** Menggunakan validasi *request* dan *ORM* Laravel untuk mencegah *SQL Injection* serta memisahkan kredensial database menggunakan file `.env`.

## 📈 Hasil (Results)
- Informasi lokasi, jam operasional, daftar menu, dan antrean kantin tersaji dalam satu antarmuka web yang terstruktur.
- Akses antara pengunjung umum dan pengguna terdaftar terpisah dengan aman melalui mekanisme autentikasi.

## 💻 Teknologi yang Digunakan
- PHP 8 & Laravel Framework
- Blade Template, HTML5, CSS3
- MySQL
- Git & GitHub
