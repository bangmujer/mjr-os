# Installer MJR OS

Permintaan Bang Mujer 2026-12-19: saat flash ROM, pengguna
bisa memilih GApps full atau ringan.

## Pilihan saat instal
1. **Ringan (pico) — bawaan/rekomendasi**
   Play Store + Play Services inti saja. Paling cocok
   RAM 2 GB dan partisi system Y91C.
2. **Full**
   Paket Google lengkap (Gmail, Maps, YouTube, Drive, dll).
   Installer wajib mengecek sisa ruang partisi system dulu;
   bila tidak muat, pilihan ini ditolak dengan penjelasan,
   bukan gagal di tengah jalan. Peringatan RAM/baterai
   ditampilkan sebelum lanjut.
3. **Tanpa Google (vanilla)**
   Tanpa GApps, F-Droid + Aurora Store sebagai toko.
4. **microG** (opsional, fase lanjut)
   Pengganti Play Services yang ringan.

## Cara memilih
- Menu installer di recovery: tombol volume untuk memilih,
  tombol power untuk konfirmasi (sentuh bila recovery
  mendukung).
- Pilihan tersimpan sebagai konfigurasi, dipakai ulang
  saat OTA agar GApps pilihan pengguna selamat saat update
  (addon.d).
- Ganti pilihan sesudah instal: flash ulang paket GApps
  pilihan baru dari recovery, atau menu
  Pengaturan > MJR OS > Paket Google untuk unduh dan
  pasang ulang lewat recovery.

## Pengaman
- Cek arsitektur (arm64/a64) dan versi Android GApps
  cocok dengan GSI sebelum flash.
- Cek sisa ruang partisi system sebelum flash.
- Verifikasi checksum paket sebelum dipasang.
- Bila flash GApps gagal, ROM tetap bisa boot vanilla;
  jangan sampai bootloop karena paket Google.
