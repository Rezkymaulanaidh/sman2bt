# PRD (Ringkas) — Portal SMAN 2 Banama Tingang

> **Catatan:** ini versi ringkas untuk publik. Dokumen PRD lengkap (spesifikasi detail, ERD, matriks izin, wireframe, dan rencana kerja per fase) disimpan privat oleh pemilik proyek.

## Apa ini

Portal web yang menggabungkan profil sekolah dengan ruang kerja OSIS, dilengkapi CMS admin ringan supaya pengurus OSIS bisa menulis, mengirim untuk review, dan menerbitkan konten tanpa bantuan developer.

**Bukan situs resmi sekolah.** Status ini dinyatakan terbuka lewat disclaimer. Seluruh konten dibatasi pada data publik: tanpa NISN, NIK, nilai, alamat rumah, nomor pribadi, maupun dokumen internal.

## Masalah

Informasi sekolah dan OSIS tersebar di Instagram dan Facebook. Pengumuman mudah tenggelam di linimasa, tidak punya URL permanen, dan sulit diakses calon siswa maupun orang tua.

## Ruang lingkup MVP

12 halaman publik inti — Beranda, Profil, Akademik, Kesiswaan, Ekstrakurikuler, Prestasi, Berita, Pengumuman, Agenda, Fasilitas, Kontak, Tentang Situs — plus halaman OSIS, pencarian, 404, kredit, privasi, dan disclaimer. Ditambah CMS dengan autentikasi, peran, CRUD konten, media library, dan alur review wajib sebelum publish.

Ditunda ke fase berikutnya: aspirasi anonim, galeri album, unduhan, arsip periode OSIS, statistik admin, tampilan bahasa Inggris, dan 2FA.

## Keputusan produk utama

| Keputusan | Alasan |
|---|---|
| PHP native + MySQL, bukan WordPress/Laravel | Ringan, cocok dengan batas CPU/hits shared hosting gratis, tanpa SSH/Node.js, mudah dipelajari siswa |
| Mobile-first, hemat request | Pengunjung mayoritas dari ponsel dengan jaringan lemah |
| Review wajib sebelum publish, tanpa self-approval | Konten mewakili OSIS dan sekolah |
| Editor Markdown terbatas, bukan WYSIWYG | Lebih ringan dan jauh lebih mudah disanitasi (anti-XSS) |
| Tanpa email keluar | `mail()`/SMTP diblokir hosting |
| Visibilitas konten ditentukan query (status + tanggal), bukan cron | Hosting gratis tidak menyediakan job terjadwal yang bisa diandalkan |
| Mode maintenance penuh (503 + `Retry-After`) | Perbaikan dan restore backup tanpa merusak SEO |

## Non-goals

Sistem akademik (nilai/rapor/absensi), PPDB online, data pribadi siswa, e-voting OSIS, komentar publik, chat/forum, aplikasi native, klaim sebagai situs resmi, multi-sekolah, dan pembayaran/donasi/iklan.

## Fase

- **F0 — Fondasi:** struktur folder, skema DB, design token, autentikasi admin, logger.
- **F1 — MVP:** konten inti, halaman publik, OSIS inti, SEO/aksesibilitas/performa/dark mode, QA + backup + dokumentasi.
- **F2 — Komunitas & bilingual:** aspirasi anonim, galeri, unduhan, arsip periode, statistik, tampilan bahasa Inggris.
- **F3 — Pasca-rilis:** 2FA TOTP, laporan bulanan, evaluasi berbasis data pemakaian.

## Prinsip

Cepat dulu, cantik kemudian. Satu artikel, satu URL, satu status. Default aman. Transparan. Dokumentasi setara dengan kode.

## Standar keberhasilan MVP

12 halaman inti live tanpa error; alur review berjalan; pencarian dan dark mode bekerja; Lighthouse mobile ≥ 90 performa dan ≥ 95 aksesibilitas; nol data sensitif; backup teruji restore; mode maintenance berfungsi dan OFF saat peluncuran.
