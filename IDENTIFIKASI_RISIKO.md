# 01 - Identifikasi Risiko

**Nama Aplikasi:** FreshTrack

**Jenis Risiko:** Penyimpanan Sensitif

## 1. Fitur
Fitur login dan autentikasi pengguna pada aplikasi FreshTrack. Fitur ini menggunakan token autentikasi untuk menjaga akses akun pengguna.

## 2. Pemicu Risiko
Risiko terjadi apabila token autentikasi dicuri, tersimpan tanpa perlindungan yang memadai, atau diakses oleh pihak yang tidak berwenang.

## 3. Data atau Akses yang Terpapar
Data yang berpotensi terpapar adalah token autentikasi pengguna. Apabila token tersebut disalahgunakan, pihak lain berpotensi masuk ke akun pengguna tanpa melakukan login kembali dan mengakses data makanan yang tersimpan di FreshTrack.

## 4. Kesimpulan
Risiko kebocoran token autentikasi dapat mengancam keamanan akun dan kerahasiaan data pengguna. Oleh karena itu, FreshTrack menggunakan flutter_secure_storage untuk menyimpan token autentikasi dengan lebih aman.
