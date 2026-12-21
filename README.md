# Absensi Online — Contoh/Demo

Contoh bentuk website absensi untuk PT. Babul Ikhlas Quantum Tech Nusantara.
UI masih sederhana, akan diubah lebih bagus sesuai arahan Imam.

## Fitur contoh
- Login karyawan + admin (akun demo tertera di halaman login)
- Absen masuk/pulang dengan GPS browser + cek radius 100 m dari kantor
  (0.478987, 101.408666), mode tes lokasi untuk mencoba dari mana saja
- Foto selfie dari kamera langsung (fallback kamera HP)
- Jam absen + status telat (lewat 08.00) / pulang cepat (sebelum 16.00),
  jam kerja Senin–Jumat 08.00–16.00 WIB
- Pengajuan cuti/izin/sakit, admin setujui/tolak
- Rekap harian hadir vs tidak hadir, rekap bulanan, unduh laporan CSV
- Kelola karyawan (tambah/hapus), upload logo

## Batasan contoh
Data tersimpan di localStorage browser masing-masing perangkat, belum
terhubung ke database server. Versi asli direncanakan memakai Supabase
(database online) + hosting gratis permanen.
