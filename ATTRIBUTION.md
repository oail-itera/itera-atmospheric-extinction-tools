# Atribusi & penghargaan

Aplikasi ini tidak memakai pustaka JavaScript pihak ketiga, dan seluruh kodenya ditulis khusus untuk aplikasi ini. Data, layanan, format, rumus, dan font berikut digunakan atau diimplementasikan. Kami berterima kasih kepada para pembuatnya.

Bila Anda memakai hasil dari aplikasi ini dalam publikasi, cantumkan juga kalimat pengakuan (*acknowledgement*) untuk katalog yang Anda gunakan sebagaimana tertulis di bawah.

## Data & layanan katalog

**Gaia DR3**
> This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement.

Kredit: ESA/Gaia/DPAC. Rujukan: Gaia Collaboration, Prusti et al. (2016), A&A 595, A1; Gaia Collaboration, Vallenari et al. (2023), A&A 674, A1.

**Gaia Synthetic Photometry Catalogue (GSPC)**, VizieR I/360. Gaia Collaboration, Montegriffo et al. (2023), A&A 674, A33, doi:10.1051/0004-6361/202243709.

**APASS DR9**, VizieR II/336
> This research was made possible through the use of the AAVSO Photometric All-Sky Survey (APASS), funded by the Robert Martin Ayers Sciences Fund and NSF AST-1412587.

Rujukan: Henden et al. (2016), VizieR Online Data Catalog II/336.

**VizieR** (CDS dan mirror-nya, termasuk CfA Harvard)
> This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI: 10.26093/cds/vizier). The original description of the VizieR service was published in Ochsenbein, Bauer & Marcout (2000), A&AS 143, 23.

**Basis data bintang ASTAP** (V50, D50/D80, I80; diturunkan dari Gaia DR3). Dibuat oleh Han Kleijn, https://www.hnsky.org. Database ini **tidak disertakan** dalam repositori ini; pengguna mengunduhnya sendiri dari situs ASTAP.

## Perangkat lunak, format & algoritma yang diimplementasikan

- **ASTAP.** Pembaca format basis data `.1476` dan rumus transformasi Gaia (Bp−Rp) → Johnson-Cousins B, R, Ic diimplementasikan ulang berdasarkan kode sumber ASTAP, © 2017–2023 Han Kleijn, Mozilla Public License 2.0 (https://github.com/han-k59/astap).
- **Transformasi fotometri Gaia.** Riello et al. (2021), A&A 649, A3.
- **Transformasi SDSS → Johnson-Cousins** (R, I dari r′, i′ APASS). Lupton (2005), dokumentasi SDSS.
- **FITS.** Pence et al. (2010), A&A 524, A42.
- **WCS.** Greisen & Calabretta (2002), A&A 395, 1061; Calabretta & Greisen (2002), A&A 395, 1077.
- **Distorsi SIP.** Shupe et al. (2005), ASP Conf. Ser. 347, 491.
- **Autostretch pratinjau.** Fungsi Midtones Transfer Function (MTF) dengan parameter bawaan seperti Screen Transfer Function PixInsight dan autostretch Siril (GPL-3.0). Diimplementasikan ulang tanpa menyalin kode.
- **Kata kunci header** mengikuti konvensi Siril dan N.I.N.A. (mis. `BAYERPAT`, `ROWORDER`, `HUMIDITY`, `MPSAS`).

## Rujukan ilmiah

- **Airmass.** Young, A. T. (1994), *Air mass and refraction*, Applied Optics 33, 1108.
- **Waktu sideris, presesi, koordinat horizontal.** Meeus, J. (1998), *Astronomical Algorithms*, 2nd ed., Willmann-Bell.
- **Panjang gelombang efektif Johnson-Cousins.** Bessell, M. S. (2005), ARA&A 43, 293, melalui tabel filter AAVSO.
- **Skala kecerlangan langit.** Bortle, J. E. (2001), Sky & Telescope 101(2), 126.
- **Metode ekstingsi.** Hukum Bouguer (Bouguer 1729; Lambert 1760).

## Font

**Inter** (Rasmus Andersson) dan **Space Grotesk** (Florian Karsten), SIL Open Font License 1.1, disajikan melalui Google Fonts. Font tidak disertakan dalam repositori; dimuat dari Google Fonts saat ada internet.

## Hosting

Versi online disajikan oleh **GitHub Pages** sebagai file statis. Lihat bagian *Privasi* di [README](README.md).

## Bantuan pengembangan

Dikembangkan dengan bantuan Claude Opus 5.5 (Anthropic).
