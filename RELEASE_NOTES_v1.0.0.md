## Itera Simple Atmospheric Extinction and Sky Brightness Measurement Tools v1.0.0

Alat berbasis browser untuk menentukan koefisien ekstingsi atmosfer (metode Bouguer) dan kecerlangan langit dari frame FITS teregistrasi, misalnya keluaran Siril.

### Cara pakai (PC lokal)

1. Unduh **`index.html`** dari bagian *Assets* di bawah.
2. Buka file itu di Chrome atau Edge versi terbaru. Firefox juga bisa.
3. Pilih folder frame FITS, lalu klik **Tentukan ekstingsi**.

Tidak perlu instalasi atau server. File FITS diolah di browser Anda dan tidak diunggah ke mana pun. Internet hanya dibutuhkan untuk mengambil katalog VizieR; tanpa internet, gunakan database ASTAP atau file katalog.

### Persyaratan singkat

- **PC.** Windows, macOS, atau Linux. RAM 8 GB disarankan untuk data besar.
- **Frame FITS.** Sudah dikalibrasi dan diregistrasi, dengan header `DATE-OBS`, `EXPTIME`, dan `FILTER`.
- **WCS (plate solve).** Disarankan, agar airmass dihitung per bintang dan kecerlangan langit bisa diukur.
- **Lokasi dan koordinat target.** Dari header atau diisi manual.

Rincian lengkap ada di README.

### Isi rilis

- `index.html` adalah aplikasinya (satu file).
- Kode sumber tersedia dalam zip/tar.gz otomatis dari GitHub.
