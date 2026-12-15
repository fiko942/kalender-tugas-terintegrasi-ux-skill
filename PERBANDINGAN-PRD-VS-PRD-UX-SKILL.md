# Perbandingan PRD Only vs PRD+UX Skill — Kalender Tugas Terintegrasi

Mahasiswa: Wiji Fiko Teren (202310370311437) · Rekayasa Interaksi C
Dosen: Wahyu Andhyka Kusuma, S.Kom., M.Kom.

Dokumen ini membandingkan dua cara membangun produk yang sama
(Kalender Tugas Terintegrasi/Tempo):

1. **PRD only** — dibangun hanya dari Product Requirements Document.
2. **PRD+UX Skill** — dibangun dari PRD yang sama ditambah spesifikasi UX
   (UX-SPEC, DESIGN-SYSTEM, INTERACTION-SPEC), acceptance criteria,
   instruksi agen (AGENTS.md), dan skill UX yang dapat dipakai ulang.

Perbandingan ditulis berbasis bukti yang dapat diperiksa di kedua repo.
Hal yang tidak terbukti tidak diklaim.

## Ringkasan

| Aspek | PRD only | PRD+UX Skill |
| --- | --- | --- |
| Sumber kebenaran | PRD (README) | PRD + UX-SPEC + DESIGN-SYSTEM + INTERACTION-SPEC + ACCEPTANCE-CRITERIA (AC-001–AC-043) + AGENTS.md + UX Skill |
| Implementasi | PHP + PDO (SQLite/MySQL), tampilan polos fungsional | Next.js/TypeScript + Supabase (Auth/PostgreSQL), target deploy Vercel |
| Keputusan tampilan | Diputuskan saat ngoding, tanpa token/aturan tertulis | Token warna, tipografi, spacing, breakpoint, dan pola interaksi tertulis sebelum implementasi |
| Aturan interaksi | Tersirat dari kebutuhan fungsional PRD | Eksplisit: state loading/empty/error/success, konfirmasi hapus, input tidak hilang saat gagal, status tidak hanya dibedakan warna, fokus keyboard terlihat |
| Kriteria selesai | Fitur PRD terimplementasi | 43 acceptance criteria dengan status Pass/Fail/Blocked/Not Tested; release acceptance menuntut semua Must Have lulus dengan bukti |
| Verifikasi tercatat | Lint PHP + uji HTTP lokal (CRUD, filter, validasi, CSRF, escaping) | Lint, typecheck, unit test, audit dependensi, build produksi, audit UI desktop/mobile |
| Website publik | Belum deploy | Belum deploy |

## Apa yang benar-benar bertambah dengan UX Skill

1. **Artefak keputusan.** Pada PRD only, pertanyaan seperti "warna utama apa,
   tombol setinggi apa, pesan error tampil di mana, status dibedakan bagaimana
   selain warna" dijawab ad-hoc oleh pengembang. Pada PRD+UX Skill jawaban itu
   tertulis di DESIGN-SYSTEM dan INTERACTION-SPEC sehingga konsisten dan bisa
   diperiksa ulang.
2. **Kriteria penerimaan yang dapat diuji.** PRD menyatakan kebutuhan;
   ACCEPTANCE-CRITERIA mengubahnya menjadi 43 kriteria dengan bukti yang
   dituntut. Ini membuat klaim "selesai" dapat diaudit, termasuk mengakui
   kriteria yang masih Not Tested.
3. **Instruksi agen dan skill yang dapat dipakai ulang.** AGENTS.md dan
   `skills/ux-skill/SKILL.md` membuat proses pengerjaan (oleh manusia maupun
   agen AI) mengikuti aturan yang sama pada pekerjaan berikutnya, bukan
   bergantung ingatan sesaat.
4. **Audit terhadap spesifikasi.** Versi PRD+UX Skill memiliki audit UI yang
   membandingkan hasil dengan token desain dan menemukan penyimpangan nyata
   (aksen hijau alih-alih biru `#2563EB`, font DM Sans/Manrope alih-alih Inter,
   label 9–12 px, focus trap modal belum terverifikasi). Tanpa spesifikasi
   tertulis, penyimpangan seperti itu tidak punya pembanding untuk dideteksi.

## Pengakuan jujur tentang batas perbandingan ini

- **Kode aplikasi Next.js pada kedua repo lama nyaris identik.** Audit
  15 Desember 2026 menunjukkan pohon `apps/` kedua repo hampir sama persis;
  perbedaan hanya pada README aplikasi, `package.json`, dan skrip uji tambahan
  di repo UX Skill. Artinya, pada tahap itu yang bertambah adalah artefak UX,
  proses, dan verifikasi — **bukan UI yang terbukti berbeda**. Dokumen ini
  tidak mengklaim perbaikan tampilan yang tidak ditunjukkan kode.
- **Versi PHP adalah baseline PRD only yang baru** (15 Desember 2026),
  dibuat untuk memenuhi syarat "Project File PHP, Database dll" sekaligus
  menjadi pembanding yang jujur: implementasi polos langsung dari PRD, tanpa
  design system dan tanpa aturan interaksi tertulis. Perbandingan visual
  PHP vs Next.js karena itu juga mencerminkan perbedaan stack, bukan murni
  perbedaan UX Skill.
- **Keduanya belum dideploy** dan pengiriman notifikasi pengingat H-3/H-1
  belum aktif di versi mana pun; tidak ada klaim sebaliknya.
- **Belum ada data pengguna** yang membuktikan satu versi lebih mudah
  digunakan. Pengujian UX (task-based + SUS) direncanakan terhadap versi
  PRD+UX Skill; hasilnya akan dilaporkan apa adanya setelah data nyata
  terkumpul. Menguji dua versi yang nyaris sama ke responden yang sama hanya
  menghasilkan efek belajar, sehingga perbandingan versi dilakukan sebagai
  analisa artefak/proses seperti dokumen ini.

## Kesimpulan

PRD menjawab *apa* yang dibangun dan *mengapa*. UX Skill menambahkan jawaban
tertulis untuk *bagaimana* pengalaman pengguna harus berperilaku dan *bagaimana
membuktikan* hasilnya memenuhi syarat. Nilai tambahnya yang terbukti pada
proyek ini adalah kejelasan keputusan, konsistensi, dan auditabilitas —
termasuk keberanian mencatat penyimpangan dan hal yang belum terverifikasi.
Klaim nilai tambah pada pengalaman pengguna akhir menunggu hasil pengujian UX
dengan responden nyata.
