# Checklist Porting Custom ROM / GSI — Vivo Y91C

Status: ditunda — Bang Mujer masih di site, HP Y91C di rumah,
cek Treble Info + Tentang ponsel pas cuti (2026-12-19).

Target awal: GSI Treble A-only, vanilla atau GApps Go — versi Android
dan arsitektur file-nya BELUM dikunci (lihat gerbang di bawah).
Prinsip: hanya partisi `system` yang diganti. Kernel/boot/vendor/dtbo tetap punya Vivo.
JANGAN flash zip ROM HP lain (Realme C2, Redmi 6, dll.) secara utuh.

## Koreksi penting (2026-12-19, hasil cek ulang)
- Chip Helio P22 memang 64-bit, tapi itu TIDAK membuktikan Android
  bawaannya 64-bit. HP RAM 2 GB seangkatan sering menjalankan
  userspace 32-bit dengan binder 64-bit, yang di dunia GSI disebut
  **a64** (`arm32_binder64`), bukan `arm64`. Salah pilih = GSI tidak boot.
  Jadi arsitektur ditentukan dari unitnya, bukan dari spek chip:
  - `ro.product.cpu.abilist` mengandung `arm64-v8a` -> file `arm64_a...`
  - hanya `armeabi-v7a,armeabi` dan `abilist64` kosong -> file `a64_a...`
- Android 9/10 juga belum tentu boleh: kalau vendor VNDK-nya tidak
  terisolasi penuh (`namespace.default.isolated=false` di
  `/system/etc/ld.config.27.txt`), GSI yang aman hanya seversi
  Android bawaan (8.1). Cek juga `ro.vndk.version` dan `ro.vndk.lite`
  (kalau lite, file GSI-nya varian `vndklite`).
- Cek tanpa PC/root/unlock, bisa dari HP-nya langsung: install
  **Treble Info** (punya hack5, jangan yang lain), screenshot tab
  utama + Details. Itu menjawab Treble, arsitektur, A-only/A/B,
  system-as-root, dan VNDK dalam sekali lihat.
- Paket update resmi vivo berkode sama `PD1818HF_EX_A_...` ada di
  beberapa region dengan nomor versi yang tidak sebanding antar-region
  (mis. 1.21.21 untuk Y91C di Malaysia/Filipina/Bangladesh, 1.22.2
  Hong Kong, 1.72.1 India untuk Y91i berkode sama). Paket itu zip OTA
  untuk recovery, bukan flash file scatter, dan jangan diflash ke unit
  region lain hanya karena kodenya sama. Gunanya buat kita: bahan
  analisis offline pembanding, bukan pengganti dump unit sendiri.

## Testing tanpa install di HP (bisa sebagian)
- [ ] Emulator PC (Android Studio AVD / VM Android-x86): hanya untuk
      cek tampilan, aplikasi, dan rasa ringan/berat ROM.
      TIDAK membuktikan kamera/Wi-Fi/sinyal/touch Y91C akan jalan,
      karena vendor emulator bukan vendor Vivo.
- [ ] Analisis offline di PC (paling berguna sebelum flash):
      unpack system/vendor/boot, cek build.prop, HAL manifest,
      versi VNDK, sepolicy, fstab, overlay, dan ukuran partisi.
- [ ] Tes file GSI yang sama di HP donor Helio P22 (mis. Realme C2):
      membuktikan file GSI sehat, tapi vendor-nya beda dari Vivo.
- [ ] DSU Sideloader TIDAK bisa di Y91C: DSU baru ada di Android 10+
      dan butuh dynamic partitions, Y91C masih Android 8.1.
- Kesimpulan: tidak ada simulator Y91C yang persis. Tes offline
  mengurangi risiko, tapi boot pertama tetap harus di HP-nya,
  makanya backup penuh + rollback wajib siap dulu.
- File yang dikirim ke Scout untuk analisis offline (pas cuti):
  boot.img, recovery.img, vendor.img, system.img, scatter file,
  screenshot Tentang ponsel.
  JANGAN kirim nvram/nvdata/userdata (isi IMEI/data pribadi),
  itu cukup disimpan sendiri untuk backup.

## 0. Syarat berhenti (stop dulu kalau ini belum beres)
- [ ] HP bukan HP utama satu-satunya, atau sudah siap risiko bootloop
- [ ] Baterai di atas 70%
- [ ] Ada PC Windows/Linux + kabel data yang bagus
- [ ] Data penting sudah dibackup ke luar HP
- [ ] Sudah punya firmware stock yang cocok persis dengan build HP ini

## 1. Identifikasi unit (isi dulu, jangan nebak)
- [ ] Model: ______ (contoh: vivo 1820)
- [ ] Versi software/build: ______ (contoh: PD1818HF_EX_...)
- [ ] RAM / storage: ______ GB / ______ GB
- [ ] Android + security patch: ______
- [ ] Status bootloader: terkunci / sudah unlock
- [ ] Status root: belum / sudah (Magisk versi ______)
- [ ] Screenshot Pengaturan > Tentang ponsel disimpan

Cek lewat ADB (USB debugging aktif):
```bash
adb shell getprop ro.product.model
adb shell getprop ro.build.display.id
adb shell getprop ro.board.platform
adb shell getprop ro.product.cpu.abi
adb shell getprop ro.build.version.sdk
adb shell getprop ro.treble.enabled
adb shell getprop ro.vendor.build.version.sdk
adb shell getprop ro.boot.slot_suffix
adb shell getprop ro.build.ab_update
adb shell getprop ro.product.cpu.abilist
adb shell getprop ro.product.cpu.abilist64
adb shell getprop ro.vndk.version
adb shell getprop ro.vndk.lite
adb shell getprop ro.build.system_root_image
adb shell cat /system/etc/ld.config.27.txt
```
Hasil yang diharapkan untuk jalur GSI:
- [ ] `ro.treble.enabled` = true
- [ ] Arsitektur terbaca jelas: `arm64-v8a` di abilist (file `arm64_a...`)
      ATAU hanya armeabi + abilist64 kosong (file `a64_a...`)
- [ ] Tidak ada slot A/B (A-only), dan status system-as-root jelas
- [ ] `namespace.default.isolated` di ld.config tercatat (menentukan
      boleh GSI Android lebih baru atau hanya 8.1)
- [ ] Platform terbaca mt6765 / mt6762 (catat apa adanya)

Kalau `ro.treble.enabled` = false: berhenti, jalur GSI tidak berlaku,
harus porting manual jauh lebih berat.

## 2. Backup penuh (wajib sebelum unlock/flash apa pun)
- [ ] Dump semua partisi (mtkclient / SP Flash Tool / tool servis)
- [ ] File wajib ada: preloader, lk, boot, recovery, odmdtbo,
      vendor, system, cust, persist, proinfo
- [ ] File kritis IMEI/sinyal: nvram, nvdata, protect1, protect2
- [ ] Scatter file MT6765 dari firmware unit ini disimpan
- [ ] Backup disalin ke 2 tempat (PC + flashdisk/cloud)
- [ ] Ukuran tiap file dicek, tidak ada yang 0 byte
- [ ] Catatan: JANGAN pernah format whole flash / erase nvram

## 3. Unlock bootloader
- [ ] OEM unlocking aktif di Developer Options
- [ ] Metode unlock sesuai build/security patch unit ini
      (fastboot bbk unlock_vivo di build lama, atau mtkclient)
- [ ] Sadar: unlock menghapus data
- [ ] Setelah unlock, HP berhasil boot ke stock ROM lagi
- [ ] Status unlock terkonfirmasi (bukan cuma klaim tool)

Kalau unlock gagal di security patch terbaru: berhenti di sini,
jangan paksa flash partisi apa pun.

## 4. Cek partisi dan verity
```bash
adb shell ls -l /dev/block/by-name
fastboot getvar all
```
- [ ] Ada partisi: system, vendor, boot, recovery, userdata, cache
- [ ] Ada/tidak ada partisi vbmeta: ______ (Android 8.1 sering tidak ada)
- [ ] Ukuran partisi system: ______ MB
- [ ] Ukuran file GSI yang akan diflash lebih kecil dari partisi system
- [ ] Rencana nonaktif dm-verity jelas (vbmeta flag / patch boot ramdisk),
      sesuai kondisi unit ini, bukan copy-paste HP lain

## 5. Pilih GSI pertama (sengaja mulai yang ringan)
- [ ] Versi Android mengikuti hasil gerbang VNDK di fase 1:
      isolasi penuh -> mulai Android 9/10; tidak penuh -> 8.1 dulu.
      Jangan langsung 11/12.
- [ ] A-only, arsitektur mengikuti abilist unit ini:
      `arm64_a...` (mis. arm64_avN vanilla / arm64_aoN GApps Go)
      atau `a64_a...` kalau userspace-nya 32-bit binder64
- [ ] Bukan A/B (`..._b...`), bukan arm 32-bit murni;
      varian `vndklite` hanya kalau `ro.vndk.lite` = true
- [ ] Sumber GSI jelas (phh-Treble / LineageOS GSI), checksum cocok
- [ ] File .img hasil ekstrak siap, ukurannya sudah dicek di langkah 4

Donor/referensi kalau nanti porting manual:
- Realme C2 RMX1941 / Oppo A1k CPH1923 (Helio P22, paling dekat)
- Redmi 6 cereus (Helio P22)
- Vivo Y12/Y15/Y17/Y1s (keluarga MT6765, referensi vendor Funtouch)
- Hindari: Y91/Y93/Y95 Snapdragon, Redmi 6A Helio A22

## 6. Flash percobaan pertama
- [ ] Stock ROM masih boot normal sebelum mulai
- [ ] Hanya flash `system` dengan GSI
- [ ] TIDAK menyentuh: preloader, lk, nvram, nvdata, persist, proinfo
- [ ] boot/vendor/odmdtbo tetap stock Vivo
- [ ] Wipe data + cache setelah flash system
- [ ] Boot pertama ditunggu 5-10 menit (jangan panik di logo)
- [ ] Kalau bootloop: catat berhenti di logo / animasi / restart sendiri

## 7. Tes fungsi (catat satu-satu, jangan cuma "work")
- [ ] Layar + touchscreen + kecerahan
- [ ] Wi-Fi
- [ ] Bluetooth
- [ ] Sinyal SIM 1 / SIM 2, data seluler, telepon, SMS
- [ ] IMEI masih ada (*#06#)
- [ ] Kamera belakang / depan, flash
- [ ] Speaker, mic, earpiece, jack audio
- [ ] Sensor: proximity, accelerometer, cahaya
- [ ] Charge + indikator baterai
- [ ] SD card, OTG kalau dipakai
- [ ] Tidur/bangun layar (sleep-wake), tidak restart sendiri
- [ ] Play Store / layanan Google (kalau pakai GApps Go)

## 8. Perbaikan bug
- [ ] Cek pengaturan Phh Treble (kalau GSI phh) sebelum utak-atik lain
- [ ] Ambil log saat bug terjadi: `adb logcat` / `adb shell dmesg`
- [ ] Ubah satu hal dalam satu waktu, catat hasilnya
- [ ] Overlay/props disesuaikan untuk 720x1520 dan RAM 2 GB
- [ ] Root Magisk dipasang TERAKHIR, setelah ROM stabil tanpa root

## 9. Rollback (jalan pulang)
- [ ] Flash ulang system stock dari backup langkah 2
- [ ] Wipe data + cache
- [ ] HP boot ke Funtouch stock lagi
- [ ] IMEI/sinyal/Wi-Fi normal lagi setelah rollback
- [ ] Baru lanjut eksperimen berikutnya setelah rollback terbukti bisa

## 10. Lanjutan (setelah GSI terbukti boot)
- [ ] Port TWRP dari recovery stock unit ini (kernel + ramdisk sendiri,
      fstab dari vendor, resolusi 720x1520) — bukan TWRP HP lain
- [ ] Coba GSI Android 11, bandingkan bug-nya dengan Android 9/10
- [ ] Porting manual dari donor: ambil system saja, samakan VNDK/HAL
      manifest, sepolicy, overlay; vendor tetap Vivo
- [ ] Dokumentasikan build yang berhasil: nama file GSI, versi,
      langkah flash, bug yang tersisa

## 11. Kernel modif anti-lag (fase terakhir, setelah ROM stabil)
Urutan dari paling aman ke paling berisiko:
- [ ] Tahap A tanpa kernel baru: GSI vanilla/GApps Go, debloat,
      animasi 0.5x, batasi background, tuning governor/LMK/zram
      lewat Magisk module (bisa di-rollback gampang)
- [ ] Tahap B patch boot image saja: ramdisk, fstab, props,
      zram size, init tuning — kernel stock tetap
- [ ] Tahap C custom kernel beneran: butuh source kernel mt6765 4.9
      (referensi: xiaomi-mt6765/android_kernel_xiaomi_mt6765),
      defconfig + DTS/DTBO dari boot/odmdtbo unit Y91C sendiri,
      driver display/touch/camera/charger Vivo harus cocok.
      JANGAN flash kernel Redmi 6/Realme C2 utuh ke Y91C.
- [ ] Mod yang masuk akal: zram zstd/lz4 lebih besar, governor
      interactive/schedutil dituning, I/O scheduler, LMK,
      thermal lebih longgar sedikit, HZ 300/1000 (uji baterai)
- [ ] Overclock CPU/GPU tahap paling akhir, naik bertahap,
      pantau suhu; P22 A53 + RAM 2 GB, lag utama dari RAM/eMMC,
      OC tidak menyembuhkan itu dan bikin panas/baterai boros
- [ ] Setiap kernel: backup boot.img sebelumnya, tes boot,
      Wi-Fi/BT/kamera/charge/sleep, baru dipakai harian

## 12. Custom MAC address Wi-Fi di Pengaturan
Desain yang aman (runtime, bisa di-rollback):
- [ ] Menu di Pengaturan (patch Settings GSI / app privileged):
      input MAC manual, tombol acak, tombol restore MAC asli,
      sakelar "terapkan tiap boot"
- [ ] Backend root (Magisk module/service): simpan MAC pilihan,
      terapkan dengan `ip link set dev wlan0 address <mac>`
      saat boot dan tiap Wi-Fi dinyalakan ulang
- [ ] Cegah framework menimpa: matikan randomized MAC per jaringan,
      bila perlu hook/patch WifiVendorHal.setStaMacAddress
      (di Android 10+ randomisasi MAC bisa menimpa setting kita)
- [ ] Validasi MAC: unicast + locally administered
      (digit hex kedua 2/6/A/E), bukan multicast/broadcast,
      tidak bentrok dengan perangkat lain di jaringan yang sama
- [ ] Bukti tembus sistem, bukan cuma tampilan:
      `ip link show wlan0` berubah, daftar klien/DHCP di router
      menunjukkan MAC custom, tetap sama setelah reconnect,
      toggle Wi-Fi, dan reboot
- [ ] MAC hotspot (ap0) itu interface terpisah, urus sendiri
      kalau memang perlu
Opsi permanen (terakhir, berisiko): edit record WIFI di NVRAM
(/nvdata/APCFG/APRDEB/WIFI, MAC di offset 4 sepanjang 6 byte).
Wajib backup file aslinya dulu; salah edit bisa bikin Wi-Fi mati.
Untuk ganti-ganti MAC, jalur runtime di atas jauh lebih aman.

## 13. GApps + wishlist fitur
Keputusan GApps: yang kecil saja, BUKAN full.
- [ ] Pilihan utama: GSI vanilla + GApps pico/core
      (Play Store + Play Services inti saja, sisanya install manual)
- [ ] Alternatif: varian GApps Go (ao) kalau pico masih berat,
      atau microG kalau mau paling ringan tanpa Play Services resmi
- [ ] Arsitektur GApps mengikuti hasil Treble Info (arm64 vs a64),
      versi mengikuti Android GSI yang dipilih
- [ ] Cek sisa ruang partisi system sebelum flash GApps

Wishlist fitur (pilih yang mau, urutan dari gampang ke susah):
Mudah (GSI/Magisk/app):
- [ ] Debloat total + launcher ringan
- [ ] Adblock hosts systemless + Private DNS
- [ ] App freezer + autostart manager
- [ ] Double tap to sleep, gesture senter, volume wake
- [ ] Screenshot panjang + screen recorder
- [ ] Clipboard history
- [ ] Profil performa/baterai per aplikasi
- [ ] Charge limit 80/90% (kalau kernel/HAL mendukung)
Sedang (patch framework/Settings):
- [ ] Custom MAC Wi-Fi (fase 12)
- [ ] Firewall per aplikasi (Wi-Fi/data diblok per app)
- [ ] Sakelar matikan mic/kamera/sensor
- [ ] Dual apps / clone aplikasi
- [ ] Rekam panggilan (cek aturan setempat)
- [ ] Update OTA sendiri dari GitHub Releases
Susah (kernel/HAL, fase terakhir):
- [ ] Custom kernel anti-lag (fase 11)
- [ ] Double tap to wake (butuh dukungan touch driver)
- [ ] DC dimming / reading mode hardware
- [ ] Audio mod (equalizer/gain headphone)
- [ ] GCam Go port (tergantung level Camera2 API)

Catatan: pemilihan wishlist fitur ditunda, dipilih sendiri oleh Bang Mujer pas cuti (2026-12-19).

## 14. Fitur wajib + sakelar root on/off
Wajib ada sebelum ROM dipakai harian:
- [ ] Backup/restore + rollback satu tombol, rescue mode
      (matikan semua module kalau bootloop)
- [ ] OTA updater + changelog + verifikasi checksum,
      GApps pico ikut selamat saat update (addon.d)
- [ ] Permission manager + App Ops, indikator mic/kamera,
      sakelar sensor mati
- [ ] Firewall + statistik data per aplikasi
- [ ] Statistik baterai/wakelock + charge limit
- [ ] Profil performa: hemat / seimbang / kencang
- [ ] Tombol laporan bug: logcat + dmesg + props jadi satu zip
- [ ] SELinux enforcing jadi target, status enkripsi /data jelas
- [ ] Cek Play Integrity apa adanya (attestation hardware
      tidak bisa dipalsukan ROM)

Sakelar root di Pengaturan, 3 mode:
- [ ] Root ON: Magisk normal, izin su per aplikasi
- [ ] Root sembunyi: DenyList untuk aplikasi pilihan
      (banking/e-wallet), root tetap jalan untuk sistem
- [ ] Root OFF sementara: semua izin su dicabut + module mati,
      perlu reboot; fitur yang butuh root saat boot
      (custom MAC, tuning) harus di-whitelist sebagai
      layanan sistem atau ikut mati
- [ ] Root OFF total: uninstall Magisk + restore boot stock,
      benar-benar tanpa root; menyalakan lagi = flash Magisk
      ulang lewat recovery/fastboot
Catatan: sakelar di Pengaturan mengotomatiskan mode di atas,
tapi root tidak bisa hilang total hanya dari sakelar selama
boot image masih ter-patch Magisk.

## 15. Identitas ROM + aplikasi bawaan + pipeline build
- [ ] Nama ROM + logo + bootanimation + wallpaper bawaan
- [ ] Nomor versi sendiri (mis. 1.0.0) + changelog tiap rilis
- [ ] Aplikasi bawaan ringan, dipilih satu-satu:
      launcher, keyboard, browser, galeri, file manager,
      dialer/SMS, kamera, kalkulator, catatan, terminal
- [ ] Bahasa Indonesia + zona waktu + APN operator Indonesia
      jadi bawaan, dual SIM dan VoLTE/IMS dites khusus
- [ ] Face unlock bawaan Funtouch: cek masih bisa dipertahankan
      di GSI atau hilang (jangan dijanjikan sebelum dites)
- [ ] Mode game: blok notifikasi, profil performa naik,
      kecerahan dan sentuhan diprioritaskan
- [ ] Split screen paksa + floating window untuk aplikasi
      yang mendukung (RAM 2 GB, jangan dipaksa semua)
- [ ] Repo GitHub sendiri: device tree, script build,
      GitHub Actions build otomatis, rilis + OTA dari sana
- [ ] Kanal rilis: beta (tes sendiri) dan stabil (harian),
      jangan campur
- [ ] Benchmark sebelum/sesudah: waktu boot, buka aplikasi,
      baterai semalam, suhu saat dipakai lama

Usulan nama ROM (belum dipilih, cek bentrok nama sekilas 2026-12-19):
1. MujerOS — personal Bang Mujer, tagline "HP lama, napas baru"
2. BangkitOS — HP tua bangkit lagi
3. FajarOS — fajar dari timur, awal baru
4. LincahOS / EntengOS — fokus ringan anti-lag
5. GaspolOS — gaya bro, santai tapi ngegas
6. ScoutOS — dari nama Scout
7. KentangOS — lucu dan jujur, tapi kurang serius buat rilis publik
Codename rilis bisa pakai tema alam: 1.0 Fajar, 1.1 Bara, 1.2 Senja.

Usulan nama ROM gelombang 2 (belum dipilih):
- Serius: ArunikaOS (cahaya pagi), SagaraOS (laut),
  LenteraOS, CakraOS, WiraOS, TangguhOS
- Santai/gaya bro: SatSetOS, AdemOS (anti panas),
  LancarOS, GesitOS, NgebutOS, AwetOS
- Alam: BayuOS (angin), OmbakOS, RimbaOS, BaraOS, MentariOS
Hindari: KiranaOS (sudah ada proyek Linux), Nusantara
(sudah ada NusantaraProject ROM).

NAMA ROM DIPILIH Bang Mujer 2026-12-19: SatSetOS
- Tagline usulan: "HP lama, sat-set lagi."
- Rilis pertama: SatSetOS 1.0 Fajar untuk Vivo Y91C
- Nama file rilis: satsetos-1.0.0-y91c-YYYYMMDD.zip
- Repo usulan: bangmujer/satsetos
- Properti build: ro.satset.version, ro.satset.codename,
  tampil di Tentang ponsel + menu Pengaturan > SatSetOS
  (custom MAC, sakelar root, profil performa, laporan bug)
- Konsep logo: huruf S miring dengan garis kecepatan,
  bootanimation singkat (jangan berat, HP RAM 2 GB)

PERUBAHAN NAMA 2026-12-19: SatSetOS diganti jadi MJR OS
(keputusan Bang Mujer, menggantikan pilihan SatSetOS di atas).
- Tulisannya: MJR OS (singkatan dari Mujer)
- Tagline usulan: "HP lama, sat-set lagi." tetap dipakai
- Rilis pertama: MJR OS 1.0 Fajar untuk Vivo Y91C
- Nama file rilis: mjros-1.0.0-y91c-YYYYMMDD.zip
- Repo usulan: bangmujer/mjr-os
- Properti build: ro.mjr.version, ro.mjr.codename
- Menu khas: Pengaturan > MJR OS
  (custom MAC, sakelar root, profil performa, laporan bug)
- Konsep logo: monogram MJR tegas, bootanimation singkat

LOGO MJR OS DIPILIH Bang Mujer 2026-12-19: konsep 1,
monogram MJR teal-putih dibelah garis kecepatan.
- Warna khas ROM: teal/cyan di atas hitam
- Konsep tersimpan: workspace/your_files/mjr-os-logo-konsep1.png
- Nanti digambar ulang jadi vektor (SVG) sebelum rilis,
  dipakai untuk bootanimation, Tentang ponsel, repo, OTA
- Konsep 2 (gunung+matahari oranye) jadi kandidat
  wallpaper bawaan rilis 1.0 Fajar
