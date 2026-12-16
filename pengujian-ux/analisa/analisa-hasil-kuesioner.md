# Analisa Hasil Kuesioner Pengujian UX — Tempo, Kalender Tugas Terintegrasi

Peneliti: Wiji Fiko Teren (202310370311437), Rekayasa Interaksi Kelas C,
Universitas Muhammadiyah Malang.
Objek uji: https://kalender-tugas-terintegrasi-ux-skil.vercel.app/ (mode demo)
Kuesioner: https://docs.google.com/forms/d/e/1FAIpQLSc6ONu_O9rvJyn7yXwmVBsgI_sZ76weWgPaGjE_GO04txDW6w/viewform
Penyebaran: pesan pribadi WhatsApp ke teman mahasiswa, 15 Desember 2026
sekitar 19.08–19.26 WIB (bukti: folder bukti-penyebaran, 13 tangkapan layar).
Respons masuk 15 Desember 2026 19.20 WIB – 16 Desember 2026 05.49 WIB.

## Jumlah responden

Total 12 respons masuk. Satu respons berkode "ARG" adalah pilot uji form
dan dikeluarkan dari seluruh perhitungan. Responden yang dianalisa: **11 orang**
(melewati batas minimum 10 yang direncanakan). Data mentah tersimpan sebagai
CSV; versi anonim berkode R01–R11 disertakan dalam paket pengujian.

## Profil responden (n = 11)

- Program studi/angkatan: mayoritas Informatika (angkatan 2021–2026), 1 orang
  PGSD 2026.
- Beban mata kuliah semester ini: 7 atau lebih = 5 orang (45%), 4–6 = 3 orang
  (27%), kurang dari 4 = 3 orang (27%).
- Cara mencatat tenggat selama ini: catatan di HP/buku = 8 orang (73%),
  aplikasi pengingat/kalender = 2 orang (18%), mengandalkan ingatan/info
  teman = 1 orang (9%).
- Frekuensi lupa/hampir melewatkan tenggat: jarang = 5 orang (45%),
  kadang-kadang = 3 orang (27%), tidak pernah = 2 orang (18%),
  sering = 1 orang (9%).

Profil ini sesuai target pengguna Tempo: mahasiswa aktif dengan banyak mata
kuliah yang selama ini masih mencatat tenggat secara manual.

## Keberhasilan dan kemudahan tugas

Skala kemudahan 1–7 (1 = sangat sulit, 7 = sangat mudah).

| Tugas | Berhasil sendiri | Dengan kesulitan | Tidak berhasil | Rata-rata kemudahan |
| --- | --- | --- | --- | --- |
| T1 Cari tenggat terdekat | 10 (91%) | 1 (9%) | 0 | 6,00 |
| T2 Tampilkan tugas terlambat | 11 (100%) | 0 | 0 | 5,64 |
| T3 Tambah tugas baru | 10 (91%) | 1 (9%) | 0 | 6,00 |
| T4 Tandai tugas selesai | 11 (100%) | 0 | 0 | 6,09 |
| T5 Ubah tenggat + hapus tugas | 10 (91%) | 1 (9%) | 0 | 5,45 |

Seluruh responden menyelesaikan kelima tugas; tidak ada kegagalan tugas.
Tugas tersulit menurut rata-rata kemudahan adalah T5 (ubah tenggat + hapus,
5,45) dan T2 (tugas terlambat, 5,64). Kendala tertulis yang spesifik hanya
satu: pada T1, pemilih tanggal dinilai tidak memiliki opsi konfirmasi ("oke").

## System Usability Scale (SUS)

Skor SUS per responden (0–100): 50; 50; 50; 77,5; 67,5; 82,5; 50; 50; 75;
87,5; 72,5.

- Rata-rata: **64,8**
- Median: 67,5
- Rentang: 50–87,5
- Patokan umum SUS: 68

Rata-rata 64,8 berada sedikit di bawah patokan 68. Perlu dicatat sebagai
keterbatasan kualitas data: tiga responden memberi jawaban lurus (nilai sama
pada kesepuluh pernyataan, termasuk pernyataan negatif), yang secara
matematis selalu menghasilkan skor 50 dan menarik rata-rata ke bawah.
Sebagai analisis sensitivitas, tanpa tiga respons lurus tersebut rata-rata
delapan responden sisanya adalah 70,3. Angka utama yang dilaporkan tetap
64,8 dari seluruh 11 responden; angka sensitivitas hanya menunjukkan bahwa
hasil sangat dipengaruhi pola pengisian, bukan semata pengalaman memakai
website.

## Jawaban terbuka

Bagian paling membingungkan/sulit (tema utama):
- Mengatur pengingat.
- Tampilan yang terlalu penuh.
- Perlu waktu membiasakan diri dengan UX-nya; tahap awal menentukan arah.
- Mayoritas (7 dari 11) menjawab tidak ada yang membingungkan.

Fitur paling membantu:
- Pengingat/reminder dan catatan.
- Tenggat terdekat.
- Daftar Semua Tugas.
- Pemisahan tugas dan dashboard.

Satu hal yang harus diperbaiki lebih dulu:
- Alarm/notifikasi pengingat yang benar-benar terkirim.
- Peringatan tugas belum selesai dibuat lebih menonjol.
- Dashboard dinilai terlalu banyak isi (gambaran minggu ini dan "fokus pada
  satu hal" dianggap kurang relevan; pengguna ingin menentukan prioritas
  sendiri).
- Warna website yang lebih bagus dan kontras.
- Panduan cara menggunakan aplikasi.

## Keterbatasan

- Pengujian dilakukan jarak jauh tanpa observasi langsung; keberhasilan
  tugas adalah laporan diri responden, bukan pengamatan peneliti.
- Website yang diuji berjalan dalam mode demo: data contoh sama untuk semua
  responden dan perubahan tidak tersimpan setelah reload; pengingat H-3/H-1
  belum benar-benar terkirim, sehingga yang teruji adalah pemahaman
  informasinya, bukan pengiriman notifikasi.
- Jumlah responden 11 orang dan sebagian jawaban SUS berpola lurus, sehingga
  rata-rata SUS harus dibaca hati-hati.
- Responden adalah teman peneliti yang direkrut lewat pesan pribadi, sehingga
  bias kedekatan tidak dapat dikesampingkan.
