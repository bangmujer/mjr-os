# Aplikasi Bawaan MJR OS

Prinsip: ringan, tanpa iklan, tanpa tracking, sebisa mungkin
open source. Versi tiap aplikasi dikunci mengikuti versi
Android GSI final dan dites di Y91C sebelum rilis.

## Pilihan utama
| Kategori | Aplikasi | Alasan |
|---|---|---|
| Launcher | Lawnchair | Familiar, ringan, bisa tema teal MJR |
| Launcher hemat | KISS Launcher | Sangat ringan untuk Mode Hemat/Site |
| Keyboard | HeliBoard | Open source, privat, kamus Indonesia |
| Browser | Cromite | Chromium + adblock bawaan |
| Galeri | Fossify Gallery | Ringan, offline, tanpa cloud |
| File manager | Fossify File Manager | Cepat, sederhana |
| Telepon | Fossify Phone | Dual SIM, blokir nomor |
| SMS | Fossify Messages | Ringan, tanpa RCS/chatbot |
| Kontak | Fossify Contacts | Satu keluarga desain |
| Kamera | Open Camera | Kontrol manual, ringan |
| Kalkulator | Fossify Calculator | Ada konverter satuan |
| Jam | Fossify Clock | Alarm, timer, stopwatch |
| Kalender | Fossify Calendar | Lokal, bisa sinkron DAVx5 |
| Catatan | Fossify Notes | Sederhana, offline |
| Musik | Auxio | Pemutar lokal ringan |
| Video | mpv-android | Ringan, format luas |
| PDF | MJ PDF | Pembaca PDF kecil |
| Perekam suara | Fossify Voice Recorder | Sederhana |
| Terminal | Termux | Untuk pengguna lanjut, opsional |
| Toko aplikasi | F-Droid + Aurora Store | Alternatif Play Store |
| Google | GApps pico saja | Play Store + Play Services inti |

## Catatan kompatibilitas
- Cromite versi terbaru mungkin butuh Android lebih baru;
  bila GSI final Android 9, pakai versi Cromite terakhir
  yang mendukungnya atau ganti browser ringan lain.
- GCam Go hanya bila level Camera2 API unit mendukung.
- Termux dan Aurora Store bisa dibuat opsional saat
  setup awal agar ROM tetap ramping.

## Sengaja tidak dibawakan
- Aplikasi Google selain pico (Gmail, Maps, YouTube, dll):
  pasang manual dari Play Store bila perlu
- Browser dan launcher bawaan vendor yang berat/beriklan
- Aplikasi "pembersih" dan "penghemat baterai" pihak ketiga:
  fungsinya digantikan Penjaga RAM MJR OS
