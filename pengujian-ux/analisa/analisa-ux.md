# Analisa UX — Kalender Tugas Terintegrasi (Tempo)

Berdasarkan kuesioner pengujian UX terhadap 11 responden mahasiswa
(15–16 Desember 2026; 1 respons pilot dikeluarkan). Rincian angka ada di
`analisa-hasil-kuesioner.md`. Severity memakai skala Nielsen 0–4
(0 = bukan masalah, 4 = katastrofik).

## Ringkasan temuan

Fungsi inti Tempo mudah ditemukan dan diselesaikan: seluruh responden
berhasil menyelesaikan kelima tugas (keberhasilan sendiri 91–100% per tugas,
rata-rata kemudahan 5,45–6,09 dari skala 7). Skor SUS rata-rata 64,8
(median 67,5), sedikit di bawah patokan 68, dengan catatan tiga respons
berpola jawaban lurus menarik rata-rata ke bawah (tanpa ketiganya: 70,3).
Masalah yang muncul bukan pada penyelesaian tugas, melainkan pada kepadatan
dashboard, kejelasan pengingat, dan konfirmasi pemilih tanggal.

## Masalah usability dan prioritas

| # | Masalah | Bukti dari data | Severity | Rekomendasi |
| --- | --- | --- | --- | --- |
| 1 | Pengingat belum benar-benar terkirim dan cara mengaturnya membingungkan | "bagian mengatur pengingat" paling membingungkan; perbaikan pertama yang diminta: "alarm/notifikasi pengingat" | 3 | Aktifkan pengiriman pengingat H-3/H-1 yang sesungguhnya dan sederhanakan pengaturan pengingat pada form tugas |
| 2 | Dashboard terlalu penuh | "tampilan yang terlalu penuh"; ulasan panjang bahwa gambaran minggu ini dan "fokus pada satu hal" kurang relevan dan pengguna ingin menentukan prioritas sendiri | 2 | Kurangi kepadatan dashboard: tenggat terdekat dan tugas terlambat sebagai fokus utama, ringkasan lain dibuat dapat dilipat/disembunyikan |
| 3 | Peringatan tugas belum selesai kurang menonjol | "Peringatan tugas tidak selesai terlalu kecil" | 2 | Perbesar dan pertegas indikator tugas terlambat/belum selesai, tidak hanya mengandalkan warna |
| 4 | Pemilih tanggal tanpa konfirmasi | Kendala T1: "milih tanggalnya tidak ada opsi oke" | 1 | Tambahkan tombol konfirmasi yang jelas pada pemilih tanggal/waktu |
| 5 | Kontras warna dan panduan awal | "penggunaan warna website yang lebih bagus dan kontras"; "mungkin bagian cara menggunakan aplikasi"; "butuh waktu membiasakan diri" | 1 | Naikkan kontras teks sekunder dan sediakan panduan singkat saat pertama membuka |

## Hal yang sudah bekerja baik

- Tenggat terdekat dan daftar Semua Tugas disebut paling membantu.
- Pemisahan dashboard dan daftar tugas dipahami responden.
- Tugas menandai selesai adalah yang termudah (100% berhasil sendiri,
  kemudahan 6,09), menunjukkan status tugas dan aksinya jelas.
- Mayoritas responden (7 dari 11) menyatakan tidak ada bagian yang
  membingungkan.

## Keterkaitan dengan kebutuhan pengguna

Profil responden (73% masih mencatat tenggat di catatan HP/buku, 45%
mengambil 7 mata kuliah atau lebih) menunjukkan kebutuhan pencatatan tenggat
terpusat memang nyata. Fitur yang paling dihargai — pengingat, tenggat
terdekat, daftar semua tugas — adalah fitur inti PRD. Kesenjangan terbesar
antara kebutuhan dan produk saat ini adalah pengingat yang belum terkirim
nyata: responden justru menyebut pengingat sebagai fitur paling membantu
sekaligus hal pertama yang harus diperbaiki.

## Rekomendasi urutan perbaikan

1. Pengiriman pengingat nyata (H-3 dan H-1) + pengaturan pengingat yang
   lebih sederhana.
2. Penyederhanaan dashboard dan penegasan indikator terlambat.
3. Konfirmasi pemilih tanggal, kontras warna, dan panduan awal.
4. Pengujian ulang dengan observasi langsung pada 3–5 pengguna untuk
   memvalidasi temuan kuesioner ini, karena pengujian kali ini jarak jauh
   dan berbasis laporan diri.

## Keterbatasan analisa

Pengujian jarak jauh tanpa observasi langsung; website mode demo (data tidak
tersimpan setelah reload, pengingat belum terkirim); 11 responden dari
lingkaran pertemanan peneliti; sebagian jawaban SUS berpola lurus. Temuan di
atas adalah masalah yang dilaporkan responden, bukan hasil pengamatan
perilaku secara langsung.
