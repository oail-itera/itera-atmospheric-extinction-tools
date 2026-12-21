# Changelog

## v1.0.0 – 2026-12-21

Rilis pertama.

- Koefisien ekstingsi (metode Bouguer) dari frame FITS teregistrasi. Mendukung banyak filter (BVRI, LRGB, OSC, narrowband).
- Airmass per bintang dari WCS (Young 1994), dengan pilihan satu nilai per frame atau `AIRMASS` dari header.
- Daftar periksa kesiapan sebelum proses: frame, WCS, dan katalog. WCS dideteksi otomatis dari header.
- Fotometri apertur otomatis dan area pemilihan di tengah frame. Frame berawan dan bintang variabel ditandai otomatis.
- Pemisahan sebelum dan sesudah meridian.
- Zero-point dan kecerlangan langit (mag/arcsec²) dengan katalog Gaia DR3 sintetis atau APASS DR9 dari VizieR, database ASTAP, atau file katalog sendiri.
- Grafik k terhadap λ, grafik Bouguer, Δm terhadap ketinggian, waktu, kelembapan, dan cuaca.
- Ekspor CSV untuk frame, bintang, identifikasi katalog, dan ringkasan semua filter.
- Pemberitahuan di aplikasi bahwa alat ini untuk dipakai di PC lokal.
