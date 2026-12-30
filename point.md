# Catatan Diskusi — DEKALI 12 Launcher
Diperbarui: 30 Desember 2026. Untuk lanjut di akun lain: unggah file ini + ZIP.

## Permintaan
- Launcher Android mirip Android 12 Pixel; package com.dekali.launcher, v1.0, developer DEKALI.
- Tanpa root, bisa jadi launcher default, Android 8.0–16, ringan untuk RAM 2 GB / penyimpanan 16 GB.
- Home (wallpaper, jam, tanggal, cuaca, search bar, dock), app drawer, panel quick settings, pengaturan.
- Dark/Light, warna Material You, bentuk & ukuran ikon, sembunyikan aplikasi, gesture, animasi.
- Output: proyek Android Studio lengkap dalam DEKALI-12-Launcher.zip + petunjuk build. Tanpa iklan/library berat.

## Keputusan teknis
- Java, tanpa library, UI dibuat lewat kode, GridView, SharedPreferences.
- minSdk 26, targetSdk 35, AGP 8.5.2, Gradle 8.7, build lewat GitHub Actions / Android Studio.

## Status
- Source + ZIP selesai. APK BELUM di-build atau diuji.
- Batasan: Wi-Fi/Bluetooth/Pesawat hanya membuka setelan; kecerahan hanya layar launcher;
  cuaca hanya tautan pencarian; notifikasi tidak ditampilkan.

## Langkah berikutnya
- Build di GitHub, uji di HP, kirim log error bila gagal.
- Opsional: cuaca asli, daftar notifikasi (perlu izin akses notifikasi).
