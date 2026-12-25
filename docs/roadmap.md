# Roadmap & Gerbang Kelulusan

Proyek ini **tidak memakai estimasi waktu**. Sebuah tahap dianggap selesai hanya ketika kriteria keluarnya lulus uji — bukan karena kalender. Alasannya sederhana: estimasi untuk proyek satu orang yang dikerjakan sela-sela sekolah selalu salah, dan estimasi yang salah lebih buruk daripada tidak ada estimasi.

Spesifikasi penuh tiap tahap ada di [`../PRD.md`](../PRD.md) Bab 17.

---

## Status saat ini

| Tahap | Status |
|---|---|
| PRD v1.1 | ✅ Selesai |
| F0 — Foundation | ⏳ Belum dimulai |
| F1 — MVP (paket 1A–1E) | ⬜ Belum dimulai |
| F2 — Komunitas & Bilingual | ⬜ Belum dimulai |
| F3 — Pasca-rilis | ⬜ Belum dimulai |

Belum ada kode yang ditulis.

---

## F0 — Foundation

Fondasi teknis. Tidak ada fitur yang dibangun sebelum tahap ini lulus, karena kegagalan di sini akan terbawa ke seluruh proyek.

**Lingkup**

1. Onboarding hosting: verifikasi batas nyata (versi PHP, ekstensi, `memory_limit`, batas unggah, kuota *hits*, inode, dukungan WebP pada GD), dicatat di `docs/hosting-notes.md`.
2. Struktur folder `htdocs/{public,app,config,storage,database}` dengan `.htaccess` **per direktori sensitif**.
3. Skema database awal lewat migrasi SQL bernomor.
4. Token desain CSS (terang & gelap) dan komponen dasar.
5. Autentikasi admin dan pencatat aktivitas.
6. *Front controller*, router, dan halaman uji.

**Gerbang kelulusan**

- Login admin berfungsi; peran terbaca dari sesi berbasis berkas.
- Halaman uji tayang di domain produksi.
- `app/`, `config/`, `storage/`, dan `database/` terbukti **tidak dapat diakses** dari peramban — termasuk `storage/cache/*.html`.
- `config/maintenance.lock` menghasilkan `503`, sementara `robots.txt` tetap `200`.
- Unggahan PHP ditolak saat diuji dengan berkas polyglot.

**Uji terkait:** TC-01–TC-04, TC-12e.

---

## F1 — MVP

Dipecah menjadi lima paket kerja yang harus selesai berurutan.

| Paket | Lingkup | Gerbang singkat |
|---|---|---|
| **1A** Inti konten | CRUD terpadu, unggah media, alur review, berita/pengumuman/agenda publik, **mode maintenance** | Penulis tidak bisa menyetujui kontennya sendiri; TC-M01, M04–M06, M08–M12 lulus |
| **1B** Halaman publik | Profil, Akademik, Kesiswaan, Ekstrakurikuler, Prestasi, Fasilitas, Kontak | 12 halaman inti live; form kontak tersimpan di database |
| **1C** OSIS | Struktur per periode, program kerja per bidang, sorotan di beranda | Satu periode aktif; bidang dapat dikonfigurasi lewat pengaturan |
| **1D** Kualitas | Mode gelap, SEO, aksesibilitas, performa, uji lintas perangkat | Lighthouse mobile ≥ 90/95; axe nol pelanggaran kritis |
| **1E** Rilis | QA, backup + restore teruji, dokumentasi, UAT | Rilis hanya bila 0 Blocker, 0 Critical, ≤ 3 Major dengan *workaround* |

Mode maintenance sengaja dimasukkan ke paket **1A**, bukan ditunda ke akhir: tanpa cara menutup situs, setiap pemulihan backup di produksi berisiko.

**Uji terkait:** 1A → TC-05–13, 15, 16, 25, 26, 29, 12a, 12b; 1B → TC-14, 17, 18, 21, 22, 30, M02, M03; 1D → TC-20, 12c, 12d, M07; 1E → TC-12f, 27, 28 + regresi penuh.

**Konten minimum saat peluncuran:** 6 berita, 4 pengumuman, 4 agenda, 4 halaman profil, 8–12 guru & tendik, 8 ekstrakurikuler, 5 prestasi (inisial), 6 fasilitas, 1 periode OSIS dengan 5 program kerja.

Satu-satunya konten *dummy* yang boleh tayang adalah daftar ekstrakurikuler, dan wajib berlabel `[contoh]`. Fakta sekolah tidak boleh dikarang — lebih baik *empty state* daripada data palsu.

---

## F2 — Komunitas & Bilingual

- Kotak aspirasi anonim bertiket (`ASP-YYYY-NNNN`), pembatasan laju per IP *hash*, `ip_hash` di-*null*-kan setelah 30 hari.
- Galeri album, pusat unduhan, arsip kepengurusan OSIS periode lampau.
- Statistik kunjungan sederhana tanpa pelacak pihak ketiga.
- Antarmuka bilingual ID/EN lewat kamus bahasa.
- Revisi konten yang sudah terbit (ditunda dari F1).

**Uji terkait:** TC-19, 23, 24.

---

## F3 — Pasca-rilis

- 2FA TOTP untuk peran administratif.
- Laporan bulanan otomatis.
- PWA **hanya** jika hosting berpindah — manifest diblokir WAF pada *free tier*.

---

## Risiko yang paling mungkin menggagalkan jadwal

Bukan bug, melainkan hal-hal di luar kendali teknis:

| Risiko | Kenyataan |
|---|---|
| Kuota *hits* terlampaui | Akun *offline* 24 jam. Ambang peringatan: 35.000/hari |
| Domain gratis dicurigai | Subdomain gratis berisiko ditandai *Safe Browsing* |
| Tidak ada penerus | Pemilik adalah siswa yang akan lulus; tanpa penerus, situs menjadi arsip baca-saja |
| Lingkup membengkak | Proyek satu orang; urutan pemangkasan sudah ditetapkan di PRD 5.4 |

---

## Yang tidak dikompromikan

Bila lingkup harus dipangkas, urutannya: kalender akademik → filter prestasi → pencarian lanjutan → mode gelap.

Yang tidak pernah dipotong: keamanan, alur review, backup, disclaimer, dan aksesibilitas dasar.
