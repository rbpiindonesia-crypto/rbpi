RBPI Single-file + Login (client-side)
================================================

Cara pakai:
1) Buka file index.html di browser modern.
2) Klik tombol 🔐 Login (pojok kanan header).
3) Masuk dengan kredensial berikut:
   - Username: rbpi-admin (alias: admin)
   - Password: RBP1.Ind0nesi@

Catatan keamanan penting:
- Password disimpan sebagai hash SHA-256 di dalam JavaScript:
  dd95eb0697689e5cccdc9d9104061fb377cfa05f641db25032ff24198bc1f0b7
- Skema ini hanya menyembunyikan panel admin pada situs statis.
  Untuk kebutuhan keamanan produksi (multi user, reset password, audit), gunakan layanan Auth (mis. Firebase/Supabase/Auth0) atau proteksi hosting.

Perubahan utama:
- Tombol Login/Logout ditambahkan di header.
- Modal login baru.
- Gerbang (gate) login mencegah akses ke tombol Admin, Panel, Quick Edit,
  dan seluruh aksi CRUD admin hingga berhasil login.
