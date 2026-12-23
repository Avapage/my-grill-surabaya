# Masalah Indexing My Grill Surabaya

Tanggal dicatat: 24 Desember 2026, 03:56 WIB
Situs: https://my-grill-surabaya.netlify.app/

## Ringkasan masalah

Homepage sudah ditemukan Google lewat sitemap, tetapi belum masuk indeks.
Status di Google Search Console: "Ditemukan, saat ini tidak diindeks"
(Discovered, currently not indexed).

Permintaan indexing manual sudah dicoba pada 24 Desember 2026, tetapi
Google menolaknya dengan alasan kuota harian akun Search Console sudah
terlampaui. Penolakan ini bukan karena situs rusak, bukan karena robots
memblokir, dan bukan karena sitemap gagal.

## Yang sudah beres

- Properti Search Console untuk https://my-grill-surabaya.netlify.app/
  sudah dibuat di akun ilhamfirmanganicms@gmail.com.
- Kepemilikan properti sudah terverifikasi dengan metode file HTML.
- File verifikasi `google93e64792a69ca31d.html` sudah live di root situs
  dan isinya sudah dicek persis.
- Sitemap https://my-grill-surabaya.netlify.app/sitemap.xml sudah
  disubmit, statusnya Sukses, dibaca 24 Desember 2026, 1 halaman
  ditemukan.
- SEO on-page sudah dipasang: meta description, canonical, hreflang,
  schema LocalBusiness dan FAQ, heading mengandung kata kunci, nama
  file foto deskriptif, image sitemap.
- Situs sudah dioptimisasi: foto WebP, logo diperkecil, font dipangkas,
  aset yang diunduh browser turun dari sekitar 190KB ke sekitar 79KB.
- Profil Google Maps ada di akun taatpribadi600@gmail.com dan checklist
  profil sudah diselesaikan sendiri oleh pemilik pada 24 Desember 2026.

## Yang belum beres

1. Homepage belum terindeks Google.
2. Request Indexing manual belum diterima karena kuota harian akun
   Search Console habis pada percobaan 24 Desember 2026.
3. Belum ada bukti situs muncul di hasil pencarian Google untuk kata
   kunci seperti "sewa alat grill Surabaya".

## Rencana penyelesaian

- Retry Request Indexing dijadwalkan otomatis pada 25 Desember 2026
  pagi, sekitar 09:50 WIB, lewat job
  `my-grill-request-indexing-retry`.
- Saat retry, cek dulu status URL. Kalau sudah terindeks, tidak perlu
  request lagi. Kalau belum, klik Request Indexing satu kali dan catat
  hasil persisnya.
- Kalau kuota masih ditolak, jangan klik berulang-ulang. Tunggu hari
  berikutnya, karena sitemap sudah sukses dan Google tetap bisa crawl
  sendiri tanpa request manual.
- Setelah terindeks, pantau Search Console beberapa hari untuk melihat
  impresi dan kata kunci yang mulai muncul.

## Hal yang tidak boleh dilakukan

- Jangan hapus file `google93e64792a69ca31d.html` dari situs. File itu
  bukti kepemilikan properti Search Console. Setiap deploy zip manual
  ke Netlify harus tetap menyertakan file tersebut.
- Jangan ganti alamat situs tanpa membuat properti Search Console baru.
- Jangan submit sitemap berulang-ulang setiap hari. Sitemap sudah
  sukses, submit ulang tidak mempercepat indexing.
- Jangan isi ulasan, rating, jam operasional, atau alamat palsu di
  profil Google Maps demi SEO. Data profil harus yang benar.

## Catatan terpisah, bukan penyebab masalah indexing

- Kualitas foto paket masih elemen terlemah di situs karena berasal
  dari crop screenshot katalog. Foto asli dari deployment Vercel lama
  direncanakan dipulihkan pada 1 Januari 2027 lewat job
  `my-grill-restore-original-photos`.
- Cek visual final di layar HP pemilik masih jadi bukti terbaik untuk
  bottom bar dan header kaca, karena checker browser kebanyakan
  memakai lebar desktop.
