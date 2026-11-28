# Judi Guard Android

Aplikasi sederhana untuk membaca teks dalam gambar dengan OCR dan menandai kata kunci yang mungkin terkait perjudian.

## Build APK lewat GitHub
1. Upload seluruh isi folder proyek ini ke repository GitHub (termasuk folder `.github`).
2. Pastikan file workflow ada di `.github/workflows/android.yml`.
3. Buka tab Actions dan pilih `Build Judi Guard APK`.
4. Tekan `Run workflow` (atau push ke branch main).
5. Setelah selesai, buka hasil workflow dan unduh artifact `JUDI-GUARD-APK`.
6. Ekstrak ZIP artifact; file di dalamnya bernama `app-debug.apk`.

## Catatan
- APK ini versi debug untuk uji coba, bukan rilis Play Store.
- OCR memerlukan internet untuk memuat Tesseract.js dari CDN.
- Hasil berbasis kata kunci bisa keliru; bukan penentu otomatis bahwa seseorang berjudi.
