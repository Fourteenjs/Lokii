# Absensi PT BIQTN — Contoh/Demo

Contoh bentuk website absensi PT. Babul Ikhlas Quantum Tech Nusantara.
UI masih sederhana, akan diubah lebih bagus sesuai arahan Imam.
Live: https://fourteenjs.github.io/Lokii/

## Fitur contoh
- Login karyawan + admin (akun demo tertera di halaman login)
- GPS aktif otomatis (watchPosition): koordinat pengguna, akurasi, dan jarak
  ke kantor tampil live. Absen hanya bisa disimpan bila jarak <= 25 m dari
  titik kantor 0.4789727273873235, 101.40861254910422.
  Mode tes lokasi hanya untuk contoh, berlabel jelas.
- Foto wajah wajib dari kamera langsung di halaman (getUserMedia).
  Tidak ada pilihan dari galeri.
- Jam absen + status telat (lewat 08.00) / pulang cepat (sebelum 16.00),
  jam kerja Senin–Jumat 08.00–16.00 WIB
- Pengajuan cuti/izin/sakit, admin setujui/tolak
- Rekap harian hadir vs tidak hadir, rekap bulanan, unduh laporan CSV
- Kelola karyawan (tambah/hapus), upload logo

## Batasan contoh
Data tersimpan di localStorage browser masing-masing perangkat, belum
terhubung ke database server. Versi asli direncanakan memakai Supabase
(database online) + hosting gratis permanen.
