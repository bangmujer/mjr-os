# Keamanan MJR OS: SELinux dan Enkripsi

## SELinux
SELinux adalah lapisan izin kernel: tiap proses dan file
punya label, kernel menolak akses yang tidak diizinkan policy.

- **Enforcing**: pelanggaran diblokir. Ini mode aman dan
  target MJR OS untuk rilis stabil.
- **Permissive**: pelanggaran hanya dicatat, tidak diblokir.
  Berguna saat debugging porting, tidak aman untuk harian.

Kalau fitur rusak karena SELinux, perbaikannya adalah
memperbaiki policy, bukan mematikan SELinux selamanya.

## Enkripsi data (encrypted vs decrypted)
- **Encrypted**: /data terenkripsi (FDE lama atau FBE per file).
  HP hilang/dicuri, data tidak bisa dibaca tanpa PIN/password.
  Kekurangan: recovery/TWRP sulit membaca /data untuk backup,
  dan di hardware tua enkripsi bisa menambah beban I/O.
- **Decrypted**: /data tidak terenkripsi. Backup/restore di
  recovery gampang, flashing lebih bebas, I/O sedikit lebih
  ringan. Kekurangan: siapa pun yang pegang HP dan masuk
  recovery bisa membaca data.

Pindah encrypted <-> decrypted hampir selalu butuh format data,
jadi ini keputusan di awal instal, bukan sakelar harian.

## Rencana MJR OS
- SELinux enforcing untuk rilis stabil; permissive hanya
  sementara saat debugging, dengan catatan terbuka di changelog.
- Status enkripsi unit Y91C dicek dulu pas cuti (FDE/FBE,
  ro.crypto.state) sebelum memutuskan dipertahankan atau
  decrypted, dengan trade-off di atas dijelaskan ke pengguna.
