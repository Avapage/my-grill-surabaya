# My Grill Surabaya: Sewa Alat Grill Surabaya

Website resmi **My Grill Surabaya**, layanan sewa alat grill di Surabaya dan sekitarnya. Paket lengkap mulai Rp35.000, sewa alat satuan mulai Rp2.000, booking langsung lewat WhatsApp.

**Live:** https://my-grill-surabaya.netlify.app/
**Booking WhatsApp:** https://wa.me/6285117331650
**Instagram:** [@mygrillsurabaya](https://www.instagram.com/mygrillsurabaya/)

![Paket Grill Mate My Grill Surabaya](assets/paket-grill-mate.jpg)

## Paket dan Harga

| Paket | Harga | Isi Paket | Tambah Hari |
| --- | --- | --- | --- |
| Paket Basic | Rp35.000 | Kompor portable, grill pan, Tokai gas, capitan, sumpit bambu free (2) | Rp10.000 |
| Grill Mate | Rp45.000 | Kompor portable, grill pan, Tokai gas, piring (2), mangkuk (2), capitan (2), pisau, kuas/spatula (2), sumpit bambu free (2) | Rp15.000 |
| Sewa Satuan | mulai Rp2.000 | Alat satuan sesuai kebutuhan, tanya admin via WhatsApp | Sesuai alat |

## Cara Sewa

1. Pilih paket atau alat satuan, tentukan tanggal dan lama sewa.
2. Klik tombol booking di website, pesan WhatsApp sudah terisi otomatis.
3. Konfirmasi harga, jaminan (KTP, SIM, KTM, atau deposit), dan cara serah terima: diantar, COD, atau ambil sendiri.
4. Pakai alatnya, bersihkan, lalu kembalikan sesuai jadwal yang disepakati.

## Struktur Repo

```text
.
├── index.html          # Halaman utama, satu file statis
├── assets/
│   ├── paket-basic.jpg       # Foto asli Paket Basic
│   └── paket-grill-mate.jpg  # Foto asli Paket Grill Mate
├── robots.txt          # Arahan crawler dan lokasi sitemap
├── sitemap.xml         # Peta situs untuk mesin pencari
├── _headers            # Header cache dan keamanan Netlify
└── README.md
```

## Teknologi

- HTML, CSS, dan JavaScript vanilla, tanpa framework dan tanpa build step.
- Animasi interaktif: hero stagger, marquee, scroll reveal, hover lift, progress bar.
- Tipografi Fraunces dan Archivo dari Google Fonts.
- Responsif mobile-first, touch target minimal 44px, dukungan `prefers-reduced-motion`.

## SEO

- Title dan H1 menargetkan kata kunci utama "sewa alat grill Surabaya".
- Meta description, canonical URL, meta robots, dan geo tag Surabaya.
- Open Graph dan Twitter Card dengan foto produk asli.
- Structured data JSON-LD `LocalBusiness` dengan tiga penawaran dan harga.
- Structured data `FAQPage` sesuai FAQ yang tampil di halaman.
- `robots.txt` dan `sitemap.xml` untuk pengindeksan.
- Header cache untuk aset gambar dan header keamanan dasar.

## Deploy

Situs live di Netlify dengan deploy manual. Repo ini adalah sumber kode, bukan host.

1. Edit file di repo ini.
2. Zip `index.html`, `assets/`, `robots.txt`, `sitemap.xml`, dan `_headers`.
3. Upload zip lewat halaman Deploys proyek Netlify `my-grill-surabaya`.
4. Verifikasi https://my-grill-surabaya.netlify.app/ setelah deploy.

## Kontak

- WhatsApp: 0851-1733-1650
- Instagram: [@mygrillsurabaya](https://www.instagram.com/mygrillsurabaya/)
- Area layanan: Surabaya dan sekitarnya
