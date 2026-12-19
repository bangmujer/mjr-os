# Fitur MJR OS

Prinsip: keren boleh, berat jangan. Setiap fitur harus lolos
tes RAM dan baterai di Y91C sebelum masuk rilis stabil.

## Menu Pengaturan > MJR OS
- Custom MAC address Wi-Fi: manual, acak, restore asli,
  terapkan tiap boot
- Sakelar root: ON / sembunyi per aplikasi / OFF
- Profil performa: hemat / seimbang / kencang
- Laporan bug satu tombol (logcat + dmesg + props)

## Keamanan dan privasi
- SELinux enforcing (target rilis stabil)
- Permission manager + App Ops, indikator mic/kamera
- Sakelar sensor mati, firewall per aplikasi
- App lock, ruang privat
- Adblock hosts systemless + Private DNS

## Performa dan baterai
- Debloat total, GApps pico saja
- App freezer + autostart manager
- Charge limit 80/90%, smart charging
- Statistik baterai, wakelock, suhu, RAM
- Mode game: blok notifikasi, profil performa naik

## Kenyamanan
- Double tap to sleep, gesture senter, volume wake
- Screenshot panjang + editor, screen recorder
- Clipboard history, QR scanner bawaan
- Kecepatan jaringan di status bar
- Split screen paksa + floating window selektif
- Dual apps / clone aplikasi
- Rekam panggilan (sesuai aturan setempat)

## Sistem
- OTA updater dari GitHub Releases + changelog
- Backup/restore + rollback satu tombol
- Rescue mode: matikan semua module saat bootloop
- Benchmark bawaan: boot, buka aplikasi, baterai, suhu

## Fase lanjut
- Custom kernel anti-lag (setelah ROM stabil)
- Double tap to wake (tergantung touch driver)
- Audio mod / equalizer, GCam Go (tergantung Camera2 API)
