# Festival Musik: UAS Pemrograman Web

Panel admin untuk situs festival musik, dibuat untuk UAS Pemrograman Web. Laporannya ada di [UAS Pemrograman Web KJ003-Bryan Frisco Peraira.pdf](UAS%20Pemrograman%20Web%20KJ003-Bryan%20Frisco%20Peraira.pdf).

## Fitur

Panel admin di `/admin`:

- **Artist**: nama, tanggal lahir, genre musik, tautan YouTube, dan foto.
- **Jadwal**: hari, tanggal, nama acara, jam, penampil, genre, dan warna latar.
- **Paket tiket**: judul, harga, tagline, deskripsi, daftar fitur, serta teks dan tautan tombol beli.
- **Pengguna**, dengan role dan permission (Filament Shield) dan log aktivitas.

Halaman beranda publik (Livewire) masih kosong.

## Teknologi

Laravel, Filament, Livewire, MariaDB, nginx, dan Docker. Proyek ini dibangun di atas starter kit [fila-starter](https://github.com/raugadh/fila-starter).

## Menjalankan

Yang perlu disiapkan: Docker dan [mkcert](https://github.com/FiloSottile/mkcert).

1. Tambahkan baris `127.0.0.1 pemweb.test` ke berkas hosts.
2. Buat sertifikat lokal:
   ```bash
   mkcert -cert-file nginx/ssl/pemweb.test.crt -key-file nginx/ssl/pemweb.test.key pemweb.test
   ```
3. Jalankan kontainer:
   ```bash
   docker compose up -d --build
   ```
   Kontainer PHP akan memasang dependensi, membuat `src/.env`, dan menjalankan migrasi.
4. Buat akun admin:
   ```bash
   docker compose exec php php artisan make:filament-user
   ```
5. Buka https://pemweb.test/admin.
