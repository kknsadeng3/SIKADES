# SIKADES — Sistem Informasi Keuangan Desa

Aplikasi pencatatan keuangan untuk RT/RW, Karang Taruna, PKK, dan organisasi desa.

## Fitur
- Login dan pendaftaran akun melalui Supabase Auth.
- Multi-organisasi dan peran pengguna.
- Dashboard, transaksi pemasukan/pengeluaran, persetujuan transaksi.
- Kas & bank, kegiatan, anggaran, iuran, anggota, laporan, dan audit trail.
- Tampilan responsif untuk ponsel dan komputer.

## Aplikasi
https://kknsadeng3.github.io/SIKADES/

## Konfigurasi Auth
Di Supabase Dashboard → Authentication → URL Configuration, atur Site URL menjadi `https://kknsadeng3.github.io` dan tambahkan Redirect URL `https://kknsadeng3.github.io/SIKADES/`.

Aplikasi hanya menggunakan Supabase publishable key pada browser. Jangan pernah memasukkan service_role/secret key ke repository publik.
