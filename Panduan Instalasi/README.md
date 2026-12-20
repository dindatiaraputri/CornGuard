# CornGuard

**Smart Detection for Healthy Corn** — aplikasi untuk deteksi dini penyakit daun jagung dari satu foto. Aplikasi menandai bagian daun yang terserang dengan kotak (bounding box) dan memberi rekomendasi penanganan.

- Web: https://cornguard.iet-polinela.my.id
- Aplikasi Android (APK): https://drive.google.com/drive/folders/1N8O1yLITz-DnpBtc0KA-04AwNiZhmQHp?usp=drive_link

## Pilih cara memakai

| Perangkat | Cara |
|---|---|
| Android | Pasang APK dari Google Drive (lihat bagian Android) |
| iPhone / iPad | Buka versi web di Safari. File APK tidak bisa dipasang di iOS |
| Laptop / PC | Buka versi web di browser |

## Pasang di Android (APK)

1. Buka tautan Google Drive di atas dari HP Android.
2. Unduh berkas APK CornGuard (ukuran sekitar 52 MB, pastikan kuota atau Wi-Fi cukup).
3. Buka berkas yang sudah diunduh. Jika muncul peringatan, izinkan **Instal aplikasi tidak dikenal** untuk browser atau aplikasi file manager yang kamu pakai. Lokasi menunya berbeda di tiap merek HP, biasanya di Pengaturan, bagian Keamanan atau Aplikasi.
4. Jika muncul peringatan Play Protect, pilih **Tetap instal**. Peringatan ini muncul karena aplikasi dipasang di luar Play Store.
5. Setelah terpasang, buka **CornGuard**.

Aplikasi sudah diuji di Samsung A16 dan Vivo Y20.

## Pakai lewat web (tanpa instalasi)

1. Buka https://cornguard.iet-polinela.my.id di browser.
2. Di Chrome, kamu bisa menekan tombol **Install** di address bar agar CornGuard muncul sebagai aplikasi di perangkat.

## Cara menggunakan

1. **Daftar** akun, lalu **Masuk** dengan username dan password.
2. Di Beranda, tekan **Mulai Diagnosis**.
3. Ambil foto daun jagung dari kamera atau pilih dari galeri.
4. Lihat hasil: nama penyakit, tingkat keyakinan model, dan kotak penanda pada bagian daun yang terserang.
5. Baca **Rekomendasi Penanganan** (obat dan semprot, serta perawatan di lahan).
6. Buka menu **Riwayat** untuk melihat hasil pemeriksaan sebelumnya. Hasil bisa dicari berdasarkan nama penyakit atau tanggal.

Penyakit yang dikenali: Bulai (Downy Mildew), Hawar daun (Blight), Karat daun (Common Rust), Bercak daun kelabu (Gray Leaf Spot), dan daun sehat.

### Tips foto agar hasil lebih baik

- Foto dari dekat dan pastikan daun terlihat jelas.
- Gunakan cahaya yang cukup, hindari foto yang gelap atau buram.
- Satu foto fokus ke satu bagian daun yang diduga sakit.

## Masalah umum

| Masalah | Solusi |
|---|---|
| APK tidak bisa dibuka atau dipasang | Izinkan instal aplikasi tidak dikenal (langkah 3), lalu coba lagi. |
| Peringatan Play Protect | Pilih **Tetap instal** (langkah 4). |
| Gagal login atau data riwayat tidak muncul | Pastikan koneksi internet aktif, lalu masuk ulang. |
| Kotak rekomendasi penanganan kosong | Data rekomendasi di server belum terisi. Hubungi pengembang. |
| Foto non-jagung terdeteksi sebagai penyakit | Keterbatasan model saat ini. Pastikan foto yang dikirim adalah daun jagung. |

## Keterbatasan

- Model dilatih untuk daun jagung. Foto non-jagung bisa terdeteksi sebagai penyakit.
- Hasil aplikasi adalah alat bantu identifikasi awal, bukan diagnosis akhir.

---

## Arsitektur singkat

```
Flutter app (Android / Web)
        │  HTTPS + JWT
        ▼
Django REST API  ──►  AI pipeline (MobileNet screening → YOLO bounding box)
        │
        ▼
PostgreSQL (cornguard_db)
```