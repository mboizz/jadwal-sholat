# Jadwal Sholat

Aplikasi web satu halaman untuk jadwal sholat, imsakiyah Ramadan, dan arah kiblat. Semua waktu dihitung langsung di perangkat, tanpa API jadwal sholat.

Situs: https://jadwal-sholat-asct.netlify.app

## Fitur

- Jadwal harian dan 30 hari dengan hitung mundur ke sholat berikutnya, busur langit beranimasi (matahari/bulan).
- Posisi GPS terbaca otomatis saat aplikasi dibuka (bisa dimatikan dengan memilih kota sendiri), lengkap dengan nama daerah (OpenStreetMap Nominatim, cadangan BigDataCloud), daftar kota, atau koordinat manual.
- Kompas kiblat beranimasi yang langsung menyala saat dibuka (di iPhone setelah sentuhan pertama); piringan berputar mengikuti sensor ponsel, getar saat menghadap kiblat (±3°).
- Mode Ramadan: hitung mundur imsak dan berbuka, koreksi awal puasa ±1 hari untuk hasil sidang isbat, mode pratinjau.
- Tab Imsakiyah yang bisa disimpan/dibagikan sebagai gambar PNG.
- Catatan ibadah harian (puasa, tarawih, tilawah) di localStorage.
- Niat puasa dan doa berbuka (Arab, Latin, arti).
- Bunyi pengingat selama halaman terbuka.
- Bisa dipasang ke layar utama dan dipakai offline (manifest + service worker).

## Metode perhitungan

Mengikuti kriteria Kemenag RI: Subuh 20°, Isya 18°, Asar mazhab Syafi'i, Imsak = Subuh − 10 menit, dibulatkan ke menit terdekat. Hasil bisa berselisih 1–2 menit dari jadwal resmi Kemenag. Tanggal Ramadan memakai kalender Umm al-Qura (hisab); penetapan resmi menunggu sidang isbat.

## Struktur

| Berkas | Isi |
| --- | --- |
| `index.html` | Seluruh aplikasi (HTML, CSS, JavaScript) |
| `sw.js` | Service worker untuk mode offline |
| `manifest.webmanifest` | Data aplikasi untuk dipasang di layar utama |
| `icon-192.png`, `icon-512.png` | Ikon aplikasi |
| `netlify.toml` | Konfigurasi Netlify (publish dari root) |

## Menjalankan lokal

```bash
npx serve .
```

GPS, kompas, dan service worker butuh HTTPS atau `localhost`.

## Kontribusi

Lihat [CONTRIBUTING.md](CONTRIBUTING.md), [Kode Etik](CODE_OF_CONDUCT.md), dan [Kebijakan keamanan](SECURITY.md).

## Lisensi

Berlisensi [MIT](LICENSE): bebas dipakai, diubah, dan dibagikan, termasuk untuk keperluan komersial, asalkan pemberitahuan hak cipta dan lisensi tetap disertakan.
