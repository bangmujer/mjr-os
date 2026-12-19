# MJR OS

**HP lama, sat-set lagi.**

MJR OS adalah custom ROM ringan untuk **Vivo Y91C** (Helio P22),
dibangun dari jalur GSI Treble dengan kernel, boot, dan vendor
bawaan Vivo dipertahankan. Tujuannya sederhana: HP lama yang
sudah ditinggal pabrikan jadi ringan, bersih, dan enak dipakai lagi.

## Status

Proyek dalam tahap persiapan. Rilis pertama yang direncanakan:
**MJR OS 1.0 Fajar**.

Belum ada build yang bisa di-flash. Jangan flash apa pun dari
repo ini sebelum rilis resmi diumumkan di halaman Releases.

## Rencana fitur

- GSI ringan + GApps pico (Play Store dan Play Services inti saja)
- Menu khas **Pengaturan > MJR OS**:
  - Custom MAC address Wi-Fi (manual, acak, restore asli)
  - Sakelar root: ON / sembunyi per aplikasi / OFF
  - Profil performa: hemat / seimbang / kencang
  - Laporan bug satu tombol (logcat + dmesg + props)
- Debloat total, launcher dan aplikasi bawaan ringan
- Firewall dan statistik data per aplikasi
- OTA updater dari GitHub Releases
- Tuning anti-lag, custom kernel sebagai fase terakhir

## Struktur repo

- `device/y91c/` — device tree dan konfigurasi Vivo Y91C
- `kernel/` — catatan dan patch kernel
- `tools/` — script build dan utilitas
- `branding/` — logo dan aset visual
- `docs/` — checklist porting dan dokumentasi

## Peringatan

Flashing custom ROM berisiko bootloop dan menghilangkan garansi.
Backup penuh (termasuk nvram/nvdata) wajib sebelum mencoba apa pun.

Lihat juga: [Daftar fitur](docs/FITUR.md) dan [Keamanan: SELinux dan enkripsi](docs/KEAMANAN.md).
