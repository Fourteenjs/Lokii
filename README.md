# Absensi PT BIQTN — Terpusat (Supabase)

Website absensi PT. Babul Ikhlas Quantum Tech Nusantara.
Live: https://fourteenjs.github.io/Lokii/

## Akun
- Admin: username `admin`, password `admin123` (sementara).
- Karyawan: hanya bisa ditambahkan oleh admin dari dashboard
  (nama, username, password). Password disimpan ter-hash SHA-256
  di kolom `employees.password_hash`, tidak dalam bentuk polos.
  Tidak ada akun demo karyawan.

## UI Admin (dashboard pemantauan)
Admin hanya mengecek data — tanpa tombol absen/GPS/kamera:
- Ringkasan tanggal terpilih: total karyawan, sudah absen, belum absen, telat
- Daftar absensi semua karyawan: foto, jam, status, jarak, keterangan
  cuti/izin/sakit; filter tanggal + pencarian nama
- Cetak/unduh laporan Harian, Mingguan (Senin–Minggu), Bulanan
  dalam format Excel (.xls), Word (.doc), dan PDF (dialog cetak browser)
- Persetujuan cuti/izin/sakit
- Kelola karyawan (tambah/hapus), upload logo (cache lokal)

## UI Karyawan
- Absen cukup SATU kali per hari (tombol "Absen"); bila sudah absen,
  tampil keterangan beserta jamnya. Telat bila lewat 08.00 WIB.
- GPS aktif otomatis (watchPosition akurasi tinggi): status GPS jelas
  (mencari/aktif/izin ditolak), koordinat + akurasi + jarak live,
  posisi basi (>30 detik) tidak dianggap live, tombol absen hanya aktif
  bila posisi segar dan jarak <= 25 m dari titik kantor
  0.4789727273873235, 101.40861254910422.
  Mode tes lokasi hanya untuk contoh, berlabel jelas.
- Foto wajah wajib dari kamera langsung (getUserMedia), arah asli
  tidak terbalik, tidak ada pilihan dari galeri.
- Jam absen dari server (created_at Supabase).
- Pengajuan cuti/izin/sakit + riwayat absen sendiri.

## Backend
Supabase Free, project `absensi-pt-biqtn` (Singapore):
https://zonywgvfhkwkaqtfmqyz.supabase.co
Tabel: employees (termasuk password_hash), attendance, leave_requests, settings.
Website memakai publishable/anon key saja (memang untuk browser).
Foto selfie dicoba diunggah ke bucket Storage `selfie`; bila bucket/policy
belum tersedia, foto terkompresi disimpan di kolom `photo_url` sebagai fallback.

## Batasan keamanan (jujur)
Login admin masih tetap (admin/admin123) dan kebijakan RLS masih longgar
(demo terpusat) — hash password karyawan bisa dibaca lewat API publik.
Belum layak untuk data karyawan asli yang sensitif sebelum pindah ke
Supabase Auth per pengguna dengan RLS ketat. Supabase Free juga bisa
auto-pause bila lama tidak dipakai (data aman, tinggal resume) dan tidak
ada backup otomatis — ekspor laporan berkala jadi backup.
