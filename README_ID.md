# Project Glow Up — Android APK

Ini adalah project Android sederhana untuk aplikasi checklist Project Glow Up.

## Cara membuat APK hanya dengan HP
1. Ekstrak ZIP ini di HP menggunakan aplikasi pengelola file.
2. Buat repository baru di GitHub melalui browser: https://github.com/new
3. Upload seluruh isi folder project yang sudah diekstrak ke repository (aktifkan tampilan desktop bila perlu). Pastikan folder `.github/workflows` ikut terunggah.
4. Buka tab **Actions** pada repository dan pilih workflow **Build Project Glow Up APK**.
5. Tekan **Run workflow** jika workflow belum berjalan otomatis.
6. Setelah selesai, buka hasil workflow dan unduh artifact bernama `Project-Glow-Up-debug-apk`.
7. Ekstrak artifact ZIP, lalu instal `app-debug.apk` di Android. Jika Android meminta izin instalasi dari sumber tersebut, ikuti pengaturan keamanan perangkat.

Build membutuhkan koneksi internet. APK ini adalah debug build untuk pemakaian pribadi, bukan rilis Play Store.

## Isi aplikasi
- Checklist harian sesuai jadwal sekolah dan dua sesi kerja.
- Progress harian.
- Status checklist disimpan di penyimpanan lokal aplikasi.
- Reset checklist harian.
- Tampilan pastel pink dan cream.

Catatan: aplikasi saat ini memakai jadwal Senin–Jumat. Sabtu dan Minggu direncanakan sebagai hari recovery.
