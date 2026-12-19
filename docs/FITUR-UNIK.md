# Fitur Unik MJR OS

Fitur pembeda yang jarang/tidak ada di port GSI lain.
Semua tetap harus lolos tes RAM dan baterai Y91C.

## 1. Mode MJR (profil satu ketuk)
Satu ketuk mengganti banyak hal sekaligus:
- **Mode Site**: hemat baterai ekstrem, aplikasi dibekukan,
  root sembunyi, MAC custom aktif, kecerahan rendah,
  jaringan dipaksa hemat
- **Mode Rumah**: performa seimbang, semua aplikasi hidup
- **Mode Game**: profil kencang, blok notifikasi,
  aplikasi latar dibekukan
- **Mode Hemat**: untuk baterai kritis, fungsi inti saja
Profil bisa dijadwalkan mengikuti jam shift.

## 2. Penjaga RAM (anti-lag watchdog)
Memantau aplikasi yang menghabiskan RAM/CPU, memberi
peringatan bahasa Indonesia sederhana, dan membekukan
pelaku otomatis bila pengguna mengizinkan. Ada laporan
"siapa yang bikin HP lemot hari ini".

## 3. Kuota dan dual SIM pintar
- Pelacak kuota per SIM dengan peringatan sebelum habis
- Pindah data otomatis ke SIM lain saat kuota habis
- Kunci jaringan 4G only, info sel dan kekuatan sinyal
  yang mudah dibaca

## 4. Hotspot terkendali
- Batas jumlah klien, filter MAC klien
- Batas kecepatan per klien
- Jadwal hotspot mati otomatis

## 5. Laporan bug ke GitHub satu ketuk
Logcat + dmesg + props + versi ROM dikemas, pengguna
memilih kirim sebagai issue GitHub atau simpan zip.
Data pribadi disaring dulu sebelum kirim.

## 6. Self-healing
- Deteksi bootloop/module bermasalah, matikan module
  terakhir otomatis, masuk rescue mode
- Thermal guard: suhu naik, profil performa turun sendiri
- Storage guard: cache dibersihkan saat ruang kritis

## 7. Keamanan praktis
- PIN umpan membuka ruang kosong, PIN asli membuka ruang utama
- Clipboard sensitif terhapus otomatis
- Penjelasan izin aplikasi dalam bahasa Indonesia sederhana

## 8. Darurat dan lapangan
- Senter SOS (kode Morse), lokasi dikirim via SMS tanpa data
- Mode sinyal lemah: radio dan sinkronisasi diatur hemat
- OTA delta kecil dengan resume, aman di sinyal putus-putus

## Sudah direncanakan sebelumnya (juga pembeda)
- Custom MAC Wi-Fi tembus sistem dari Pengaturan
- Sakelar root ON / sembunyi / OFF dari Pengaturan

## 9. Jaringan Ganda (permintaan Bang Mujer 2026-12-19)
Wi-Fi dan data seluler aktif bersamaan dengan routing
per aplikasi dan failover otomatis, plus hotspot Wi-Fi
termasuk repeater dari Wi-Fi sumber bila driver Y91C
mendukung STA+AP concurrency. Detail: docs/JARINGAN-GANDA.md
