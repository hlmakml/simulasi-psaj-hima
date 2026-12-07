# psas-mtk — Simulasi Ujian PSAJ Kelas 12 Pendidikan Pancasila

Website simulasi ujian PSAJ Kelas 12 Pendidikan Pancasila (Tahun Ajaran 2026/2027).

- 30 soal di bank (1 soal untuk tiap dari 30 baris Kisi-Kisi PSAJ Pendidikan Pancasila)
- Dua mode latihan: Simulasi (30 soal, timer 90 menit, 4 poin/soal) dan Latihan Semua Soal (30 soal, timer 120 menit, 4 poin/soal); skor maksimal 120 di kedua mode; porsi tetap: Pancasila 6, UUD NRI Tahun 1945 6, Bhinneka Tunggal Ika 7, NKRI 11
- Semua soal pilihan ganda dengan 5 opsi (A–E)
- Timer, navigasi nomor soal, tanda ragu-ragu
- Skor total (maks 120), skor per blok, dan pembahasan tiap soal
- Pembahasan Materi: panduan poin penting lengkap (Bab 1 Pancasila, Bab 2 UUD NRI Tahun 1945, Bab 3 Bhinneka Tunggal Ika, Bab 4 NKRI, plus 3 contoh analisis cepat), bisa dibuka dari beranda dan dari halaman hasil
- Tema: putih bersih, indigo (#4338CA) + teal (#0D9488), font Space Grotesk / Inter / JetBrains Mono, sudut tajam

## Menjalankan lokal

Buka `index.html` di browser, atau jalankan server statis apa pun dari folder ini.

## Deploy di Vercel

Situs ini statis, tanpa build step. Di Vercel, buat project dari repository ini
dengan framework preset "Other" dan tanpa build command — `index.html` di root
akan disajikan sebagai halaman utama.
