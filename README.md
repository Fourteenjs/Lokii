# Absensi PT BIQTN — Demo Terpusat (Supabase)

Website absensi PT. Babul Ikhlas Quantum Tech Nusantara.
UI masih sederhana, akan diubah lebih bagus sesuai arahan Imam.
Live: https://fourteenjs.github.io/Lokii/

## Fitur
- Login karyawan + admin (akun demo tertera di halaman login)
- GPS aktif otomatis (watchPosition): koordinat pengguna, akurasi, dan jarak
  ke kantor tampil live. Absen hanya bisa disimpan bila jarak <= 25 m dari
  titik kantor 0.4789727273873235, 101.40861254910422.
  Mode tes lokasi hanya untuk contoh, berlabel jelas.
- Foto wajah wajib dari kamera langsung di halaman (getUserMedia).
  Tidak ada pilihan dari galeri.
- Jam absen dari server (created_at Supabase) + status telat (lewat 08.00) /
  pulang cepat (sebelum 16.00), jam kerja Senin–Jumat 08.00–16.00 WIB
- Pengajuan cuti/izin/sakit tersimpan di server, admin setujui/tolak
- Rekap harian hadir vs tidak hadir, rekap bulanan, unduh laporan CSV —
  semua membaca dari database Supabase, lintas perangkat
- Kelola karyawan (tambah/hapus) di tabel employees, upload logo (cache lokal)

## Backend
Supabase Free, project `absensi-pt-biqtn` (Singapore):
https://zonywgvfhkwkaqtfmqyz.supabase.co
Tabel: employees, attendance, leave_requests, settings.
Website memakai publishable/anon key saja (memang untuk browser).
Foto selfie dicoba diunggah ke bucket Storage `selfie`; bila bucket/policy
belum tersedia, foto terkompresi disimpan di kolom `photo_url` sebagai fallback.

## Batasan keamanan (jujur)
Login masih akun demo di sisi website dan kebijakan RLS masih longgar
(demo terpusat). Belum layak untuk data karyawan asli yang sensitif sebelum
pindah ke Supabase Auth per pengguna dengan RLS ketat. Supabase Free juga
bisa auto-pause bila lama tidak dipakai (data aman, tinggal resume) dan tidak
ada backup otomatis — ekspor CSV berkala jadi backup.
