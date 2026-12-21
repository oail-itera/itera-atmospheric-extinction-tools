# Itera Simple Atmospheric Extinction and Sky Brightness Measurement Tools

Alat sederhana berbasis browser untuk menentukan **koefisien ekstingsi atmosfer** (metode Bouguer) dan **kecerlangan langit** (mag/arcsec²) dari frame FITS yang sudah dikalibrasi dan diregistrasi, misalnya keluaran Siril (`r_pp_light_xxxxx.fit`).

Dikembangkan oleh Tim Pengembang Itera Simple Atmospheric Extinction and Sky Brightness Measurement Tools di Observatorium Astronomi Itera Lampung (OAIL), Institut Teknologi Sumatera.

![Tampilan utama](docs/screenshot-main.png)

> [!IMPORTANT]
> **Aplikasi ini dibuat untuk dipakai di PC lokal.** Unduh `index.html`, lalu buka langsung di browser di komputer Anda. Tidak perlu instalasi, server, atau akun. Semua file FITS dibaca dan diolah di browser Anda sendiri dan **tidak diunggah ke mana pun**. Aplikasi ini tidak ditujukan untuk di-hosting sebagai layanan web bersama.

---

## Persyaratan

### Komputer dan browser

| Komponen | Kebutuhan |
|---|---|
| Sistem operasi | Windows 10/11, macOS, atau Linux (PC/laptop) |
| Browser | Google Chrome atau Microsoft Edge versi terbaru (disarankan). Firefox versi terbaru juga bisa. |
| Instalasi | Tidak perlu. Cukup satu file `index.html`. |
| Memori (RAM) | 8 GB atau lebih disarankan bila mengolah ratusan frame berukuran besar |
| Layar | Lebar minimal ±1280 px agar tabel dan grafik nyaman dibaca |
| Internet | **Opsional.** Hanya untuk mengambil katalog dari VizieR dan memuat font. Tanpa internet, aplikasi tetap berjalan dengan font bawaan sistem. |

Perangkat seluler (ponsel/tablet) tidak didukung.

### Data masukan

**Wajib:**

- **Frame FITS** yang sudah dikalibrasi (bias/dark/flat) dan diregistrasi ke satu frame referensi. Format yang dibaca: BITPIX 8, 16, 32, −32, dan −64, dengan BZERO/BSCALE.
- **Kamera.** Bisa mono, OSC yang sudah di-debayer (3 bidang warna), atau OSC mentah (CFA, pola Bayer dibaca dari `BAYERPAT`).
- **Keyword header** berikut:
  - `DATE-OBS` (atau `JD`)
  - `EXPTIME`/`EXPOSURE`
  - `FILTER`/`FILTNAME`
- **Rentang airmass yang cukup lebar.** Pengamatan harus mencakup airmass yang berbeda-beda, idealnya ΔX ≥ 1. Contohnya, target diamati sejak tinggi sampai mendekati horizon.

**Sangat disarankan:**

- **WCS (hasil plate solve)**, dari Siril atau ASTAP, di header frame atau sebagai file terpisah.
  - Satu WCS cukup untuk semua frame yang diregistrasi ke referensi yang sama.
  - Dengan WCS, airmass dihitung **per bintang**, bukan satu nilai per frame.
  - WCS juga diperlukan untuk kecerlangan langit.
  - Tanpa WCS, centang "Lanjut tanpa WCS" untuk tetap memproses.
- **Lokasi pengamat** (`SITELAT`/`SITELONG`) dan **koordinat target** (`OBJCTRA`/`OBJCTDEC` atau `RA`/`DEC`). Jika header tidak memuatnya, isi manual di panel "Lokasi, target & airmass". Sebagai alternatif, header `AIRMASS` juga bisa dipakai.

**Opsional (untuk zero-point dan kecerlangan langit):**

- **Katalog bintang.** Pilih salah satu:
  - Gaia DR3 sintetis (B V R I) atau APASS DR9 dari VizieR. Perlu internet.
  - Database bintang **ASTAP** (`.1476`, mis. V50). Bisa offline. Unduh dari situs ASTAP, lalu pilih foldernya lewat tombol "Folder ASTAP".
  - File katalog TSV/CSV sendiri.
- **Data cuaca di header** (mis. dari N.I.N.A.), untuk grafik korelasi: `HUMIDITY`, `AMBTEMP`, `DEWPOINT`, `PRESSURE`, `SKYQUAL`/`MPSAS`, `SKYTEMP`, `CLOUDCVR`, `WINDSPD`, dan lain-lain.

---

## Cara memakai

1. Unduh `index.html` dari halaman [Releases](../../releases). Simpan di folder mana saja di komputer Anda.
2. Klik dua kali file tersebut untuk membukanya di Chrome atau Edge.
3. **Langkah 1 – Folder kerja:** pilih folder berisi frame FITS. Jika ada data dari beberapa malam, pilih malamnya.
4. **Langkah 2 – Filter:** filter terdeteksi otomatis dari header. Bila perlu, atur sistem filter (Johnson–Cousins, LRGB, OSC, atau narrowband) dan sisi meridian.
5. **Katalog & WCS:** WCS dari header terdeteksi otomatis. Jika tidak ada, klik "Muat WCS". Muat katalog bila ingin zero-point dan kecerlangan langit.
6. **Langkah 3:** klik **Tentukan ekstingsi** untuk satu filter, atau **Semua filter**.
7. Periksa hasilnya:
   - tabel ringkasan semua filter
   - grafik k terhadap λ
   - grafik Bouguer
   - tabel frame dan bintang (frame berawan dan bintang variabel ditandai otomatis dan bisa diubah manual)
   - identifikasi bintang katalog
   - kecerlangan langit
8. Unduh hasil sebagai CSV. Hanya frame dan bintang yang dicentang yang ikut diekspor.

![Contoh hasil](docs/screenshot-results.png)

---

## Fitur utama

- **Ekstingsi.** Fit Bouguer gabungan (k bersama, m₀ per bintang) dengan sigma-clipping. Ketidakpastian k dihitung dari regresi rata-rata per frame.
- **Airmass.** Rumus Young (1994), dihitung per bintang dari WCS, atau satu nilai per frame. Bisa juga memakai `AIRMASS` dari header.
- **Fotometri.** Fotometri apertur otomatis dengan radius berbasis FWHM dan langit dari annulus.
- **Pemilihan bintang.** Area pemilihan di tengah frame (default 60%). Bintang bisa dipilih atau dibatalkan dengan klik di pratinjau.
- **Pratinjau.** Autostretch bergaya Siril, dengan zoom dan geser.
- **Meridian.** Pemisahan sebelum/sesudah meridian, dengan peringatan bila terjadi lompatan kecerlangan (meridian flip).
- **Zero-point dan kecerlangan langit.** Dihitung dalam mag/arcsec²; kelas Bortle ditampilkan untuk filter V.
- **Grafik tambahan.** Δm terhadap ketinggian, waktu, kelembapan, dan cuaca.
- **Tampilan.** Latar putih, sehingga tangkapan layar siap ditempel ke laporan.

---

## Batasan

- Dirancang untuk **PC lokal**. Versi yang dibuka di dalam claude.ai tidak dapat mengambil katalog dari VizieR karena dibatasi oleh kebijakan keamanan halaman. Gunakan file `index.html` yang dibuka di komputer Anda.
- Hasil terbaik diperoleh pada malam yang **fotometrik** (cerah stabil). Awan tipis akan menaikkan sebaran residu.
- Panjang gelombang dan pita filter yang ditampilkan adalah **perkiraan** untuk filter umum.
- Kecerlangan langit bergantung pada kualitas kalibrasi (terutama flat) dan kecocokan filter dengan pita katalog.

---

## Atribusi

Aplikasi ini memakai data dan metode dari pihak lain, termasuk:

- Gaia DR3 (ESA/DPAC) dan Gaia Synthetic Photometry Catalogue
- APASS DR9
- Layanan VizieR (CDS, Strasbourg; mirror CfA Harvard)
- Format database bintang ASTAP (Han Kleijn, MPL-2.0). Database tidak disertakan dalam repositori ini.
- Rumus airmass Young (1994) dan algoritma astronomi Meeus (1998)
- Standar FITS dan WCS/SIP

Daftar lengkap dengan rujukan ada di bagian **Atribusi & penghargaan** di dalam aplikasi.

Dikembangkan dengan bantuan Claude Opus 5.5 (Anthropic).

## Lisensi

[MIT](LICENSE) © 2026 Tim Pengembang Itera Simple Atmospheric Extinction and Sky Brightness Measurement Tools, Observatorium Astronomi Itera Lampung, Institut Teknologi Sumatera.
