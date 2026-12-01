# KOREKSI LJK OTOMATIS
Web app statis, siap diunggah ke GitHub Pages. Bahasa Indonesia, mobile-friendly.

## Cara pakai
1. Unggah folder/file proyek ini ke repositori GitHub.
2. Pada Settings > Pages, pilih deploy dari branch utama (root).
3. Buka URL Pages.
4. Cetak template dari menu **Template LJK**. Gunakan A4 portrait dan skala 100%.
5. Foto atau unggah LJK; gunakan isian jawaban untuk memasukkan hasil yang dibaca, lalu simpan dan verifikasi pada tab Hasil.

## Catatan batasan prototipe
Versi ini adalah prototipe workflow penilaian dan administrasi. **Pembacaan silang otomatis per area, deteksi marker berbasis computer vision yang tangguh, crop/perspective warp, dan overlay posisi silang belum diimplementasikan.** Analisis marker hanya pemeriksaan heuristik, dan input jawaban untuk penilaian masih manual. Foto yang miring atau LJK berbeda dari template dapat menyebabkan hasil salah. Verifikasi jawaban sebelum menggunakan nilai.

Data tersimpan di browser perangkat (localStorage). Ekspor hasil CSV. Tidak ada server atau sinkronisasi ant perangkat. Kamera/senter memerlukan HTTPS dan dukungan perangkat/browser.
