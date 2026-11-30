# Panduan Cetak File `.apk` Ujian SAS Kelas VI (Siap Kirim via WhatsApp)

Proyek ini sudah terhubung langsung ke server Google Apps Script Anda:
`https://script.google.com/macros/s/AKfycbzz_IyyH-Z7VgRMv95XHGNJJ-M6zTKtyXs0BVP6pRBvRe5PZCm7xNR9cSlVP9yEI1aGYg/exec`

## Fitur Keamanan di Dalam APK
- **Bebas Error Multi-Akun Android**: Halaman ujian dibuka langsung dari aset internal APK lalu berkomunikasi ke server GAS via API JSON.
- **Kunci Layar (Screen Pinning)**: Tombol *Home* dan *Recent Apps* terkunci saat siswa menyetujui penyematan layar (*Pin App*).
- **Kunci Tombol Back**: Siswa tidak bisa keluar dengan tombol kembali. Untuk keluar, ketuk ikon gembok di kanan bawah lalu masukkan password Guru: **`guru-sas2026`**.
- **Anti-Screenshot & Layar Tetap Menyala**: Mencegah tangkapan layar soal dan menjaga layar HP tidak mati saat membaca soal panjang.

## Cara 1 — Cetak `.apk` Otomatis Tanpa Instal Android Studio (Lewat GitHub, Gratis ~3 Menit)
1. Ekstrak file ZIP ini, lalu unggah seluruh isinya ke repository baru di [GitHub](https://github.com/new) (pastikan folder `.github/workflows/build-apk.yml` ikut terunggah).
2. Buka tab **Actions** di repository GitHub Anda → tunggu proses **Build APK Ujian SAS Kelas VI** selesai (centang hijau ±3 menit).
3. Klik hasil build tersebut, lalu unduh file **`SAS-Kelas6-APK-Siap-Kirim-WA`** di bagian *Artifacts* → ekstrak untuk mendapatkan file **`SAS-Kelas6-SDN-Rantau-Karau-Hilir.apk`** yang langsung bisa Anda kirim ke grup WhatsApp siswa!

## Cara 2 — Build Langsung di Laptop (Jika Sudah Ada Android Studio)
1. Ekstrak ZIP ini lalu buka foldernya di **Android Studio** (*File → Open*).
2. Tunggu *Gradle Sync* selesai, lalu pilih menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. File `.apk` siap kirim WA tersedia di `app/build/outputs/apk/debug/app-debug.apk`.
