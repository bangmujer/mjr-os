# Jaringan Ganda MJR OS

Menu: Pengaturan > MJR OS > Jaringan Ganda

## 1. Wi-Fi + data seluler bersamaan
- Data seluler tetap aktif saat Wi-Fi terhubung
  (mobile data always active)
- Routing per aplikasi: aplikasi pilihan lewat data,
  sisanya lewat Wi-Fi, atau sebaliknya
  (mis. banking lewat data, download lewat Wi-Fi)
- Failover otomatis: Wi-Fi putus, koneksi pindah ke data
  tanpa menunggu lama
- Batas pemakaian data untuk mode ganda agar kuota aman
- Statistik kecepatan dan pemakaian kedua jalur

Catatan jujur: ini membagi aplikasi/koneksi ke dua jalur,
bukan menggabungkan kecepatan jadi satu untuk satu download.
Penggabungan kecepatan sejati (bonding) butuh server VPN
perantara; itu opsi terpisah, bukan bawaan.

Implementasi: policy routing per UID di framework/kernel
(root), bukan VPN lokal, agar slot VPN tetap bebas.

## 2. Hotspot Wi-Fi
- Hotspot dari data seluler (standar)
- Hotspot dari Wi-Fi yang sedang terhubung (repeater /
  Wi-Fi sharing): HP tetap terhubung ke Wi-Fi sumber
  sambil menyebarkan hotspot sendiri
- Pilihan upstream hotspot: Wi-Fi atau data seluler
- Batas klien, filter MAC, batas kecepatan per klien,
  jadwal mati otomatis (lihat FITUR-UNIK.md)

## Syarat hardware yang harus dibuktikan di unit Y91C
Hotspot sambil terhubung Wi-Fi butuh dukungan STA+AP
concurrency di chip/driver Wi-Fi. Android mendukungnya
sejak Android 9, tetapi hanya bila HAL dan driver
menyediakan dua interface (wlan0 + wlan1/ap0).
Y91C kemungkinan Wi-Fi 2.4 GHz single-band, jadi bila
bisa pun repeater berbagi kanal yang sama dan kecepatan
klien turun. Ini wajib dites di unit asli pas cuti:
cek interface yang muncul saat hotspot dinyalakan dan
kombinasi interface yang didukung driver.

Bila driver tidak mendukung, fallback:
- Hotspot dari data sambil Wi-Fi tetap untuk HP sendiri
  (routing terpisah), atau
- USB/Bluetooth tethering dari Wi-Fi

## Keputusan Bang Mujer 2026-12-19
Fallback di atas bukan cadangan kelas dua: hotspot dari data
sambil Wi-Fi tetap dipakai HP sendiri, dan tethering
USB/Bluetooth dari Wi-Fi, adalah fitur dasar yang wajib ada.
Repeater Wi-Fi-ke-Wi-Fi adalah bonus bila driver mendukung.
Jadi apa pun hasil tes driver pas cuti, pengguna tetap dapat
hotspot dan koneksi ganda yang jalan.
