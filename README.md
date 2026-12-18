# SiPustaka Flutter Offline — Modul 13 Praktikum

Aplikasi melanjutkan [Flutter Modul 12](https://github.com/Dimas-Situmorang/modul12-praktikum-sipustaka) dan [REST API SiPustaka Modul 11](https://github.com/Dimas-Situmorang/modul11-praktikum-sipustaka). SQLite menyimpan cache buku, peminjaman, sesi, dan preferensi tema.

## Menjalankan

1. Jalankan backend SiPustaka Modul 11 pada port 8000.
2. Jalankan `flutter pub get` lalu `flutter run`.
3. Emulator Android memakai `http://10.0.2.2:8000/api`.

Saat offline, aplikasi menampilkan cache yang tersimpan. Setelah koneksi tersedia, aplikasi mengambil data API terbaru dan memperbarui cache.
