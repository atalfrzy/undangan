# Website Undangan Pernikahan Digital

**Mempelai:** Chelsi Marlong & Atta Alfarizi  
**Tanggal Acara:** Rabu, 23 Desember 2026  

## Deskripsi Singkat
Website undangan pernikahan digital interaktif bernuansa adat Jawa yang dibuat hanya menggunakan 2 file kode utama (`index.html` dengan inline JavaScript dan `style.css`), tanpa memerlukan server backend.

## Detail Acara
- **Akad Nikah:** 09.00 – 11.00 WIB — Sentono Wedding, Perumahan Araya, Malang, Jawa Timur
- **Resepsi:** 11.30 – 14.30 WIB — Tunjungan Plaza Surabaya, Jl. Jenderal Basuki Rachmat No. 8–12, Surabaya

## Fitur Utama
- Halaman pembuka (*cover*) dengan foto pengantin dan tombol **Buka Undangan** (mendukung parameter nama tamu `?to=`).
- Pemutar musik latar otomatis (*Cundamani* – Denny Caknan) dengan kontrol play/pause dan mute.
- Informasi kedua mempelai lengkap dengan foto asli dan tautan Instagram (`@chelsiantigdorhorhorhorah` & `@atta_0024`).
- Hitung mundur (*countdown*) menuju hari pernikahan dan tombol **Simpan ke Kalender** (`.ics`).
- Bagian **Kisah Kami** (*Love Story*), **Tanda Kasih** (DANA & alamat kado dengan tombol salin), serta tautan Google Maps untuk setiap lokasi acara.
- Formulir **RSVP & Ucapan** yang tersimpan otomatis di `localStorage` browser.

## Struktur File Utama
- `index.html` — Struktur halaman, konten, dan skrip interaktif (inline JS).
- `style.css` — Tampilan, tata letak responsif, dan animasi.
- `assets/` — Foto pengantin, latar acara, pola ornamen SVG, dan file audio.
