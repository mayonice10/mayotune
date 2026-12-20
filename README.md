# mayotune (マ) — Offline Local Music Player

Pemutar musik lokal offline bergaya Retro Cassette Deck & Material You.

## Cara Build APK Otomatis via GitHub Actions (Tanpa Install Android Studio di Laptop)

1. Buat repository baru di GitHub (misalnya `mayotune`).
2. Upload seluruh isi folder ini (termasuk folder tersembunyi `.github/workflows/build-apk.yml`) ke repository tersebut.
3. Buka tab **Actions** di repository GitHub Anda -> pilih workflow **Build mayotune APK** (akan jalan otomatis saat upload/push, atau klik **Run workflow**).
4. Setelah selesai (centang hijau ±2-3 menit), gulir ke bawah ke bagian **Artifacts** dan unduh **`mayotune-debug-apk`**.
5. Ekstrak file ZIP tersebut dan install `app-debug.apk` di HP Android Anda.

## Cara Install Cepat Tanpa Build APK (PWA)

Jika repository GitHub diaktifkan **GitHub Pages** (`Settings` -> `Pages` -> `Deploy from a branch: main`), buka link GitHub Pages di Chrome Android lalu pilih **Tambahkan ke Layar Utama (Install App)**.
