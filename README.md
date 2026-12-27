# Itera Simple Atmospheric Extinction and Sky Brightness Measurement Tools

Alat sederhana berbasis browser untuk menentukan **koefisien ekstingsi atmosfer** (metode Bouguer) dan **kecerlangan langit** (mag/arcsec²) dari frame FITS yang sudah dikalibrasi dan diregistrasi, misalnya keluaran Siril (`r_pp_light_xxxxx.fit`).

Dikembangkan oleh Tim Pengembang Itera Simple Atmospheric Extinction and Sky Brightness Measurement Tools di Observatorium Astronomi Itera Lampung (OAIL), Institut Teknologi Sumatera.

**▶ Buka aplikasi: <https://oail-itera.github.io/itera-atmospheric-extinction-tools/>**  
**⬇ Versi offline: unduh `index.html` dari [Releases](https://github.com/oail-itera/itera-atmospheric-extinction-tools/releases)**

![Tampilan utama](docs/screenshot-main.png)

> [!IMPORTANT]
> **Data Anda tetap di komputer Anda.** Aplikasi ini berjalan sepenuhnya di browser, baik saat dibuka dari GitHub Pages maupun dari file `index.html` offline. File FITS yang Anda pilih dibaca dan diolah secara lokal dan **tidak diunggah ke mana pun**. Lihat [Privasi](#privasi).

---

## Dua cara memakai

| | Online (GitHub Pages) | Offline (file `index.html`) |
|---|---|---|
| Cara membuka | Buka <https://oail-itera.github.io/itera-atmospheric-extinction-tools/> | Unduh `index.html` dari Releases, lalu klik dua kali |
| Instalasi | Tidak perlu | Tidak perlu |
| Internet | Perlu untuk membuka halaman | Tidak perlu, kecuali untuk VizieR |
| Katalog VizieR | Bisa | Bisa, bila ada internet |
| Katalog ASTAP / file sendiri | Bisa | Bisa |
| Pengolahan data FITS | Di browser Anda (lokal) | Di browser Anda (lokal) |

Versi offline cocok untuk dipakai di observatorium tanpa koneksi internet, atau bila Anda ingin memastikan versi aplikasi tidak berubah.

---

## Persyaratan

### Komputer dan browser

| Komponen | Kebutuhan |
|---|---|
| Sistem operasi | Windows 10/11, macOS, atau Linux (PC/laptop) |
| Browser | Google Chrome atau Microsoft Edge versi terbaru (disarankan). Firefox versi terbaru juga bisa. |
| Instalasi | Tidak perlu |
| Memori (RAM) | 8 GB atau lebih disarankan bila mengolah ratusan frame berukuran besar |
| Layar | Lebar minimal ±1280 px agar tabel dan grafik nyaman dibaca |
| Internet | Opsional untuk versi offline. Dipakai untuk katalog VizieR dan memuat font. Tanpa internet, font bawaan sistem dipakai. |

Perangkat seluler (ponsel/tablet) tidak didukung.

### Data masukan

**Wajib:**

- **Frame FITS** yang sudah dikalibrasi (bias/dark/flat) dan diregistrasi ke satu frame referensi.
  - BITPIX yang didukung: 8, 16, 32, −32, dan −64, dengan BZERO/BSCALE.
- **Kamera:** mono, OSC yang sudah di-debayer (3 bidang warna), atau OSC mentah (CFA, pola dari `BAYERPAT`).
- **Keyword header:**
  - `DATE-OBS` (atau `JD`)
  - `EXPTIME`/`EXPOSURE`
  - `FILTER`/`FILTNAME`
- **Rentang airmass yang cukup lebar.** Pengamatan harus mencakup airmass yang berbeda-beda, idealnya ΔX ≥ 1. Contohnya, target diamati sejak tinggi sampai mendekati horizon.

**Sangat disarankan:**

- **WCS (hasil plate solve)** dari Siril atau ASTAP, di header frame atau sebagai file terpisah.
  - Satu WCS cukup untuk semua frame yang diregistrasi ke referensi yang sama.
  - Dengan WCS, airmass dihitung **per bintang**.
  - WCS juga diperlukan untuk kecerlangan langit.
  - Tanpa WCS, centang "Lanjut tanpa WCS".
- **Lokasi pengamat** (`SITELAT`/`SITELONG`) dan **koordinat target** (`OBJCTRA`/`OBJCTDEC` atau `RA`/`DEC`). Jika tidak ada di header, isi manual. Header `AIRMASS` juga bisa dipakai.

**Opsional (untuk zero-point dan kecerlangan langit):**

- **Katalog bintang.** Pilih salah satu:
  - Gaia DR3 sintetis (B V R I) atau APASS DR9 dari VizieR (perlu internet).
  - Database bintang **ASTAP** (`.1476`, mis. V50; bisa offline, unduh dari situs ASTAP).
  - File katalog TSV/CSV sendiri.
- **Data cuaca di header** (mis. dari N.I.N.A.): `HUMIDITY`, `AMBTEMP`, `DEWPOINT`, `PRESSURE`, `SKYQUAL`/`MPSAS`, `SKYTEMP`, `CLOUDCVR`, `WINDSPD`, dan lain-lain.

---

## Langkah pemakaian

1. Buka aplikasi, baik online maupun dari file `index.html`.
2. **Langkah 1 – Folder kerja:** pilih folder berisi frame FITS. Jika ada data dari beberapa malam, pilih malamnya.
3. **Langkah 2 – Filter:** filter terdeteksi otomatis dari header. Bila perlu, atur:
   - sistem filter (Johnson–Cousins, LRGB, OSC, atau narrowband);
   - sisi meridian.
4. **Katalog & WCS:** WCS dari header terdeteksi otomatis; jika tidak ada, klik "Muat WCS". Muat katalog bila ingin zero-point dan kecerlangan langit.
5. **Langkah 3:** klik **Tentukan ekstingsi** untuk satu filter, atau **Semua filter**.
6. Periksa hasilnya:
   - ringkasan semua filter dan grafik k terhadap λ;
   - grafik Bouguer;
   - tabel frame dan bintang. Frame berawan dan bintang variabel ditandai otomatis dan bisa diubah manual.
7. Unduh hasil sebagai CSV. Hanya frame dan bintang yang dicentang yang ikut diekspor.

![Contoh hasil](docs/screenshot-results.png)

---

## Fitur utama

- **Ekstingsi.** Fit Bouguer gabungan (k bersama, m₀ per bintang) dengan sigma-clipping. Ketidakpastian k dihitung dari regresi rata-rata per frame.
- **Airmass.** Rumus Young (1994), dihitung per bintang dari WCS atau satu nilai per frame. `AIRMASS` dari header juga bisa dipakai.
- **Fotometri apertur otomatis.** Radius berbasis FWHM, dengan nilai langit dari annulus.
- **Pratinjau.** Area pemilihan di tengah frame, pilih/batal bintang dengan klik, dan autostretch bergaya Siril.
- **Meridian.** Pemisahan data sebelum dan sesudah meridian, dengan peringatan meridian flip.
- **Zero-point dan kecerlangan langit** (mag/arcsec²). Kelas Bortle ditampilkan untuk filter V.
- **Grafik tambahan.** Δm terhadap ketinggian, waktu, kelembapan, dan cuaca.
- **Ekspor.** Hasil bisa diunduh sebagai CSV, dan tampilan berlatar putih siap ditempel ke laporan.

---

## Privasi

- **File FITS, hasil, dan CSV tidak pernah dikirim ke server mana pun.** Semua perhitungan terjadi di browser Anda. Aplikasi ini tidak punya server, tidak memakai akun, dan tidak memasang pelacak atau analitik.
- Saat dibuka dari GitHub Pages, GitHub hanya mengirimkan file aplikasi ke browser Anda. Seperti situs web pada umumnya, GitHub dapat mencatat data kunjungan standar, misalnya alamat IP. Ketentuannya diatur dalam [GitHub General Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
- **Koneksi keluar lain hanya dua:**
  - Google Fonts, untuk memuat huruf.
  - VizieR, hanya saat Anda menekan "Ambil dari VizieR". Yang dikirim hanya koordinat pusat medan pandang, radius, dan batas magnitudo, tidak ada gambar.
- Untuk penggunaan yang sepenuhnya tanpa jaringan, pakai versi offline dengan database ASTAP atau file katalog.

---

## Menerbitkan ke GitHub Pages (untuk pengelola repo)

1. Unggah semua isi folder ini ke repo publik `oail-itera/itera-atmospheric-extinction-tools`, di cabang `main`.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment → Source**, pilih **Deploy from a branch**. Lalu pilih **Branch: `main`**, folder **`/ (root)`**, dan klik **Save**.
4. Tunggu 1–2 menit. Situs akan tersedia di `https://oail-itera.github.io/itera-atmospheric-extinction-tools/`.
5. Untuk rilis offline, buka **Releases → Draft a new release** dan buat tag baru (mis. `v1.1.0`). Lampirkan `index.html` sebagai asset, lalu tempel isi `RELEASE_NOTES_v1.1.0.md`.

GitHub Pages gratis untuk repositori publik. File `.nojekyll` membuat GitHub menyajikan file apa adanya tanpa diproses Jekyll.

---

## Batasan

- Hasil terbaik diperoleh pada malam yang **fotometrik** (cerah stabil). Awan tipis akan menaikkan sebaran residu.
- Panjang gelombang dan pita filter yang ditampilkan adalah **perkiraan** untuk filter umum.
- Kecerlangan langit bergantung pada kualitas kalibrasi (terutama flat) dan kecocokan filter dengan pita katalog.
- Versi yang dibuka di dalam claude.ai tidak dapat mengambil katalog VizieR karena kebijakan keamanan halaman. Gunakan GitHub Pages atau versi offline.

---

## Atribusi

Aplikasi ini memakai data, layanan, format, dan metode dari pihak lain. Ringkasannya:

- Gaia DR3 (ESA/Gaia/DPAC) dan Gaia Synthetic Photometry Catalogue
- APASS DR9 (AAVSO)
- VizieR (CDS, Strasbourg)
- Format database bintang ASTAP (Han Kleijn)
- Rumus airmass Young (1994) dan algoritma Meeus (1998)
- Standar FITS dan WCS/SIP
- Font Inter dan Space Grotesk (SIL OFL 1.1)

Daftar lengkap dengan kalimat pengakuan resmi dan rujukannya ada di [ATTRIBUTION.md](ATTRIBUTION.md) dan di bagian **Atribusi & penghargaan** di dalam aplikasi.

Dikembangkan dengan bantuan Claude Opus 5.5 (Anthropic).

## Lisensi

Kode aplikasi dirilis dengan [Lisensi MIT](LICENSE) © 2026 Tim Pengembang Itera Simple Atmospheric Extinction and Sky Brightness Measurement Tools, Observatorium Astronomi Itera Lampung, Institut Teknologi Sumatera.

Data katalog, database ASTAP, dan font tetap mengikuti lisensi dan ketentuan pemiliknya masing-masing; lihat [ATTRIBUTION.md](ATTRIBUTION.md). Database ASTAP dan data katalog tidak disertakan dalam repositori ini.

## Cara mengutip

Bila aplikasi ini membantu penelitian Anda, mohon cantumkan:

> Tim Pengembang Itera Simple Atmospheric Extinction and Sky Brightness Measurement Tools (2026). *Itera Simple Atmospheric Extinction and Sky Brightness Measurement Tools* (v1.1.0). Observatorium Astronomi Itera Lampung, Institut Teknologi Sumatera. https://github.com/oail-itera/itera-atmospheric-extinction-tools

Juga cantumkan pengakuan untuk katalog yang Anda pakai (Gaia, APASS, VizieR) sesuai [ATTRIBUTION.md](ATTRIBUTION.md).
