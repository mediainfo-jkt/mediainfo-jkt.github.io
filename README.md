# MediaInfo JKT

Panduan membaca komik berbahasa Indonesia dan direktori 10 beranda manga, manhwa, serta manhua.

- [Beranda dan panduan memilih bacaan](https://mediainfo-jkt.github.io/)
- [Direktori dan catatan pemeriksaan situs](https://mediainfo-jkt.github.io/news/)

## SEO dan struktur konten

| Poin | Penerapan |
| --- | --- |
| Tujuan halaman | Beranda menjawab kebutuhan pembaca yang ingin memahami format dan mencari judul. Direktori menjawab pencarian nama brand, alamat domain, dan fitur beranda. |
| Metadata | Setiap halaman punya judul, deskripsi, canonical, dan metadata Open Graph sesuai kontennya. |
| Tautan | Beranda dan direktori saling terhubung. Nama brand memakai tautan HTML langsung ke beranda yang dicatat. |
| Data terstruktur | Direktori memakai JSON-LD CollectionPage dan ItemList yang cocok dengan entri di halaman. Urutan entri bukan peringkat. |
| Gambar | Logo memakai URL sumber yang ditemukan di beranda masing-masing. Ukuran tampilan dicadangkan untuk menjaga kestabilan tata letak. |
| Perayapan | File robots.txt di root menunjuk ke sitemap. Sitemap memuat URL canonical beranda dan direktori. |
| E-E-A-T | Halaman mencantumkan tanggal pemeriksaan, metode, dan batas verifikasi. Deskripsi fitur berasal dari beranda yang diperiksa. |
| AEO dan GEO | Ringkasan, tabel perbandingan, dan tanya jawab memberi konteks yang bisa dibaca langsung dari HTML. |

## Pemeliharaan

- Periksa ulang URL akhir, kecocokan nama brand, fitur yang disebut, dan respons gambar ketika domain berubah.
- Perbarui entri di HTML dan JSON-LD bersamaan. Ubah tanggal pemeriksaan dan tanggal sitemap sesuai perubahan yang dilakukan.
- Setelah deploy, periksa jalur root, direktori, robots.txt, dan sitemap. Gunakan inspeksi URL di Search Console untuk melihat versi yang bisa dirayapi Google.

GitHub Pages menerbitkan folder root branch `main`. Status penerbitan bisa dilihat di **Settings → Pages**.
