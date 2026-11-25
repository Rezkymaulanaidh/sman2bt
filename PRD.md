# PRD — Portal Digital SMAN 2 Banama Tingang

**Product Requirements Document (PRD) v1.1 — Baseline siap dibangun (menunggu review OSIS & pembina)**

| Item | Keterangan |
|---|---|
| **Nama produk** | Portal SMAN 2 Banama Tingang (`SMAN2BT Portal`) |
| **Jenis produk** | Situs web publik + CMS admin + sub-portal OSIS |
| **Status** | Baseline v1.1 — sudah melalui dua putaran analisis (Lampiran L); layak dipakai memulai F0. Fakta eksternal (batas hosting, data sekolah, rujukan hukum) tetap wajib diverifikasi saat F0 |
| **Versi dokumen** | 1.1 (lihat Lampiran L untuk daftar temuan & perubahan dari v1.0) |
| **Tanggal** | 24 November 2026 |
| **Pemilik produk** | Rezky (siswa SMAN 2 Banama Tingang) |
| **Jadwal rilis** | **Berbasis fase dan gerbang kelulusan (exit gate), bukan tanggal.** Fase berikutnya dimulai setelah gerbang fase sebelumnya lulus. Tidak ada estimasi durasi dalam dokumen ini. |
| **Hosting** | InfinityFree (free tier) — PHP 8.x + MySQL |
| **Domain rencana** | `https://sman2bt.page.gd` (subdomain gratis; ketersediaan dikonfirmasi lewat checklist onboarding 14.7) |
| **Repositori** | Folder lokal `projek-rezky-sman2bt` |
| **Bahasa produk** | Indonesia (utama, saat rilis awal); Inggris menyusul di Fase 2 (arsitektur kamus bahasa disiapkan sejak Fase 0) |
| **Platform** | Web responsif, mobile-first; tanpa aplikasi native |

> **Cara membaca dokumen ini.** Bab 1–7 menjelaskan *mengapa* dan *apa* yang dibangun. Bab 8–11 menjelaskan *perilaku sistem* secara rinci (requirement, peran, data, alur). Bab 12–15 menjelaskan *batasan kualitas* (desain, performa, keamanan, hosting). Bab 16–19 menjelaskan *eksekusi* (risiko, fase, QA, serah terima). Lampiran A–L berisi artefak siap pakai (sitemap, wireframe, ERD, token desain, konten dummy, SEO, backlog, prompt coding agent) dan log perubahan v1.1.
>
> **Konvensi fase (berlaku di seluruh dokumen):** **F0** Fondasi → **F1** MVP (paket kerja 1A–1E, diakhiri rilis) → **F2** Komunitas & Bilingual → **F3** Pasca-rilis. Label `(F2)`, `(F3)` pada requirement berarti "dikerjakan di fase tersebut". Tanpa label = F1.

---

## Daftar Isi

1. [Ringkasan Eksekutif](#1-ringkasan-eksekutif)
2. [Latar Belakang & Problem Statement](#2-latar-belakang--problem-statement)
3. [Tujuan, Non-Goals & Metrik Keberhasilan](#3-tujuan-non-goals--metrik-keberhasilan)
4. [Stakeholder & Persona](#4-stakeholder--persona)
5. [Ruang Lingkup & Fase Rilis](#5-ruang-lingkup--fase-rilis)
6. [Arsitektur Informasi & Sitemap](#6-arsitektur-informasi--sitemap)
7. [User Journey & User Stories](#7-user-journey--user-stories)
8. [Functional Requirements](#8-functional-requirements)
9. [Peran & Matriks Izin](#9-peran--matriks-izin)
10. [Model Data & ERD](#10-model-data--erd)
11. [Alur Kerja Admin & Wireframe](#11-alur-kerja-admin--wireframe)
12. [Design System](#12-design-system)
13. [Non-Functional Requirements](#13-non-functional-requirements)
14. [Batasan Hosting InfinityFree & Mitigasi](#14-batasan-hosting-infinityfree--mitigasi)
15. [Keamanan, Privasi & Kepatuhan](#15-keamanan-privasi--kepatuhan)
16. [Risiko & Asumsi](#16-risiko--asumsi)
17. [Roadmap Fase & Gerbang Kelulusan](#17-roadmap-fase--gerbang-kelulusan)
18. [QA, Test Plan & Acceptance Criteria](#18-qa-test-plan--acceptance-criteria)
19. [Operasional & Serah Terima](#19-operasional--serah-terima)
20. [Open Questions](#20-open-questions)
- [Lampiran A — Sitemap Detail](#lampiran-a--sitemap-detail)
- [Lampiran B — Wireframe Teks](#lampiran-b--wireframe-teks)
- [Lampiran C — ERD & Skema Database](#lampiran-c--erd--skema-database)
- [Lampiran D — Design Token Lengkap](#lampiran-d--design-token-lengkap)
- [Lampiran E — Konten Dummy](#lampiran-e--konten-dummy)
- [Lampiran F — SEO, Meta & JSON-LD](#lampiran-f--seo-meta--json-ld)
- [Lampiran G — Backlog MoSCoW](#lampiran-g--backlog-moscow)
- [Lampiran H — Risk Register](#lampiran-h--risk-register-rinci)
- [Lampiran I — Prompt untuk AI Coding Agent](#lampiran-i--prompt-untuk-ai-coding-agent)
- [Lampiran J — Checklist Rilis](#lampiran-j--checklist-rilis)
- [Lampiran K — Referensi & Glosarium](#lampiran-k--referensi--glosarium)
- [Lampiran L — Log Analisis & Perubahan v1.1](#lampiran-l--log-analisis--perubahan-v11)

---

## 1. Ringkasan Eksekutif

SMAN 2 Banama Tingang memiliki kehadiran digital yang tersebar di media sosial (Instagram `@sman2_banama_tingang`, Facebook, serta akun OSIS `@osis_smada_banting`), tetapi belum memiliki satu kanal web yang terpusat, terarsip, dan dapat dicari. Informasi kegiatan, pengumuman, prestasi, dan program OSIS mudah tenggelam di linimasa, tidak bisa ditautkan secara permanen, dan sulit diakses calon siswa maupun orang tua.

Proyek ini membangun **Portal SMAN 2 Banama Tingang**: situs web publik yang menggabungkan profil sekolah dengan **ruang kerja OSIS**, dilengkapi **CMS admin** ringan agar pengurus OSIS dapat menulis, mengirim untuk direview, dan menerbitkan konten tanpa bantuan developer. Situs dirancang **mobile-first**, hemat kuota, dan **ramah perangkat low-end**, karena mayoritas pengunjung mengakses dari ponsel dengan jaringan tidak stabil.

Produk **bukan situs resmi sekolah**. Status ini dinyatakan terbuka melalui disclaimer, dan seluruh konten dibatasi pada **data publik** — tanpa NISN, NIK, nilai, alamat rumah, nomor pribadi, maupun dokumen internal.

### 1.1 Keputusan produk utama

| # | Keputusan | Alasan |
|---|---|---|
| D1 | **PHP native + MySQL**, bukan WordPress/Laravel | Ringan, cocok batas CPU/hits InfinityFree, tanpa Node.js/SSH, mudah dipelajari siswa |
| D2 | **Mobile-first, budget 12 request/halaman** | Hit limit harian hosting; jaringan 3G di pedesaan |
| D3 | **Review wajib sebelum publish** | Konten mewakili OSIS & sekolah; mencegah salah informasi |
| D4 | **Bilingual ID/EN dengan fallback Indonesia — arsitektur sejak F0, tampilan EN di F2** | Permintaan pemilik tetap dipenuhi; menunda terjemahan (bukan arsitekturnya) menjaga rilis awal tetap terjangkau untuk satu pengembang |
| D5 | **Aspirasi anonim tapi dimoderasi** | Menampung suara siswa tanpa risiko spam/publikasi liar |
| D6 | **Tanpa email keluar** (reset password manual, kontak masuk ke DB) | `mail()`/SMTP diblokir InfinityFree |
| D7 | **Arsip OSIS per periode** (data per periode sejak F1; halaman arsip publik di F2) | Pengurus berganti tiap tahun; kontinuitas data |
| D8 | **Desain diturunkan dari logo sekolah** | Identitas visual konsisten: navy–cyan–emas–krem, aksen Dayak Ngaju halus |
| D9 | **Editor konten = Markdown terbatas (textarea + toolbar + pratinjau), bukan WYSIWYG** | Editor WYSIWYG di HP murah rapuh, berat, dan sulit disanitasi; Markdown dirender server-side (parser tunggal yang di-vendor) sehingga HTML mentah tidak pernah diterima dan XSS jauh lebih mudah dicegah |
| D10 | **Kebijakan cache eksplisit (14.3.1): halaman berformulir, admin, dan pencarian tidak pernah di-cache** | Cache HTML + token CSRF/honeypot yang sama akan saling merusak; kebijakan tertulis mencegah bug sulit dilacak |
| D11 | **Backup dipecah: dump DB dari aplikasi, unggahan lewat FTP/ZIP per bagian** | Batas eksekusi ±60 detik dan memori hosting gratis tidak cukup untuk meng-ZIP seluruh unggahan dalam satu proses |
| D12 | **Visibilitas konten ditentukan oleh query (status + tanggal), bukan oleh lazy job** | Tanpa cron, publish terjadwal/kedaluwarsa yang bergantung pada job akan meleset; job hanya untuk pemeliharaan |
| D13 | **Tidak ada persetujuan sendiri (no self-approval)** | Penulis tidak boleh menyetujui kontennya sendiri; ada satu jalur cepat terbatas untuk pengumuman mendesak (FR-REVIEW-10) |
| D14 | **Mode maintenance penuh: seluruh situs 503, hanya Super Admin & Admin yang lolos; dicek paling awal; tahan DB mati; ada kunci darurat berkas** | Permintaan pemilik. Perbaikan/restore backup aman tanpa pengunjung melihat halaman rusak, dan SEO tidak rusak berkat 503 + `Retry-After`. Fail-safe berkas/DB-mati mencegah situs "terkunci" saat justru ada masalah |

### 1.2 Definisi "selesai" untuk MVP

MVP (akhir F1) dinyatakan selesai apabila: (a) 12 halaman publik inti live dan dapat diakses tanpa error; (b) admin dapat membuat, mereview (oleh orang selain penulis), dan menerbitkan berita/pengumuman; (c) pencarian dan mode gelap bekerja, dan seluruh teks UI sudah berasal dari kamus bahasa (siap diterjemahkan); (d) Lighthouse mobile ≥ 90 performa & ≥ 95 aksesibilitas; (e) tidak ada data sensitif di database maupun halaman publik; (f) backup DB teruji restore dan dokumen serah terima tersedia; (g) minimal 2 Super Admin aktif dan izin tertulis penggunaan nama/logo sudah diajukan; (h) mode maintenance berfungsi penuh (TC-M01–M12) dan OFF saat peluncuran.

---

## 2. Latar Belakang & Problem Statement

### 2.1 Konteks

- **Lokasi:** Desa Hanua, Kecamatan Banama Tingang, Kabupaten Pulang Pisau, Kalimantan Tengah — wilayah dengan akses internet yang tidak selalu stabil.
- **Skala sekolah (data awal dari sumber publik, belum diverifikasi — lihat OQ-16):** ±206 siswa, akreditasi B (2020). Angka ini tidak boleh dikutip sebagai fakta di situs sebelum dikonfirmasi sekolah.
- **Kanal saat ini:** Instagram, Facebook, dan akun OSIS. Tidak ada situs web. SMKN 2 Banama Tingang di kecamatan yang sama sudah memiliki situs (`smkn2banting.sch.id`), sehingga secara persepsi publik SMAN 2 tertinggal dalam keterbukaan informasi digital.
- **Sumber daya:** proyek dikerjakan satu siswa, tanpa anggaran, memakai hosting gratis.

### 2.2 Masalah

| Kode | Masalah | Dampak |
|---|---|---|
| P1 | Informasi tersebar di media sosial dan tidak terarsip | Pengumuman penting hilang tertimbun unggahan baru; tidak bisa ditautkan |
| P2 | Tidak ada sumber informasi terpusat tentang sekolah | Calon siswa/orang tua bergantung pada kabar mulut ke mulut |
| P3 | OSIS tidak punya kanal publikasi & dokumentasi program kerja | Kegiatan tidak terdokumentasi; pengurus berikutnya mulai dari nol |
| P4 | Konten sekolah berat diakses di jaringan lambat | Foto besar, situs penuh skrip, pengalaman buruk di HP low-end |
| P5 | Tidak ada jalur aspirasi siswa yang terstruktur | Keluhan/saran hilang di grup chat, tidak terlacak |
| P6 | Tidak ada standar tata kelola konten | Risiko salah informasi, konten kedaluwarsa, dan data pribadi bocor |

### 2.3 Problem statement

> **Siswa, orang tua, calon siswa, dan pengurus OSIS SMAN 2 Banama Tingang membutuhkan satu kanal web yang cepat, terarsip, mudah dicari, dan dapat dikelola sendiri oleh siswa, karena informasi sekolah saat ini tersebar di media sosial, tidak terdokumentasi, dan sulit diakses pada jaringan lambat — tanpa mengorbankan privasi data siswa.**

### 2.4 Insight kunci

1. **Konten sedikit tapi harus awet.** Sekolah tidak menghasilkan puluhan artikel/hari. Nilai utama ada pada **arsip** dan **kejelasan**, bukan volume.
2. **Pengelola berganti setiap tahun.** Sistem harus bisa diserahterimakan tanpa membaca kode.
3. **Pengunjung utama memakai HP murah.** Desain "cantik" yang berat akan gagal di lapangan.
4. **Kepercayaan adalah fitur.** Karena situs tidak resmi, transparansi (disclaimer, sumber foto, tanggal update) menentukan kredibilitas.

---

## 3. Tujuan, Non-Goals & Metrik Keberhasilan

### 3.1 Goals

| Kode | Tujuan | Indikator |
|---|---|---|
| G1 | Memusatkan informasi sekolah & OSIS dalam satu portal | Setiap pengumuman resmi OSIS dan berita kegiatan juga terbit di portal (tolok ukur: jumlah item portal ≥ jumlah unggahan medsos bertema pengumuman/berita yang dipilih pengurus) |
| G2 | Menyediakan arsip kegiatan yang bisa ditelusuri | Setiap berita/pengumuman punya URL permanen, kategori, dan tanggal |
| G3 | Memberdayakan OSIS mengelola konten sendiri | ≥ 3 pengurus non-admin dapat membuat & mengirim konten untuk review |
| G4 | Menjaga akses cepat di perangkat & jaringan lemah | LCP ≤ 2,5 s (3G), halaman ≤ 400 KB (batas keras 500 KB), ≤ 12 request (batas keras 25) |
| G5 | Menjadi etalase prestasi & fasilitas untuk calon siswa | Halaman Prestasi & Fasilitas terisi dan tertaut dari Home |
| G6 | Menjadi ruang aspirasi siswa yang aman (F2) | Kotak aspirasi aktif, dimoderasi, ditanggapi ≤ 7 hari, dan identitas pengirim tidak terlihat oleh pembaca/pengurus |
| G7 | Memenuhi standar aksesibilitas & privasi | WCAG 2.2 AA (halaman inti), nol data pribadi sensitif |

### 3.2 Non-Goals (sengaja tidak dikerjakan)

| Kode | Tidak termasuk | Alasan |
|---|---|---|
| NG1 | Sistem akademik (nilai, rapor, absensi, e-learning) | Data sensitif; di luar kapasitas & izin |
| NG2 | PPDB/SPMB online | Kewenangan sekolah/dinas; cukup tautan resmi |
| NG3 | Data NISN, NIK, alamat siswa, nomor HP pribadi | Privasi & UU PDP |
| NG4 | E-voting pemilihan OSIS | Integritas & risiko penyalahgunaan |
| NG5 | Komentar publik pada berita | Beban moderasi & spam |
| NG6 | Chat langsung / forum | Beban server & moderasi |
| NG7 | Aplikasi Android/iOS native | Biaya & perawatan; PWA tidak layak di free tier (lihat 14.9) |
| NG8 | Klaim sebagai situs resmi sekolah | Status proyek siswa; hindari misrepresentasi |
| NG9 | Multi-sekolah / multi-tenant | Tidak relevan |
| NG10 | Pembayaran, donasi, iklan | Tidak diperlukan; hindari risiko |

### 3.3 Metrik keberhasilan

| Metrik | Baseline | Target MVP | Target 6 bulan | Cara ukur |
|---|---|---|---|---|
| Halaman publik inti live | 0 | 12 | 18 | Checklist rilis |
| Konten terbit saat launch | 0 | ≥ 14 (6 berita + 4 pengumuman + 4 agenda, lihat 17.4) | ≥ 40 | Database |
| Pengurus OSIS aktif menulis | 0 | ≥ 3 akun | ≥ 6 akun | Log aktivitas |
| Waktu review konten (median) | — | ≤ 3 hari | ≤ 2 hari | `reviewed_at - submitted_at` |
| LCP mobile (3G) | — | ≤ 2,5 s | ≤ 2,0 s | Lighthouse/WebPageTest |
| Lighthouse Performance mobile | — | ≥ 90 | ≥ 95 | Lighthouse |
| Lighthouse Accessibility | — | ≥ 95 | 100 | Lighthouse |
| Request per page view | — | ≤ 12 | ≤ 10 | DevTools |
| Error 5xx / minggu | — | 0 | 0 | Log server |
| Aspirasi ditanggapi (status keluar dari "Baru") | — | n/a (fitur F2) | 100% dalam 7 hari; ditutup ≤ 14 hari | Status aspirasi |
| Pelanggaran data pribadi | — | 0 | 0 | Audit konten |

### 3.4 Prinsip produk

1. **Cepat dulu, cantik kemudian** — setiap KB harus punya alasan.
2. **Satu sumber kebenaran** — satu artikel, satu URL, satu status.
3. **Default aman** — draft tersimpan otomatis; tidak ada publish tanpa review.
4. **Transparan** — tanggal update, penulis, sumber foto, disclaimer.
5. **Bisa diserahterimakan** — dokumentasi setara dengan kode.

---

## 4. Stakeholder & Persona

### 4.1 Peta stakeholder

| Stakeholder | Kepentingan | Pengaruh | Keterlibatan |
|---|---|---|---|
| Pemilik proyek (Rezky) | Produk berjalan, kredibel, maintainable | Tinggi | Pemilik & super admin |
| Pengurus OSIS (ketua, wakil, sekretaris, bendahara, anggota) | Publikasi kegiatan, aspirasi, arsip | Tinggi | Pengguna admin harian |
| Pembina OSIS | Kontrol kualitas & etika konten | Tinggi | Reviewer/admin |
| Kepala sekolah & guru | Reputasi sekolah, akurasi informasi | Sedang | Verifikasi konten |
| Siswa | Info sekolah, agenda, aspirasi | Sedang | Pengunjung + kontributor aspirasi |
| Orang tua & calon siswa | Profil, prestasi, fasilitas, kontak | Sedang | Pengunjung |
| Alumni & masyarakat | Kabar sekolah, kontak | Rendah | Pengunjung |
| Penyedia hosting (InfinityFree) | Kepatuhan ToS | Tinggi (eksternal) | Batasan teknis |

### 4.2 Persona utama

**P1 — Dina, siswa kelas X (pengunjung utama)**
- 15 tahun, HP Android RAM 2–3 GB, kuota terbatas, sinyal sering putus.
- Butuh: pengumuman terbaru, jadwal kegiatan, info ekskul, cara menyampaikan aspirasi.
- Frustrasi: situs berat, teks kecil, menu membingungkan, konten tidak update.
- Perilaku: membuka tautan dari WhatsApp/Instagram, scroll cepat, membaca 1–2 layar pertama.

**P2 — Pak Yanto, orang tua calon siswa**
- 40-an, mencari bukti kualitas sekolah untuk anaknya.
- Butuh: profil singkat, akreditasi, prestasi, fasilitas, lokasi, kontak.
- Frustrasi: informasi tidak jelas, tidak ada bukti visual, tidak tahu siapa yang bisa dihubungi.
- Perilaku: mencari via Google, membuka 2–3 halaman, lalu menghubungi via WhatsApp.

**P3 — Rani, ketua OSIS**
- 17 tahun, aktif, terbiasa media sosial, bukan programmer.
- Butuh: menulis berita cepat dari HP, mengunggah foto, melihat status review, mengelola program kerja & pengurus.
- Frustrasi: alur rumit, tidak bisa edit setelah kirim, tidak tahu kenapa konten ditolak.
- Perilaku: bekerja malam hari, sering dari HP, ingin form sesederhana unggahan Instagram.

**P4 — Bu Sari, pembina OSIS**
- Guru, mengawasi etika & akurasi.
- Butuh: antrean review, catatan revisi, kemampuan menonaktifkan konten bermasalah.
- Frustrasi: konten terbit tanpa sepengetahuannya; sulit melacak siapa mengubah apa.

**P5 — Rezky, super admin & pemilik**
- Siswa kelas XI/XII, satu-satunya yang paham teknis.
- Butuh: kontrol penuh, backup mudah, pemulihan cepat, kode sederhana.
- Frustrasi: bug tanpa log, hosting suspend, kehilangan data saat update.
- Perilaku: mengerjakan malam/weekend, ingin otomatisasi sesedikit mungkin tapi andal.

**P6 — Andi, alumni/umum**
- Butuh: kabar terbaru, kontak, lokasi. Tidak butuh akun.

### 4.3 Kebutuhan per persona → fitur

| Persona | Kebutuhan utama | Fitur penjawab |
|---|---|---|
| P1 | Info cepat, aspirasi | Home ringkas, pengumuman pinned, pencarian; form aspirasi (F2) |
| P2 | Kredibilitas sekolah | Profil, akreditasi, prestasi, fasilitas, kontak, peta |
| P3 | Publikasi mandiri | CMS mobile-friendly, upload foto, status review, arsip periode |
| P4 | Kontrol kualitas | Antrean review, catatan revisi, unpublish, log |
| P5 | Kendali & pemulihan | Super admin, backup/restore, pengaturan, log, statistik |
| P6 | Kabar & kontak | Berita, agenda, kontak, sosial media |

---

## 5. Ruang Lingkup & Fase Rilis

### 5.1 Dalam lingkup

- Situs publik responsif: profil, akademik, kesiswaan/OSIS, ekstrakurikuler, prestasi, berita, pengumuman, agenda, fasilitas, kontak, tentang situs; galeri dan unduhan menyusul di F2.
- CMS admin: autentikasi, peran, CRUD konten, media library, alur review, pengaturan situs, mode maintenance, backup, log, notifikasi; statistik dasar dan moderasi aspirasi di F2.
- Sub-portal OSIS: struktur pengurus per periode, program kerja, berita bertag OSIS; aspirasi siswa dan arsip periode di F2.
- Bilingual ID/EN: arsitektur kamus sejak F0, tampilan & konten EN di F2.
- Mode gelap & terang.
- Pencarian internal.
- SEO dasar (meta, sitemap, JSON-LD).

### 5.2 Di luar lingkup

Lihat Non-Goals (NG1–NG10). Tambahan: integrasi Dapodik, sinkronisasi media sosial otomatis, notifikasi push, sistem pembayaran, dan halaman berita berbayar.

### 5.3 Fase rilis

| Fase | Nama | Cakupan | Kriteria keluar |
|---|---|---|---|
| **F0** | Fondasi | Onboarding hosting (14.7), struktur folder & `.htaccess` per-direktori, skema DB, design token, komponen dasar, autentikasi admin, logger aplikasi | Admin bisa login; halaman "hello" live; semua direktori sensitif terbukti tertutup |
| **F1** | **MVP** (paket kerja 1A–1E, lihat Bab 17) | Konten inti & review (1A), halaman publik (1B), OSIS inti (1C), kualitas: SEO/a11y/performa/dark mode (1D), rilis: QA, backup, dokumentasi, UAT (1E) | Checklist rilis Lampiran J 100%; backup teruji; UAT disetujui |
| **F2** | Komunitas & Bilingual | Aspirasi anonim + moderasi, galeri album, unduhan, arsip periode OSIS, statistik admin, tampilan & konten bahasa Inggris, revisi tertunda untuk konten terbit | OSIS dapat menindaklanjuti aspirasi; halaman EN prioritas tersedia |
| **F3** | Pasca-rilis | 2FA TOTP, laporan bulanan, perbaikan berdasar data pemakaian; PWA hanya jika pindah hosting | Dievaluasi berdasarkan data pemakaian nyata |

> **Catatan penjadwalan:** proyek dikerjakan oleh satu siswa di sela kegiatan sekolah. Dokumen ini sengaja **tidak memuat estimasi waktu**; kemajuan diukur lewat *gerbang kelulusan* tiap fase (Bab 17). Fase berikutnya hanya dimulai bila gerbang fase sebelumnya lulus, sehingga kecepatan mengikuti kapasitas nyata, bukan tenggat buatan.

### 5.4 Definisi MVP (minimum viable product)

MVP = F0 + F1, yaitu 12 halaman publik inti + **OSIS inti** (struktur & program kerja, berita bertag OSIS) + **CMS dengan alur review**. Hal yang **sengaja ditunda** agar MVP realistis untuk satu pengembang: aspirasi, galeri album, unduhan, arsip periode, statistik, tampilan bahasa Inggris, riwayat revisi/diff, dan revisi tertunda untuk konten terbit (semua F2); 2FA dan laporan bulanan (F3).

**Yang dimaksud "12 halaman publik inti":** (1) Beranda, (2) Profil, (3) Akademik, (4) Kesiswaan, (5) Ekstrakurikuler, (6) Prestasi, (7) Berita, (8) Pengumuman, (9) Agenda, (10) Fasilitas, (11) Kontak, (12) Tentang Situs. Di luar hitungan itu tetap wajib ada di MVP: halaman OSIS (paket 1C), Pencarian, 404, `/kredit`, privasi, dan disclaimer. Paket 1B/1C di Bab 17 dan Lampiran J merujuk daftar ini.

**Aturan pemotongan lingkup:** bila sebuah paket kerja F1 ternyata terlalu besar, urutan yang dikorbankan (dari yang pertama dipangkas) adalah: kalender akademik → filter prestasi → pencarian lanjutan → dark mode. Yang **tidak boleh dipangkas**: keamanan (Bab 15), alur review, backup, disclaimer, dan aksesibilitas dasar.

---

## 6. Arsitektur Informasi & Sitemap

### 6.1 Prinsip IA

1. **Maksimal 6 item menu utama** agar tidak membingungkan di layar kecil.
2. **Kedalaman maksimal 2 klik** dari Home ke konten penting.
3. **Pemisahan jelas:** identitas sekolah (Profil/Akademik) vs kehidupan siswa (Kesiswaan/OSIS/Ekskul) vs kabar (Berita/Pengumuman/Agenda).
4. **URL permanen & deskriptif** — tidak berubah saat desain berganti.
5. **Halaman "Tentang Situs"** selalu dapat dijangkau dari footer (transparansi status non-resmi).

### 6.2 Menu utama

| # | Label | Tujuan | Isi |
|---|---|---|---|
| 1 | **Beranda** | Orientasi & konten terbaru | Hero, pengumuman pinned, berita terbaru, sorotan OSIS, agenda, statistik sekolah |
| 2 | **Profil** | Identitas sekolah | Sejarah, visi & misi, struktur organisasi, sambutan kepala sekolah, guru & tenaga kependidikan, fasilitas, akreditasi |
| 3 | **Akademik** | Informasi pembelajaran | Kurikulum, kalender akademik, jam belajar |
| 4 | **Kesiswaan** | Kehidupan siswa | OSIS, ekstrakurikuler, prestasi, tata tertib, agenda kegiatan |
| 5 | **Informasi** | Kabar & dokumen | Berita, pengumuman, agenda, galeri, unduhan |
| 6 | **Kontak** | Hubungi & lokasi | Alamat, peta, sosial media, form kontak, tautan ke aspirasi (F2) |

Menu sekunder (footer/utility): Tentang Situs, Kebijakan Privasi, Disclaimer, Pencarian, Pilih Bahasa (F2), Mode Gelap.

> **Catatan:** "Informasi" adalah *pengelompokan menu murni* (dropdown di desktop, grup di drawer mobile) dan **tidak** memiliki halaman `/informasi`; item di dalamnya langsung menuju `/berita`, `/pengumuman`, `/agenda`, `/galeri` (F2), `/unduhan` (F2). "Kesiswaan" juga berupa grup menu, tetapi **memiliki** halaman hub `/kesiswaan` (FR-KESIS-01). Pohon sitemap di 6.3 menunjukkan struktur *menu*, bukan struktur URL (lihat 6.4).

### 6.3 Pohon sitemap (ringkas)

```
/
├── /profil
│   ├── /profil/sejarah
│   ├── /profil/visi-misi
│   ├── /profil/struktur
│   ├── /profil/guru
│   └── /profil/sambutan
├── /akademik
│   ├── /akademik/kurikulum
│   └── /akademik/kalender
├── /kesiswaan
│   ├── /osis
│   │   ├── /osis/struktur
│   │   ├── /osis/program-kerja
│   │   ├── /osis/aspirasi        (F2)
│   │   ├── /osis/bergabung       (F2, opsional)
│   │   └── /osis/arsip/{periode} (F2)
│   ├── /ekstrakurikuler
│   │   └── /ekstrakurikuler/{slug}
│   ├── /prestasi
│   └── /kesiswaan/tata-tertib
├── /informasi
│   ├── /berita
│   │   ├── /berita/kategori/{slug}
│   │   └── /berita/{slug}
│   ├── /pengumuman
│   │   └── /pengumuman/{slug}
│   ├── /agenda
│   │   └── /agenda/{slug}
│   ├── /galeri            (F2)
│   │   └── /galeri/{album}
│   └── /unduhan
├── /fasilitas
├── /kontak
├── /pencarian?q=
├── /tentang-situs
│   ├── /tentang-situs/disclaimer
│   └── /tentang-situs/privasi
├── /kredit
├── /en/...                (F2; cermin bahasa Inggris)
└── /admin
    ├── /admin/login
    ├── /admin (dashboard)
    ├── /admin/berita
    ├── /admin/pengumuman
    ├── /admin/agenda
    ├── /admin/halaman
    ├── /admin/osis
    ├── /admin/ekstrakurikuler
    ├── /admin/prestasi
    ├── /admin/fasilitas
    ├── /admin/galeri
    ├── /admin/unduhan
    ├── /admin/aspirasi
    ├── /admin/pesan
    ├── /admin/media
    ├── /admin/pengguna
    ├── /admin/pengaturan
    ├── /admin/statistik
    ├── /admin/log
    ├── /admin/redirect
    ├── /admin/maintenance
    └── /admin/backup
```

Detail lengkap ada di [Lampiran A](#lampiran-a--sitemap-detail).

### 6.4 Konvensi URL

- Huruf kecil, dipisah tanda hubung: `/berita/upacara-hut-ri-81`.
- Bahasa Indonesia di root; Inggris di prefix `/en/`.
- URL OSIS, Ekstrakurikuler, Prestasi, dan Fasilitas berada di **root** (`/osis`, `/ekstrakurikuler`, `/prestasi`, `/fasilitas`) walau tampil di bawah menu Kesiswaan/Profil. `/profil/fasilitas` hanya redirect 301 ke `/fasilitas`.
- Slug unik; jika bentrok tambahkan `-2`, `-3`.
- ID internal tidak pernah muncul di URL.
- Redirect 301 jika slug berubah (tabel `redirects`).

### 6.5 Navigasi responsif

- **Mobile:** header sticky tipis (logo + nama sekolah + tombol menu + pencarian + tema), drawer menu dengan 6 item + tautan sekunder, footer ringkas.
- **Bottom navigation (mobile):** 5 item — Beranda, Pengumuman, Berita, OSIS, Menu. Pengumuman diutamakan karena itu kebutuhan nomor satu pengunjung utama (persona Dina, Journey A); Agenda dijangkau dari Beranda dan drawer Menu. Pola ini nyaman untuk HP low-end dan membuat konten utama dapat dijangkau dengan jempol.
- **Desktop:** header dua baris (baris atas: kontak/sosmed/bahasa/tema; baris bawah: logo + menu + pencarian), mega-menu sederhana untuk Kesiswaan & Informasi.
- **URL tidak harus mencerminkan menu.** Contoh: Fasilitas berada di menu Profil tetapi tetap beralamat pendek `/fasilitas`; OSIS berada di menu Kesiswaan tetapi beralamat `/osis`.
- **Keyboard:** skip link "Lewati ke konten", urutan fokus logis, `Esc` menutup drawer/modal.
- **Tanpa JS:** menu tetap dapat diakses (progressive enhancement).

---

## 7. User Journey & User Stories

### 7.1 Journey A — Dina mencari pengumuman

1. Dina membuka tautan dari grup WhatsApp → Home.
2. Dalam ≤ 2 detik melihat pengumuman pinned "Jadwal Ujian Tengah Semester".
3. Mengetuk kartu → halaman pengumuman dengan tanggal, isi, lampiran PDF.
4. Menekan "Simpan tautan" (share) → URL pendek permanen.
5. Kembali ke Home, membuka bagian Agenda untuk melihat kegiatan pekan ini.

**Kebutuhan sistem:** halaman < 400 KB, pengumuman pinned di atas, tanggal jelas, lampiran dapat diunduh, URL stabil, cache.

### 7.2 Journey B — Pak Yanto menilai sekolah

1. Mencari "SMA Negeri 2 Banama Tingang" di Google → hasil dengan judul & deskripsi jelas (JSON-LD `School`).
2. Masuk Home → membaca ringkasan profil & akreditasi.
3. Membuka Prestasi → melihat daftar prestasi dengan tahun & tingkat.
4. Membuka Fasilitas → melihat foto dan deskripsi.
5. Membuka Kontak → menekan tombol WhatsApp/telepon sekolah atau mengirim pesan via form.
6. Menemukan disclaimer "situs ini dikelola siswa, bukan situs resmi" → tetap percaya karena sumber & tanggal dicantumkan.

### 7.3 Journey C — Rani mempublikasikan berita OSIS

1. Login di `/admin/login` dari HP.
2. Dashboard menampilkan antrean: 1 draft, 1 perlu revisi.
3. Membuat berita baru: judul, kategori "OSIS", isi, foto (dikompres otomatis), tag.
4. Menyimpan draft → preview → "Kirim untuk review".
5. Status menjadi *Menunggu Review*; notifikasi in-app untuk reviewer.
6. Pembina memberi catatan revisi → status *Perlu Revisi*; Rani memperbaiki → kirim ulang.
7. Disetujui → tayang; Rani melihat tautan publik & statistik kunjungan sederhana.

### 7.4 Journey D — Rezky merawat sistem

1. Menerima notifikasi "3 konten menunggu review" di dashboard.
2. Meninjau log aktivitas: siapa mengubah apa dan kapan.
3. Menjalankan backup: unduh dump `.sql` + unggahan baru (FTP/ZIP per bagian) → simpan ke Google Drive.
4. Memeriksa hits di panel hosting & error di log aplikasi; jika mendekati batas, memastikan cache halaman aktif dan mengurangi aset.
5. Menonaktifkan akun pengurus lama di akhir periode, membuat periode OSIS baru.

### 7.5 User stories (ringkas)

| ID | Sebagai | Ingin | Supaya | Prioritas |
|---|---|---|---|---|
| US-01 | Pengunjung | melihat pengumuman terbaru di Home | tidak melewatkan info penting | Must |
| US-02 | Pengunjung | mencari konten lewat kata kunci | menemukan info lama dengan cepat | Must |
| US-03 | Pengunjung | membaca berita dengan URL permanen | bisa membagikannya | Must |
| US-04 | Pengunjung | mengganti bahasa ID/EN | memahami konten | Should |
| US-05 | Pengunjung | memakai mode gelap | nyaman membaca malam | Should |
| US-06 | Orang tua | melihat profil, akreditasi, prestasi, fasilitas | menilai sekolah | Must |
| US-07 | Pengunjung | melihat lokasi & kontak | datang/ menghubungi | Must |
| US-08 | Siswa | mengirim aspirasi anonim | menyampaikan saran dengan aman | Should (F2) |
| US-09 | OSIS | menulis & mengirim konten dari HP | publikasi tanpa developer | Must |
| US-10 | OSIS | melihat status review & catatan | memperbaiki konten | Must |
| US-11 | OSIS | mengelola struktur & program kerja per periode | arsip kepengurusan | Must (arsip periode lampau: F2) |
| US-12 | Pembina | mereview, menyetujui, menolak | menjaga kualitas | Must |
| US-13 | Super admin | mengatur pengguna & peran | kontrol akses | Must |
| US-14 | Super admin | mencadangkan & memulihkan data | mencegah kehilangan data | Must |
| US-15 | Super admin | melihat log aktivitas | audit & troubleshooting | Should |
| US-16 | Pengunjung | melihat agenda kegiatan | merencanakan kehadiran | Should |
| US-17 | Pengunjung | mengunduh dokumen resmi (PDF) | mendapatkan info lengkap | Could |
| US-18 | Pengunjung | melihat galeri kegiatan | menilai kehidupan sekolah | Could (F2) |
| US-19 | Admin / Super Admin | mengaktifkan mode maintenance yang menutup seluruh situs untuk publik tetapi tetap terbuka bagi Admin/Super Admin | memperbaiki, memigrasi, atau memulihkan backup tanpa pengunjung melihat halaman rusak | Must |

---

## 8. Functional Requirements

### 8.1 Konvensi requirement

- **ID:** `FR-<MODUL>-<NN>` (contoh `FR-NEWS-03`).
- **Prioritas MoSCoW:** Must / Should / Could / Won't (lihat Lampiran G).
- **Acceptance criteria** ditulis sebagai skenario yang dapat diuji.
- Semua requirement harus mematuhi NFR (Bab 13) dan batasan hosting (Bab 14).
- Status implementasi dicatat di kolom terpisah pada backlog, bukan di PRD ini.

### 8.2 Modul publik

#### 8.2.1 Beranda (`FR-HOME`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-HOME-01 | Beranda menampilkan hero berisi logo, nama sekolah, tagline, dan dua CTA: "Lihat Pengumuman" dan "Kenali Sekolah" | Must |
| FR-HOME-02 | Menampilkan maksimal **3 pengumuman aktif** yang di-pin, diurutkan prioritas lalu tanggal | Must |
| FR-HOME-03 | Menampilkan **3 berita terbaru** yang sudah terbit | Must |
| FR-HOME-04 | Menampilkan **sorotan OSIS**: 1 program kerja aktif atau berita bertag OSIS terbaru | Must |
| FR-HOME-05 | Menampilkan **3 agenda terdekat** (tanggal ≥ hari ini) | Should |
| FR-HOME-06 | Menampilkan pita statistik: akreditasi, NPSN, jumlah siswa, jumlah ekskul (data dari pengaturan) | Should |
| FR-HOME-07 | Menampilkan tautan cepat: Profil, Prestasi, Fasilitas, Kontak, dan Aspirasi (Aspirasi hanya tampil bila feature flag aspirasi aktif, F2) | Must |
| FR-HOME-08 | Tidak ada carousel otomatis yang mengganggu pembacaan; jika slider dipakai, harus bisa dijeda dan tidak autoplay > 5 s | Should |

**Acceptance criteria**
- Diberikan pengunjung membuka `/`, ketika halaman selesai dimuat, maka tidak ada error dan total request ≤ 12.
- Diberikan pengumuman kedaluwarsa, ketika Home dibuka, maka pengumuman tersebut tidak tampil.
- Diberikan tidak ada berita, ketika Home dibuka, maka tampil *empty state* "Belum ada berita" tanpa layout rusak.
- Diberikan JS dimatikan, ketika Home dibuka, maka seluruh konten dan tautan utama tetap dapat diakses.

#### 8.2.2 Profil sekolah (`FR-PROF`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-PROF-01 | Halaman `/profil` merangkum identitas sekolah, akreditasi, alamat, dan tautan ke sub-halaman | Must |
| FR-PROF-02 | Sub-halaman: Sejarah, Visi & Misi, Struktur Organisasi, Sambutan Kepala Sekolah | Must |
| FR-PROF-03 | Konten sub-halaman dikelola lewat CMS (halaman statis) dengan editor terbatas | Must |
| FR-PROF-04 | Struktur organisasi ditampilkan sebagai daftar jabatan + nama (tanpa kontak pribadi) | Should |
| FR-PROF-05 | Setiap halaman menampilkan "Terakhir diperbarui: tanggal" | Should |
| FR-PROF-06 | (F2) Mendukung versi bahasa Inggris (jika terjemahan tersedia; jika tidak, tampil versi Indonesia + label) | Should |
| FR-PROF-07 | Halaman `/profil/guru` menampilkan guru & tenaga kependidikan: nama, jabatan/mapel, foto (opsional) — tanpa NIP, nomor HP, atau email pribadi | Should |
| FR-PROF-08 | Halaman kanonik `/fasilitas` menampilkan fasilitas dengan foto dan deskripsi (tanpa galeri album); tampil di menu Profil; `/profil/fasilitas` mengalihkan 301 ke `/fasilitas` | Must |

**Acceptance criteria**
- Diberikan admin mengubah isi "Visi & Misi", ketika disimpan & dipublikasikan, maka halaman publik menampilkan versi terbaru dalam ≤ 1 menit (setelah cache dibersihkan).
- Diberikan halaman tidak memiliki terjemahan EN, ketika pengunjung memilih EN, maka konten Indonesia tampil dengan banner "Konten ini belum tersedia dalam bahasa Inggris".

#### 8.2.3 Akademik (`FR-AKAD`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-AKAD-01 | Halaman `/akademik` menjelaskan kurikulum yang digunakan, jam belajar, dan program unggulan | Must |
| FR-AKAD-02 | Halaman `/akademik/kalender` menampilkan kalender akademik dalam bentuk daftar + tautan unduh PDF | Should |
| FR-AKAD-03 | Kalender dapat difilter per semester/tahun ajaran | Could |
| FR-AKAD-04 | Tidak menampilkan jadwal pelajaran per kelas atau data guru–mapel internal | Won't |

#### 8.2.4 Kesiswaan (`FR-KESIS`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-KESIS-01 | Halaman `/kesiswaan` menjadi hub menuju OSIS, Ekstrakurikuler, Prestasi, dan Agenda | Must |
| FR-KESIS-02 | Menampilkan ringkasan program kesiswaan dan pembina (nama/jabatan saja) | Should |
| FR-KESIS-03 | Menautkan ke kanal media sosial resmi OSIS (eksternal, `rel="noopener"`) | Could |

#### 8.2.5 OSIS (`FR-OSIS`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-OSIS-01 | Halaman `/osis` menampilkan pengantar OSIS, periode aktif, dan navigasi internal | Must |
| FR-OSIS-02 | `/osis/struktur` menampilkan pengurus periode aktif: jabatan, nama, kelas (opsional), foto (opsional) | Must |
| FR-OSIS-03 | `/osis/program-kerja` menampilkan program kerja per bidang/seksi dengan status (rencana/berjalan/selesai) | Must |
| FR-OSIS-04 | `/osis/arsip/{periode}` menampilkan struktur & program kerja periode lampau (read-only) | Should (F2) |
| FR-OSIS-05 | `/osis/aspirasi` menyediakan form aspirasi anonim (lihat 8.2.16) | Should (F2) |
| FR-OSIS-06 | Berita bertag "OSIS" otomatis terkumpul di `/osis` (maks. 6 terbaru + tautan arsip) | Must |
| FR-OSIS-07 | Pengurus ditampilkan dengan urutan jabatan yang ditentukan admin (drag & drop atau angka urut) | Should |
| FR-OSIS-08 | Menampilkan periode sebagai label, mis. "Periode 2026/2027" | Must |
| FR-OSIS-09 | `/osis/bergabung` menjelaskan cara & jadwal pendaftaran anggota baru, dengan tautan form eksternal atau form internal (opsional) | Could (F2) |
| FR-OSIS-10 | Jumlah dan nama seksi bidang **dapat dikonfigurasi** (7–10), tidak di-hardcode | Must |

**Acceptance criteria**
- Diberikan periode baru diaktifkan, ketika `/osis/struktur` dibuka, maka hanya pengurus periode aktif yang tampil di halaman utama; periode lama disembunyikan dari halaman utama (arsip publik: F2).
- Diberikan seorang pengurus dinonaktifkan, ketika halaman publik dibuka, maka namanya tidak tampil.
- (F2) Diberikan siswa mengirim aspirasi, ketika berhasil, maka muncul pesan terima kasih dan status "Baru" muncul di admin.

#### 8.2.6 Ekstrakurikuler (`FR-EKSKUL`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-EKSKUL-01 | Daftar ekskul berupa kartu: nama, ikon/foto, ringkasan, jadwal | Must |
| FR-EKSKUL-02 | Halaman detail `/ekstrakurikuler/{slug}`: deskripsi, pembina (nama saja), jadwal, lokasi, cara bergabung | Must |
| FR-EKSKUL-03 | Filter berdasarkan kategori (Olahraga, Seni, Keagamaan, Akademik, Kepemimpinan) | Should |
| FR-EKSKUL-04 | Menampilkan status "Aktif"/"Tidak aktif"; ekskul nonaktif tidak tampil di daftar publik | Must |
| FR-EKSKUL-05 | Jumlah ekskul ditampilkan di beranda (dari data, bukan hardcode) | Could |

**Acceptance criteria**
- Diberikan ekskul ditandai nonaktif, ketika daftar publik dibuka, maka ekskul tersebut tidak muncul dan URL detailnya mengembalikan 404.
- Diberikan slug diubah, ketika pengunjung membuka URL lama, maka diarahkan 301 ke URL baru.

#### 8.2.7 Prestasi (`FR-PRESTASI`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-PRESTASI-01 | Daftar prestasi dengan filter tahun & tingkat (Sekolah/Kecamatan/Kabupaten/Provinsi/Nasional/Internasional) | Must |
| FR-PRESTASI-02 | Setiap entri: nama lomba, tingkat, peringkat, tahun, peserta, pembimbing (opsional), foto (opsional) | Must |
| FR-PRESTASI-03 | Nama siswa ditampilkan sesuai kebijakan privasi: opsi "nama lengkap" atau "inisial + kelas" (default: inisial) | Must |
| FR-PRESTASI-04 | Pencarian dalam daftar prestasi | Should |
| FR-PRESTASI-05 | Tampilan ringkas "Prestasi terbaru" di beranda | Could |

**Acceptance criteria**
- Diberikan entri prestasi disimpan dengan mode privasi "inisial", ketika tampil publik, maka nama lengkap tidak pernah dikirim ke HTML.
- Diberikan filter tingkat dipilih, ketika daftar dimuat, maka hanya entri dengan tingkat tersebut tampil.

#### 8.2.8 Berita (`FR-NEWS`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-NEWS-01 | Daftar berita dengan pagination (10/halaman), judul, ringkasan, thumbnail, tanggal, kategori | Must |
| FR-NEWS-02 | Halaman detail menampilkan judul, penulis (nama tampilan, atau "Redaksi OSIS" bila penulis belum berizin tampil), tanggal terbit, tanggal update, isi, kategori, tag, dan tombol bagikan | Must |
| FR-NEWS-03 | Kategori: Akademik, Kesiswaan, OSIS, Prestasi, Umum (dapat ditambah admin) | Must |
| FR-NEWS-04 | Tag bebas, ditampilkan sebagai chip yang dapat diklik | Should |
| FR-NEWS-05 | Berita terkait (maks. 3) berdasarkan kategori/tag | Should |
| FR-NEWS-06 | Thumbnail wajib; jika tidak ada, gunakan gambar default bermerek | Must |
| FR-NEWS-07 | Isi ditulis dalam **Markdown terbatas** (keputusan D9): paragraf, heading H2–H3, tebal/miring, daftar, tautan, kutipan, gambar dari media library (`![alt](media:ID)`), dan embed YouTube lewat sintaks khusus. HTML mentah ditolak/di-escape; hasil render disanitasi allowlist dan di-cache | Must |
| FR-NEWS-08 | Embed YouTube memakai *facade*: yang tampil hanya gambar poster **lokal** (diunggah admin) + tombol putar; tidak ada request ke domain YouTube/`ytimg.com` sebelum diklik (menjaga privasi dan hit budget). Iframe `youtube-nocookie.com` dimuat setelah klik | Should |
| FR-NEWS-09 | Berita dapat dijadwalkan terbit (`published_at` di masa depan; tampil otomatis lewat predikat query, D12) | Should |
| FR-NEWS-10 | Penghitung dilihat (views) sederhana, tanpa cookie | Could |

**Acceptance criteria**
- Diberikan berita berstatus draft, ketika URL publik dibuka, maka 404 (kecuali preview oleh admin).
- Diberikan berita terbit dengan slug `a`, ketika admin mengubah slug menjadi `b`, maka `/berita/a` redirect 301 ke `/berita/b`.
- Diberikan isi berita berisi skrip berbahaya, ketika disimpan, maka skrip dibersihkan (sanitasi server-side).
- Diberikan gambar thumbnail 3 MB, ketika diunggah, maka sistem menyimpan versi terkompresi ≤ 300 KB (WebP/JPEG) dan tidak melebihi batas file hosting.

#### 8.2.9 Pengumuman (`FR-ANN`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-ANN-01 | Daftar pengumuman aktif, diurutkan: pinned → prioritas → tanggal terbaru | Must |
| FR-ANN-02 | Pengumuman memiliki masa berlaku (`start_at`, `end_at`); setelah `end_at` otomatis tidak tampil | Must |
| FR-ANN-03 | Prioritas: Normal / Penting / Mendesak (badge warna berbeda) | Must |
| FR-ANN-04 | Dapat di-pin (maks. 3 tampil di beranda; lebih dari itu di halaman pengumuman) | Must |
| FR-ANN-05 | Lampiran PDF opsional (maks. 5 MB), dengan nama file ramah | Should |
| FR-ANN-06 | Halaman detail menampilkan sisa masa berlaku ("Berlaku hingga …") | Should |
| FR-ANN-07 | Pengumuman kedaluwarsa tetap dapat diakses via URL langsung dengan label "Sudah berakhir" | Should |

**Acceptance criteria**
- Diberikan pengumuman `end_at` kemarin, ketika Home dibuka, maka pengumuman tidak tampil, tetapi URL detailnya menampilkan label "Sudah berakhir".
- Diberikan 5 pengumuman di-pin, ketika Home dibuka, maka hanya 3 teratas tampil dan tautan "Lihat semua" mengarah ke `/pengumuman`.

#### 8.2.10 Agenda (`FR-AGENDA`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-AGENDA-01 | Daftar agenda mendatang dan lampau (dipisah tab), dengan tanggal, judul, lokasi | Must |
| FR-AGENDA-02 | Halaman detail: deskripsi, waktu mulai/selesai, lokasi, penyelenggara, kategori | Should |
| FR-AGENDA-03 | Tampilan kalender bulanan sederhana (opsional, tanpa library berat) | Could |
| FR-AGENDA-04 | Agenda yang lewat otomatis pindah ke tab "Lampau" | Must |
| FR-AGENDA-05 | Tombol "Tambahkan ke kalender" menghasilkan file `.ics` | Could |

#### 8.2.11 Fasilitas (`FR-FAS`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-FAS-01 | Daftar fasilitas dengan foto, nama, deskripsi singkat | Must |
| FR-FAS-02 | Halaman detail atau modal berisi deskripsi lengkap + galeri foto (maks. 6) | Should |
| FR-FAS-03 | Kategori: Ruang Belajar, Laboratorium, Perpustakaan, Ibadah, Olahraga, Pendukung | Should |
| FR-FAS-04 | Tidak menampilkan denah keamanan, lokasi barang berharga, atau informasi sensitif | Must |

#### 8.2.12 Galeri (`FR-GALERI`) — F2

| ID | Requirement | Prioritas |
|---|---|---|
| FR-GALERI-01 | Album dengan judul, deskripsi, tanggal, cover, dan jumlah foto | Should |
| FR-GALERI-02 | Halaman album menampilkan grid thumbnail dengan lazy-load dan lightbox | Should |
| FR-GALERI-03 | Setiap foto punya alt text dan kredit (jika diperlukan) | Must |
| FR-GALERI-04 | Video hanya berupa embed YouTube (tidak menyimpan file video) | Must |
| FR-GALERI-05 | Batas 30 foto per album (dapat dikonfigurasi) | Should |

#### 8.2.13 Unduhan (`FR-DL`) — F2

| ID | Requirement | Prioritas |
|---|---|---|
| FR-DL-01 | Daftar dokumen publik: nama, kategori, ukuran, tanggal unggah | Should |
| FR-DL-02 | Hanya tipe file aman: PDF, DOCX, XLSX, JPG, PNG, ZIP (maks. 5 MB) | Must |
| FR-DL-03 | File disimpan di direktori non-executable; unduhan melalui handler PHP dengan validasi | Must |
| FR-DL-04 | Tidak ada dokumen internal (SK, data siswa, surat dinas) | Must |

#### 8.2.14 Kontak (`FR-KONTAK`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-KONTAK-01 | Menampilkan alamat, tautan Google Maps (peta klik-untuk-muat), dan jam layanan | Must |
| FR-KONTAK-02 | Menampilkan tautan media sosial resmi (Instagram, Facebook, YouTube) | Must |
| FR-KONTAK-03 | Form kontak: nama, kontak balasan (WhatsApp atau email, opsional), subjek, pesan, persetujuan privasi, honeypot + time-trap + pertanyaan kontekstual sederhana (tanpa layanan captcha pihak ketiga). Halaman ini **tidak di-cache** (14.3.1) | Must |
| FR-KONTAK-04 | Pesan disimpan di database dan muncul di admin; **tidak** mengirim email | Must |
| FR-KONTAK-05 | Rate limit: maks. 3 pesan/IP/jam; pesan duplikat dalam 5 menit ditolak | Must |
| FR-KONTAK-06 | Konfirmasi ke pengguna berisi nomor tiket, bukan janji balasan via email | Should |

**Acceptance criteria**
- Diberikan pengunjung mengirim form tanpa mengisi nama, ketika submit, maka validasi menampilkan error di dekat field dan data tidak tersimpan.
- Diberikan honeypot terisi, ketika submit, maka pesan dianggap spam dan tidak masuk antrean.
- Diberikan email hosting mati, ketika form dikirim, maka pesan tetap tersimpan dan admin melihatnya di `/admin/pesan`.

#### 8.2.15 Pencarian (`FR-SEARCH`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-SEARCH-01 | Pencarian global berdasarkan judul, ringkasan, dan isi | Must |
| FR-SEARCH-02 | Mencakup berita, pengumuman, agenda, ekskul, prestasi, fasilitas, halaman statis | Must |
| FR-SEARCH-03 | Minimal 3 karakter; hasil maks. 20 dengan pagination | Must |
| FR-SEARCH-04 | Filter tipe konten dan urutan (relevansi/terbaru) | Should |
| FR-SEARCH-05 | Kata kunci disorot pada hasil; input disanitasi (XSS) | Must |
| FR-SEARCH-06 | Halaman `/pencarian` tidak diindeks mesin pencari (`noindex`) | Should |
| FR-SEARCH-07 | Jika tidak ada hasil, tampilkan saran kata kunci & tautan populer | Should |
| FR-SEARCH-08 | Pencarian memakai `LIKE`/FULLTEXT pada kolom berindeks, satu query per tipe konten dengan `LIMIT`; hasil per kata kunci di-cache singkat (5 menit); rate limit 30 pencarian/IP hash/menit agar tidak membebani CPU dan batas 4 koneksi DB. Halaman hasil tidak di-cache per pengguna | Must |

#### 8.2.16 Aspirasi siswa (`FR-ASPIRASI`) — F2

| ID | Requirement | Prioritas |
|---|---|---|
| FR-ASPIRASI-01 | Form: kategori, isi (20–1000 karakter), kontak opsional, anti-spam (honeypot + time-trap + pertanyaan kontekstual), persetujuan privasi, pernyataan anonim | Should |
| FR-ASPIRASI-02 | Default anonim; identitas hanya dikumpulkan jika pengirim mengisi kontak | Should |
| FR-ASPIRASI-03 | Setiap aspirasi mendapat kode tiket (mis. `ASP-2026-0001`) untuk pelacakan | Should |
| FR-ASPIRASI-04 | Status: Baru → Diproses → Selesai / Ditolak, dengan catatan internal | Should |
| FR-ASPIRASI-05 | Aspirasi **tidak** ditampilkan publik secara default; admin dapat memilih untuk mempublikasikan versi tersunting | Should |
| FR-ASPIRASI-06 | Rate limit 2 aspirasi/IP hash/jam dan 5/hari (angka tunggal; berlaku juga di 15.6). IP hanya disimpan sebagai HMAC dengan pepper, **hanya untuk rate limit**, dan kolom `ip_hash` dikosongkan (NULL) 30 hari setelah aspirasi masuk. Wording ke publik: "identitasmu tidak ditampilkan kepada pembaca maupun pengurus OSIS", bukan "dijamin tanpa jejak teknis" | Must |
| FR-ASPIRASI-07 | Filter kata kasar & spam; antrean moderasi wajib | Must |
| FR-ASPIRASI-08 | Halaman cek status berdasarkan kode tiket saja (tanpa data pribadi); kode tiket diperlakukan sebagai rahasia pengirim | Could |

#### 8.2.17 Bilingual (`FR-I18N`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-I18N-00 | **Fase:** FR-I18N-02 (kamus bahasa, tanpa string UI yang di-hardcode) dan kolom `lang` wajib sejak F0/F1; FR-I18N-01 dan 03–06 (tampilan & konten EN, hreflang) dikerjakan di F2 | Must |
| FR-I18N-01 | Toggle bahasa ID/EN di header & footer (F2) | Should |
| FR-I18N-02 | String UI diambil dari kamus (`lang/id.php` sejak F0; `lang/en.php` di F2), bukan hardcode | Must |
| FR-I18N-03 | Konten dinamis memiliki field terjemahan opsional; fallback ke Indonesia | Should |
| FR-I18N-04 | Preferensi bahasa disimpan di cookie (1 tahun) dan dihormati pada kunjungan berikutnya | Should |
| FR-I18N-05 | URL EN memakai prefix `/en/`; `hreflang` ID/EN/x-default dipasang | Should |
| FR-I18N-06 | Tanggal & angka diformat sesuai locale (Indonesia: `22 November 2026`) | Should |

#### 8.2.18 Tema terang/gelap (`FR-THEME`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-THEME-01 | Default mengikuti preferensi sistem (`prefers-color-scheme`) | Should |
| FR-THEME-02 | Toggle manual tersimpan di `localStorage` | Should |
| FR-THEME-03 | Tidak ada flash of wrong theme (skrip kecil inline di `<head>`) | Must |
| FR-THEME-04 | Kedua tema memenuhi kontras WCAG AA | Must |
| FR-THEME-05 | Gambar/ilustrasi tetap terbaca di kedua tema (hindari gambar dengan latar putih mati) | Should |

#### 8.2.19 Tentang situs, disclaimer & privasi (`FR-ABOUT`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-ABOUT-01 | Halaman "Tentang Situs" menjelaskan bahwa situs dikelola siswa dan **bukan** situs resmi sekolah | Must |
| FR-ABOUT-02 | Menyebutkan sumber data, cara verifikasi, dan kontak pengelola | Must |
| FR-ABOUT-03 | Halaman Kebijakan Privasi ringkas (data yang dikumpulkan, tujuan, retensi, hak) | Must |
| FR-ABOUT-04 | Disclaimer hak cipta: logo & nama sekolah milik sekolah; foto mencantumkan kredit | Must |
| FR-ABOUT-05 | Tombol "Laporkan konten" (form/WhatsApp) untuk permintaan koreksi/takedown | Should |
| FR-ABOUT-06 | Riwayat versi situs (changelog ringkas) | Could |

#### 8.2.20 Halaman error & utilitas (`FR-UTIL`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-UTIL-01 | Halaman 404 ramah dengan pencarian & tautan populer | Must |
| FR-UTIL-02 | Halaman 403/500 sederhana tanpa membocorkan detail server | Must |
| FR-UTIL-03 | Halaman maintenance (503) — dispesifikasikan penuh di 8.3.14 (`FR-MAINT`) | Must |
| FR-UTIL-04 | `robots.txt`, `sitemap.xml`, dan favicon tersedia | Must |
| FR-UTIL-05 | Tombol "kembali ke atas" tanpa library | Could |

---

### 8.3 Modul admin (CMS)

#### 8.3.1 Autentikasi (`FR-AUTH`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-AUTH-01 | Login dengan username + password; tidak ada registrasi publik | Must |
| FR-AUTH-02 | Password disimpan dengan `password_hash()` (bcrypt/Argon2id), tidak pernah plaintext | Must |
| FR-AUTH-03 | Sesi menggunakan cookie `HttpOnly`, `Secure`, `SameSite=Lax`; ID sesi di-regenerate setelah login | Must |
| FR-AUTH-04 | Logout menghapus sesi server & cookie | Must |
| FR-AUTH-05 | Lockout sementara setelah 5 percobaan gagal dalam 15 menit (per username + IP hash) | Must |
| FR-AUTH-06 | Semua form admin memakai CSRF token | Must |
| FR-AUTH-07 | Tidak ada fitur "lupa password via email"; reset dilakukan admin berwenang yang menghasilkan password sementara | Must |
| FR-AUTH-08 | Pengguna dapat mengganti password sendiri (wajib password lama) | Must |
| FR-AUTH-09 | Sesi idle timeout 60 menit; "ingat saya" opsional 7 hari | Should |
| FR-AUTH-10 | 2FA TOTP (tanpa email) | Could (F3) |

**Acceptance criteria**
- Diberikan 5 login gagal berturut-turut, ketika percobaan ke-6 dilakukan, maka akun terkunci 15 menit dan pesan generik ditampilkan (tidak membocorkan apakah username ada).
- Diberikan admin mereset password anggota, ketika anggota login dengan password sementara, maka sistem meminta penggantian password sebelum mengakses dashboard.
- Diberikan sesi kedaluwarsa, ketika pengguna mengirim form, maka diarahkan ke login tanpa kehilangan draft (draft tersimpan lokal).

#### 8.3.2 Pengguna & peran (`FR-USER`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-USER-01 | Super admin dapat membuat, menonaktifkan, dan menghapus (soft delete) akun | Must |
| FR-USER-02 | Setiap akun memiliki satu peran: Super Admin, Admin, Editor, Kontributor | Must |
| FR-USER-03 | Akun dapat dikaitkan dengan periode OSIS (mis. 2026/2027) | Should |
| FR-USER-04 | Admin dapat mereset password Editor/Kontributor; hanya Super Admin dapat mereset password Admin | Must |
| FR-USER-05 | Tidak ada two-person rule untuk membuat Super Admin; hanya Super Admin yang dapat mengangkat Super Admin lain | Should |
| FR-USER-06 | Profil pengguna: nama tampilan, jabatan OSIS, bio singkat, avatar (opsional) | Should |
| FR-USER-07 | Akun nonaktif tidak dapat login dan namanya tidak tampil sebagai penulis | Must |

#### 8.3.3 Editor konten (`FR-CONTENT`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-CONTENT-01 | Satu editor terpadu untuk berita, pengumuman, agenda, halaman, ekskul, prestasi, fasilitas | Must |
| FR-CONTENT-02 | Form memiliki: judul, slug (auto-generate, dapat diedit), ringkasan, isi, kategori, tag, thumbnail, status | Must |
| FR-CONTENT-03 | Preview sebelum publish, dirender sama seperti halaman publik | Must |
| FR-CONTENT-04 | Autosave draft ke `localStorage` setiap 30 detik + indikator "tersimpan" | Should |
| FR-CONTENT-05 | Simpan sebagai draft, kirim untuk review, atau (jika berwenang) publish | Must |
| FR-CONTENT-06 | Riwayat revisi: di F1 simpan **1 snapshot sebelum setiap penyuntingan konten terbit** (untuk pemulihan cepat); 10 versi + diff ringkas dikerjakan di F2 | Should |
| FR-CONTENT-07 | Soft delete + tempat sampah 30 hari sebelum hapus permanen | Should |
| FR-CONTENT-08 | Kepemilikan: Kontributor hanya dapat mengubah konten **miliknya sendiri** selama berstatus `draft`/`revision`; Editor dapat menyunting konten semua penulis sebelum terbit; konten terbit hanya dapat disunting Admin/Super Admin (FR-REVIEW-08). Diperiksa di server | Must |
| FR-CONTENT-09 | Validasi server-side: judul 5–120 karakter, ringkasan ≤ 300 karakter, isi ≤ 50.000 karakter | Must |
| FR-CONTENT-10 | Konten disimpan sebagai Markdown; hasil render disanitasi dengan allowlist tag/atribut (tanpa `script`, `style`, `on*`, `iframe` kecuali facade internal). Parser Markdown tunggal di-vendor (mode aman) dan terdokumentasi di `docs/setup.md` | Must |
| FR-CONTENT-11 | Setelah publish, tawarkan tautan publik + tombol "salin tautan" | Should |
| FR-CONTENT-12 | Jadwal terbit (semua jenis yang melewati review) dan kedaluwarsa (khusus pengumuman). Penegakan lewat predikat query `published_at <= NOW()` dan `end_at` (D12), **bukan** cron | Should |
| FR-CONTENT-13 | **Jenis** konten yang melewati alur review: berita, pengumuman, agenda. Halaman statis, ekskul, prestasi, fasilitas, dan data OSIS dikelola Admin/Editor langsung (status draft/published) tanpa antrean review, tetap tercatat di log aktivitas | Must |

#### 8.3.4 Media library (`FR-MEDIA`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-MEDIA-01 | Unggah gambar JPG/PNG/WebP; maks. 10 MB per file (batas hosting). **SVG, GIF animasi, dan HTML ditolak** (SVG dapat memuat skrip; motif SVG hanya berasal dari repo) | Must |
| FR-MEDIA-02 | Kompresi & resize **di browser** sebelum unggah (target ≤ 300 KB, sisi terpanjang ≤ 1600 px). Jika browser tidak dapat meng-encode WebP (hasil `toBlob` bukan `image/webp`), gunakan JPEG kualitas ±0,8. Server tetap memverifikasi dan me-re-encode (membuang EXIF/GPS) | Must |
| FR-MEDIA-03 | Server membuat **dua** varian saat unggah memakai GD: `thumb` 400 px dan `large` 1600 px, berformat WebP (JPEG bila GD tanpa dukungan WebP — dicek di onboarding 14.7). Maks. 2 file per media demi batas inode | Should |
| FR-MEDIA-04 | Nama file diacak (UUID/hash) + ekstensi tervalidasi via `finfo` | Must |
| FR-MEDIA-05 | Alt text wajib sebelum gambar dipakai di konten publik | Must |
| FR-MEDIA-06 | Direktori unggahan tidak mengeksekusi PHP (`.htaccess` + validasi) | Must |
| FR-MEDIA-07 | Media library menampilkan penggunaan (dipakai di konten mana) dan mencegah hapus jika masih dipakai | Should |
| FR-MEDIA-08 | Kuota tampilan: total ukuran unggahan vs batas hosting | Could |
| FR-MEDIA-09 | Mendukung PDF untuk lampiran (maks. 5 MB) dengan validasi MIME | Must |

**Acceptance criteria**
- Diberikan gambar 8 MB diunggah dari HP, ketika proses selesai, maka file tersimpan ≤ 300 KB dan halaman tetap menampilkan versi tajam pada layar 2x.
- Diberikan file `.php` diubah ekstensinya menjadi `.jpg`, ketika diunggah, maka ditolak karena MIME tidak cocok.
- Diberikan media masih dipakai di 2 berita, ketika admin menekan hapus, maka sistem menolak dan menampilkan daftar pemakaian.

#### 8.3.5 Alur review (`FR-REVIEW`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-REVIEW-00 | **Tidak ada persetujuan sendiri:** penulis tidak dapat menyetujui/menerbitkan kontennya sendiri (diperiksa di server). Pengecualian tunggal: FR-REVIEW-10 dan keadaan darurat Super Admin (tercatat khusus di log dengan alasan wajib) | Must |
| FR-REVIEW-01 | Status konten sesuai state machine di bawah: `draft` → `submitted` → `approved` → `published`; cabang `revision` (diminta revisi), `rejected` (ditolak), dan `archived` (di-unpublish) | Must |
| FR-REVIEW-02 | Reviewer melihat antrean dengan filter status, penulis, tipe, tanggal | Must |
| FR-REVIEW-03 | Reviewer dapat menyetujui, meminta revisi (wajib catatan), atau menolak (wajib alasan) | Must |
| FR-REVIEW-04 | Setiap keputusan tercatat di `review_logs` (aktor, aksi, catatan, waktu) | Must |
| FR-REVIEW-05 | Penulis menerima notifikasi in-app saat status berubah | Must |
| FR-REVIEW-06 | Konten `approved` otomatis `published` kecuali dijadwalkan | Should |
| FR-REVIEW-07 | Admin dapat `unpublish` kapan saja dengan alasan; konten berpindah ke `archived` (dapat disunting ulang menjadi `draft`) | Must |
| FR-REVIEW-08 | **(F2)** Konten yang sudah publish dan diedit menghasilkan revisi baru berstatus `submitted` (versi publik tetap tampil sampai disetujui). **Perilaku F1:** hanya Admin/Super Admin yang dapat menyunting konten terbit; snapshot sebelumnya disimpan (FR-CONTENT-06) dan perubahan tercatat di log; Editor/Kontributor mengajukan koreksi lewat konten baru atau catatan ke reviewer | Should |
| FR-REVIEW-09 | Target SLA review 3 hari kerja; badge "terlambat" jika melewati SLA | Could |
| FR-REVIEW-10 | **Jalur cepat pengumuman:** Admin/Super Admin dapat menerbitkan **pengumuman** langsung (mis. pembatalan mendesak). Item otomatis bertanda "diterbitkan tanpa review", muncul di antrean peninjauan pasca-terbit, dan memicu notifikasi ke Admin lain. Tidak berlaku untuk berita | Must |

**State machine**

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> submitted: kirim review
    submitted --> revision: minta revisi
    revision --> submitted: kirim ulang
    submitted --> approved: setujui
    approved --> published: terbit (langsung/terjadwal)
    published --> archived: unpublish
    archived --> draft: sunting ulang
    submitted --> rejected: tolak
    rejected --> draft: perbaiki
    published --> [*]
```

**Acceptance criteria**
- Diberikan kontributor menekan "Kirim review" tanpa thumbnail, ketika validasi berjalan, maka pengiriman ditolak dengan pesan yang jelas.
- Diberikan reviewer meminta revisi tanpa catatan, ketika menyimpan, maka sistem menolak.
- Diberikan penulis mencoba menyetujui kontennya sendiri, ketika aksi dikirim, maka ditolak server (403) dan tercatat.
- (F2) Diberikan konten diedit setelah publish, ketika disimpan, maka versi publik **tidak berubah** sampai revisi disetujui. (F1: hanya Admin yang dapat menyunting; snapshot lama tersimpan.)

#### 8.3.6 Manajemen OSIS (`FR-OSIS-ADMIN`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-OSIS-ADMIN-01 | CRUD periode (nama, tanggal mulai/selesai, status aktif) | Must |
| FR-OSIS-ADMIN-02 | Hanya satu periode aktif pada satu waktu | Must |
| FR-OSIS-ADMIN-03 | CRUD pengurus: jabatan, nama, kelas, foto, urutan, status tampil | Must |
| FR-OSIS-ADMIN-04 | CRUD program kerja: nama, bidang, deskripsi, target, status, tanggal | Must |
| FR-OSIS-ADMIN-05 | Menutup periode mengarsipkan struktur & program secara read-only | Should |
| FR-OSIS-ADMIN-06 | Menyalin struktur periode lalu sebagai starting point periode baru | Could |

#### 8.3.7 Moderasi aspirasi (`FR-ASPIRASI-ADMIN`) — F2

| ID | Requirement | Prioritas |
|---|---|---|
| FR-ASPIRASI-ADMIN-01 | Daftar aspirasi dengan filter status, kategori, tanggal, dan pencarian | Should |
| FR-ASPIRASI-ADMIN-02 | Ubah status + catatan internal; tanggapan dapat disimpan | Should |
| FR-ASPIRASI-ADMIN-03 | Tandai spam; spam tidak masuk hitungan | Should |
| FR-ASPIRASI-ADMIN-04 | Publikasikan versi tersunting (tanpa data pengirim) | Could |
| FR-ASPIRASI-ADMIN-05 | Ekspor CSV untuk laporan bulanan | Could |

#### 8.3.8 Pesan kontak (`FR-MSG`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-MSG-01 | Inbox pesan dengan status Baru/Dibaca/Dibalas/Arsip | Must |
| FR-MSG-02 | Tampilkan nama, kontak (jika diisi), subjek, isi, waktu, IP hash | Must |
| FR-MSG-03 | Tombol "Balas via WhatsApp" membuka `wa.me` dengan teks terisi (jika ada nomor) | Should |
| FR-MSG-04 | Tandai spam & hapus (soft delete) | Should |
| FR-MSG-05 | Badge jumlah pesan baru di sidebar | Should |

#### 8.3.9 Pengaturan situs (`FR-SET`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-SET-01 | Identitas: nama situs, tagline, logo, favicon, deskripsi meta default | Must |
| FR-SET-02 | Kontak: alamat, telepon sekolah, WhatsApp, email publik, Maps URL | Must |
| FR-SET-03 | Sosial media: Instagram, Facebook, YouTube, TikTok (opsional) | Must |
| FR-SET-04 | Statistik sekolah: NPSN, akreditasi, jumlah siswa, jumlah ekskul (manual) | Should |
| FR-SET-05 | Feature flag modul F2: aspirasi, galeri, unduhan, bilingual EN (semua default off sampai modulnya siap; komentar publik tidak ada, NG5). **Mode maintenance dipisah menjadi modul sendiri (8.3.14, `FR-MAINT`)** | Should |
| FR-SET-06 | SEO: title template, meta description, OG image default. Tanpa kolom analytics pihak ketiga (lihat FR-STATS-05, 15.2) | Should |
| FR-SET-07 | Pengaturan bahasa default & ketersediaan EN | Should |
| FR-SET-08 | Perubahan pengaturan dicatat di log | Must |

#### 8.3.10 Statistik (`FR-STATS`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-STATS-01 | Statistik kunjungan harian/bulanan tanpa cookie (hash IP+UA+salt harian) | Should |
| FR-STATS-02 | Konten terpopuler (berita/pengumuman) 7/30 hari | Should |
| FR-STATS-03 | Jumlah konten per status, pengguna aktif, aspirasi terbuka | Should |
| FR-STATS-04 | Estimasi hits harian vs batas hosting (indikatif) | Could |
| FR-STATS-05 | Tidak memakai analytics pihak ketiga di MVP. Bila kelak dievaluasi (F3), wajib lewat pembaruan CSP, kebijakan privasi, dan persetujuan pengunjung | Could |

#### 8.3.11 Log aktivitas (`FR-LOG`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-LOG-01 | Catat login, logout, gagal login, CRUD konten, publish/unpublish, perubahan pengguna, perubahan pengaturan, backup | Must |
| FR-LOG-02 | Field: aktor, aksi, entitas, ID entitas, ringkasan perubahan, IP hash, user agent, waktu | Must |
| FR-LOG-03 | Filter berdasarkan aktor, aksi, tanggal; pencarian | Should |
| FR-LOG-04 | Retensi 90 hari, lalu dihapus otomatis oleh lazy job pemeliharaan (bukan terkait mode maintenance) | Should |
| FR-LOG-05 | Log tidak dapat diedit pengguna biasa | Must |

#### 8.3.12 Backup & pemulihan (`FR-BACKUP`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-BACKUP-01 | Tombol "Unduh Backup Database" menghasilkan dump SQL **yang dialirkan (stream) langsung sebagai unduhan**, dibuat per tabel/potongan agar tidak melewati batas waktu ±60 detik dan memori. Tidak ada file backup yang tertinggal di server | Must |
| FR-BACKUP-02 | Backup manual (tanpa cron); pengingat mingguan di dashboard; fallback: ekspor lewat phpMyAdmin (dicantumkan di panduan) | Must |
| FR-BACKUP-03 | Panduan restore langkah demi langkah di halaman bantuan dan `docs/backup-restore.md` | Must |
| FR-BACKUP-04 | Verifikasi integritas: ringkasan jumlah tabel & baris ditampilkan setelah dump, dan checklist restore di lokal dijalankan bulanan | Should |
| FR-BACKUP-05 | **Unggahan (media):** diunduh lewat FTP/File Manager, atau ZIP per-bagian (per bulan unggah, maks ±50 MB/ZIP) yang dialirkan lalu dihapus. Tidak ada ZIP seluruh unggahan dalam satu proses | Should |
| FR-BACKUP-06 | Backup tidak berisi password plaintext (hash tetap ada) | Must |
| FR-BACKUP-07 | Backup apa pun yang sempat tersimpan di server memakai nama acak, berada di direktori tertutup (`Require all denied`), dan dihapus otomatis ≤ 24 jam atau setelah diunduh | Must |

#### 8.3.13 Redirect & tautan (`FR-REDIRECT`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-REDIRECT-01 | Tabel redirect 301/302 yang dapat dikelola admin | Should |
| FR-REDIRECT-02 | Redirect otomatis dibuat saat slug berubah | Should |
| FR-REDIRECT-03 | Deteksi loop redirect | Must |

#### 8.3.14 Mode maintenance (`FR-MAINT`) — baru di v1.1

Tujuan: saat pengembang/admin sedang memperbaiki, memigrasi data, atau memulihkan backup, **seluruh situs ditutup untuk publik** dan hanya Super Admin dan Admin yang tetap dapat mengakses (publik maupun panel admin).

| ID | Requirement | Prioritas |
|---|---|---|
| FR-MAINT-01 | Saklar "Mode Maintenance" (ON/OFF) di Sistem → Pengaturan (kartu tersendiri, bukan terkubur di tab lain). Dapat dioperasikan oleh **Super Admin dan Admin**. Default: OFF | Must |
| FR-MAINT-02 | Saat **ON**, **semua** URL publik (beranda, berita, pengumuman, agenda, profil, OSIS, pencarian, kontak, aspirasi, `sitemap.xml`, redirect, dan halaman 404) menampilkan halaman maintenance, bukan konten. Tidak ada kebocoran konten lewat pencarian, sitemap, atau pratinjau. **Pengecualian:** `robots.txt` adalah berkas statis yang dilayani Apache dan tetap berstatus 200 (robots.txt yang 5xx dapat membuat crawler berhenti merayapi seluruh situs) | Must |
| FR-MAINT-03 | Respons memakai **HTTP 503 Service Unavailable** + header `Retry-After` (nilai dari pengaturan, default 3600 detik) + `X-Robots-Tag: noindex` + `Cache-Control: no-store`. Tujuannya agar mesin pencari tidak mengindeks halaman maintenance dan tidak menghapus indeks yang sudah ada | Must |
| FR-MAINT-04 | **Pengecualian akses:** pengguna yang login sebagai Super Admin atau Admin melihat situs normal (publik dan `/admin/*`) dengan **banner tetap** di atas halaman: "Mode maintenance AKTIF — pengunjung melihat halaman maintenance" + tautan cepat untuk menonaktifkan. Peran lain (Editor, Kontributor) dan pengunjung tanpa login **tidak** dapat mengakses apa pun selain yang tercantum di FR-MAINT-05 | Must |
| FR-MAINT-05 | **Daftar putih rute** yang tetap terbuka saat ON: `/admin/login` (dan proses logout) agar admin dapat masuk, serta aset statis halaman maintenance (`/assets/*`). Editor/Kontributor yang berhasil login diarahkan ke halaman maintenance dan sesinya diakhiri dengan pesan "Situs sedang dalam pemeliharaan; hanya Admin yang dapat masuk" | Must |
| FR-MAINT-06 | Semua permintaan **non-GET** dari non-admin (kirim form kontak/aspirasi, endpoint ringan) ditolak dengan 503 dan **tidak menulis ke database**. Pengunjung diberi tahu jelas bahwa pesannya tidak terkirim (tidak ada kehilangan diam-diam) | Must |
| FR-MAINT-07 | Halaman maintenance: **statis, ringan (≤ 15 KB total), tanpa query DB**, tanpa JS wajib, memakai logo + design token, mendukung tema gelap otomatis, aksesibel (WCAG AA, `lang="id"`, `role="status"` pada pesan). Isi: judul, penjelasan singkat, perkiraan selesai **opsional (teks bebas, bukan hitung mundur otomatis)**, kontak darurat (WhatsApp/Instagram sekolah dari pengaturan, di-cache ke berkas), dan disclaimer "situs tidak resmi" | Must |
| FR-MAINT-08 | Pesan maintenance dapat diubah admin (judul, isi singkat, perkiraan selesai) dan nilainya disalin ke berkas cache statis `storage/maintenance.html` saat saklar diaktifkan, sehingga **halaman tetap tampil walau database mati** | Must |
| FR-MAINT-09 | **Fail-safe 1 — tahan DB mati:** bila koneksi database gagal di request publik, sistem otomatis menampilkan halaman maintenance 503 (bukan pesan error/stack trace) dan mencatat ke log aplikasi | Must |
| FR-MAINT-10 | **Fail-safe 2 — kunci darurat lewat berkas:** keberadaan berkas `config/maintenance.lock` (dibuat/dihapus lewat FTP/File Manager) memaksa mode maintenance ON **tanpa** bergantung pada database. Berguna saat restore backup atau DB bermasalah. Saklar di panel tidak dapat mengalahkan lock; untuk membuka kembali situs, hapus lock **dan** pastikan saklar OFF. Panel menampilkan peringatan "Terkunci oleh berkas" bila lock ada | Should |
| FR-MAINT-11 | **Fail-safe 3 — tidak mengunci diri:** (a) saklar menampilkan dialog konfirmasi bernama ("Aktifkan mode maintenance? Pengunjung tidak dapat membuka situs"); (b) saklar hanya dapat diaktifkan oleh akun yang sedang login dan memastikan akun itu sendiri tetap lolos pengecualian; (c) tersedia minimal 2 Super Admin sehingga tidak ada satu akun pun yang menjadi titik tunggal (selaras dengan syarat MVP) | Must |
| FR-MAINT-12 | **Cache:** saat saklar berubah, seluruh cache HTML (14.3.1) dikosongkan; saat ON, halaman publik tidak pernah disajikan dari cache kepada non-admin; saat OFF kembali, cache dibangun ulang bertahap. Pemeriksaan maintenance dilakukan **sebelum** pembacaan cache | Must |
| FR-MAINT-13 | **Lazy job & statistik:** saat ON, lazy job pemeliharaan tetap berjalan hanya pada request admin; hits pengunjung tidak dicatat ke `page_views` (agar statistik tidak tercemar); jumlah request ditolak dapat dihitung di log aplikasi sebagai ringkasan harian | Should |
| FR-MAINT-14 | Pencatatan: setiap ON/OFF dicatat di log aktivitas (aktor, waktu, alasan singkat opsional, nilai `Retry-After`). Dashboard admin menampilkan lencana merah "MAINTENANCE" selama aktif | Must |
| FR-MAINT-15 | **Mode pratinjau tamu (opsional, F2):** Admin dapat membuat tautan pratinjau sekali-pakai berumur pendek untuk menunjukkan situs ke pembina/penguji saat maintenance tanpa memberi akun | Could |

**Aturan penegakan (implementasi):**
1. Pemeriksaan maintenance berada **paling awal** di *front controller* (`public/index.php`), sebelum router, cache, pencarian, dan lazy job.
2. Urutan: (a) cek `config/maintenance.lock`; (b) bila tidak ada, baca flag dari `settings.maintenance_mode` (disimpan juga di berkas `storage/state/maintenance.json` agar bisa dibaca tanpa DB pada request publik tanpa sesi); (c) bila ON, tentukan peran dari sesi; (d) Super Admin/Admin → lanjut normal + banner; selain itu → 503.
3. Penentuan peran dari sesi memakai penyimpanan sesi **berbasis berkas** yang sama dengan panel admin (tanpa DB); cookie sesi hanya diterbitkan saat login, bukan ke pengunjung biasa. Bila sesi tak valid atau berkas sesi tak terbaca, perlakukan sebagai non-admin.
4. **Batasan yang diketahui:** berkas unggahan dan aset statis yang diakses langsung oleh Apache (mis. `/uploads/…`) tidak melewati PHP, sehingga **tidak** terblokir kecuali dialihkan lewat aturan rewrite. Konten sensitif tidak boleh berada di unggahan publik (selaras Bab 15), sehingga ini diterima sebagai risiko rendah; penutupan penuh bersifat opsional lewat rewrite `/uploads/*` → penjaga PHP (dengan biaya hit tambahan, tidak direkomendasikan di hosting gratis).

**Kriteria penerimaan:**
- Diberikan mode maintenance ON, ketika pengunjung membuka URL publik mana pun, maka ia melihat halaman maintenance dengan status 503 dan header `Retry-After`.
- Diberikan mode ON dan Editor login, ketika ia mencoba membuka dashboard, maka ia diarahkan ke halaman maintenance dan sesi diakhiri.
- Diberikan mode ON dan Admin login, ketika membuka beranda dan `/admin`, maka situs tampil normal dengan banner maintenance.
- Diberikan database tidak dapat dihubungi, ketika pengunjung membuka beranda, maka halaman maintenance 503 tampil tanpa error mentah.
- Diberikan berkas `config/maintenance.lock` ada, ketika admin menonaktifkan saklar di panel, maka situs **tetap** maintenance sampai berkas dihapus.

### 8.4 Notifikasi in-app (`FR-NOTIF`)

| ID | Requirement | Prioritas |
|---|---|---|
| FR-NOTIF-01 | Bell di header admin dengan jumlah notifikasi belum dibaca | Should |
| FR-NOTIF-02 | Notifikasi untuk: konten dikirim, disetujui, perlu revisi, ditolak, pesan baru; aspirasi baru (F2) | Must |
| FR-NOTIF-03 | Tandai dibaca/baca semua | Should |
| FR-NOTIF-04 | Tanpa email/push; hanya in-app | Must |

### 8.5 Traceability (ringkas)

| Requirement | User story | Modul |
|---|---|---|
| FR-HOME, FR-ANN | US-01 | Beranda/Pengumuman |
| FR-SEARCH | US-02 | Pencarian |
| FR-NEWS | US-03 | Berita |
| FR-I18N | US-04 | Global |
| FR-THEME | US-05 | Global |
| FR-PROF, FR-PRESTASI, FR-FAS | US-06 | Profil/Prestasi/Fasilitas |
| FR-KONTAK | US-07 | Kontak |
| FR-ASPIRASI | US-08 | OSIS |
| FR-CONTENT, FR-REVIEW | US-09, US-10 | Admin |
| FR-OSIS, FR-OSIS-ADMIN | US-11 | OSIS |
| FR-REVIEW | US-12 | Admin |
| FR-USER, FR-AUTH | US-13 | Admin |
| FR-BACKUP | US-14 | Admin |
| FR-MAINT | US-19 (baru) | Admin/Global |
| FR-LOG | US-15 | Admin |
| FR-AGENDA | US-16 | Agenda |
| FR-DL | US-17 | Unduhan |
| FR-GALERI | US-18 | Galeri |

---

## 9. Peran & Matriks Izin

### 9.1 Definisi peran

| Peran | Siapa | Prinsip |
|---|---|---|
| **Super Admin** | Pemilik proyek (Rezky) + 1 wakil tepercaya | Kendali penuh; satu-satunya yang mengubah pengaturan, mengelola pengguna, backup/restore, dan menghapus permanen. Mode maintenance dapat dioperasikan Admin juga |
| **Admin** | Ketua OSIS, Wakil Ketua, Pembina OSIS | Menjaga kualitas: review, publish, unpublish, kelola periode & pengurus, reset password Editor/Kontributor |
| **Editor** | Sekretaris OSIS | Menulis & menyunting konten, mengirim untuk review; tidak dapat publish |
| **Kontributor** | Bendahara & anggota OSIS terpilih | Menulis draft milik sendiri dan mengirim untuk review |

> Rasional: pemisahan **penulis** dan **penerbit** mencegah satu orang menerbitkan konten bermasalah tanpa kontrol. Pembina diberi peran Admin agar dapat menghentikan publikasi.

### 9.2 Matriks izin

| Aksi | Super Admin | Admin | Editor | Kontributor |
|---|:--:|:--:|:--:|:--:|
| Login & dashboard | ✅ | ✅ | ✅ | ✅ |
| Buat konten | ✅ | ✅ | ✅ | ✅ |
| Edit konten sendiri (draft/revisi) | ✅ | ✅ | ✅ | ✅ |
| Edit konten orang lain (belum terbit) | ✅ | ✅ | ✅ | ❌ |
| Edit konten yang sudah terbit (F1) | ✅ | ✅ | ❌ | ❌ |
| Kirim untuk review | ✅ | ✅ | ✅ | ✅ |
| Review / setujui / tolak | ✅ | ✅ | ❌ | ❌ |
| Publish / unpublish | ✅ | ✅ | ❌ | ❌ |
| Hapus draft sendiri | ✅ | ✅ | ✅ | ✅ |
| Hapus konten terbit | ✅ | ✅ | ❌ | ❌ |
| Hapus permanen (tempat sampah) | ✅ | ❌ | ❌ | ❌ |
| Unggah media | ✅ | ✅ | ✅ | ✅ |
| Hapus media (Editor: hanya milik sendiri) | ✅ | ✅ | ✅* | ❌ |
| Kelola kategori/tag | ✅ | ✅ | ✅ | ❌ |
| Kelola periode & pengurus OSIS | ✅ | ✅ | ❌ | ❌ |
| Kelola program kerja | ✅ | ✅ | ✅ | ❌ |
| Lihat aspirasi (F2; isinya sensitif) | ✅ | ✅ | ❌ | ❌ |
| Ubah status aspirasi (F2) | ✅ | ✅ | ❌ | ❌ |
| Menerbitkan konten sendiri tanpa review | ⚠️ darurat | ⚠️ hanya pengumuman (FR-REVIEW-10) | ❌ | ❌ |
| Publikasikan aspirasi tersunting | ✅ | ✅ | ❌ | ❌ |
| Lihat pesan kontak | ✅ | ✅ | ✅ | ❌ |
| Tandai/balas pesan | ✅ | ✅ | ✅ | ❌ |
| Lihat statistik | ✅ | ✅ | ✅ | ❌ |
| Lihat log aktivitas | ✅ | ✅ | ❌ | ❌ |
| Kelola pengguna | ✅ | ❌ | ❌ | ❌ |
| Reset password Editor/Kontributor | ✅ | ✅ | ❌ | ❌ |
| Reset password Admin/Super Admin | ✅ | ❌ | ❌ | ❌ |
| Ubah pengaturan situs | ✅ | ❌ | ❌ | ❌ |
| Backup / restore | ✅ | ❌ | ❌ | ❌ |
| Aktifkan/nonaktifkan mode maintenance (FR-MAINT) | ✅ | ✅ | ❌ | ❌ |
| Akses situs & panel saat mode maintenance ON | ✅ | ✅ | ❌ (diarahkan ke halaman maintenance) | ❌ (diarahkan ke halaman maintenance) |
| Hapus berkas `config/maintenance.lock` (kunci darurat, via FTP) | ✅ (pemegang akses hosting) | — | — | — |

### 9.3 Aturan tambahan

1. **Tidak ada persetujuan sendiri** (FR-REVIEW-00). Karena Ketua, Wakil, dan Pembina sama-sama Admin, selalu ada setidaknya satu reviewer lain.
2. **Aspirasi adalah data sensitif:** hanya Admin/Super Admin yang dapat melihatnya.
3. **Tidak ada akun bersama.** Setiap pengurus memakai akun sendiri agar log bermakna.
4. **Least privilege:** Kontributor tidak dapat melihat konten orang lain yang belum terbit.
5. **Pembina dapat meminta takedown** kapan pun; konten masuk `archived` dengan alasan tercatat.
6. **Pergantian periode:** akun pengurus lama dinonaktifkan (bukan dihapus) agar riwayat penulis tetap utuh.
7. **Super Admin minimal 2 orang** (pemilik + wakil tepercaya) untuk menghindari lockout dan titik tunggal; menjadi syarat MVP (FR-MAINT-11).
8. (*) Editor hanya dapat menghapus media miliknya sendiri.

---

## 10. Model Data & ERD

### 10.1 Konvensi database

- MySQL 5.7+/MariaDB, engine **InnoDB**, charset `utf8mb4`, collation `utf8mb4_unicode_ci`.
- Primary key `id INT UNSIGNED AUTO_INCREMENT` untuk tabel konten/master; `BIGINT UNSIGNED` hanya untuk tabel log yang tumbuh cepat (`activity_logs`, `review_logs`, `notifications`, `login_attempts`, `page_views`, `content_revisions`). DDL di Lampiran C adalah acuan.
- Semua tabel konten punya `created_at`, `updated_at` (DATETIME, **UTC**; koneksi menjalankan `SET time_zone = '+00:00'`, konversi ke `Asia/Jakarta` hanya saat tampil).
- Soft delete memakai `deleted_at` (NULL = aktif) pada tabel konten & pengguna.
- Slug unik per tabel; index pada kolom filter (`status`, `published_at`, `category_id`).
- Nama tabel `snake_case` plural. **Integritas relasi dijaga di aplikasi**; foreign key database bersifat opsional (`ON DELETE RESTRICT`) dan baru dipasang pada relasi inti bila impor/restore di hosting terbukti lancar.
- Hindari kata cadangan SQL sebagai nama kolom (mis. `rank` → `placement`); `key`, `value`, `type`, `group` pada `settings` selalu diberi backtick.
- Rahasia (kredensial, pepper) **tidak** disimpan di tabel `settings`; hanya di `config/` yang tertutup.
- Tidak menyimpan data pribadi sensitif (NISN, NIK, alamat rumah, nomor HP siswa).

### 10.2 Entitas utama

| Entitas | Tabel | Fungsi |
|---|---|---|
| Pengguna | `users` | Akun admin/OSIS + peran |
| Sesi | — (tanpa tabel) | Sesi PHP **berbasis berkas** di direktori tertutup `storage/sessions/`, agar peran dapat dibaca saat DB mati (FR-MAINT) |
| Log | `activity_logs`, `login_attempts` | Audit & keamanan |
| Pengaturan | `settings` | Key-value konfigurasi situs |
| Kategori | `categories` | Kategori berita |
| Tag | `tags`, `post_tags` | Taksonomi |
| Berita | `posts` | Artikel berita |
| Pengumuman | `announcements` | Info singkat + masa berlaku |
| Agenda | `events` | Kegiatan |
| Halaman | `pages` | Profil, akademik, tentang, privasi |
| Ekskul | `extracurriculars` | Data ekskul |
| Guru & tendik | `staff_members` | Nama + jabatan/mapel (tanpa NIP/kontak pribadi) |
| Prestasi | `achievements` | Prestasi siswa |
| Fasilitas | `facilities` | Fasilitas sekolah |
| Galeri | `albums`, `album_items` | Album foto/video |
| Unduhan | `downloads` | Dokumen publik |
| Media | `media` | File unggahan + metadata |
| OSIS periode | `osis_periods` | Periode kepengurusan |
| OSIS pengurus | `osis_members` | Struktur pengurus |
| OSIS program | `osis_programs` | Program kerja |
| Aspirasi | `aspirations` | Aspirasi siswa + status |
| Pesan | `contact_messages` | Inbox form kontak |
| Review | `review_logs` | Riwayat keputusan |
| Revisi | `content_revisions` | Versi konten |
| Notifikasi | `notifications` | Notifikasi in-app |
| Redirect | `redirects` | 301/302 |
| Statistik | `page_views` (agregat harian) | Kunjungan tanpa cookie |
| Terjemahan | `translations` (dibuat di F2) | Field EN opsional per entitas |

### 10.3 Relasi kunci

```mermaid
erDiagram
    users ||--o{ posts : menulis
    users ||--o{ review_logs : memutuskan
    users }o--|| osis_periods : "tergabung (opsional)"
    categories ||--o{ posts : mengklasifikasi
    posts }o--o{ tags : "post_tags"
    osis_periods ||--o{ osis_members : memiliki
    osis_periods ||--o{ osis_programs : memiliki
    osis_periods ||--o{ aspirations : menerima
    albums ||--o{ album_items : berisi
    media ||--o{ posts : "thumbnail"
    media ||--o{ album_items : "file"
    announcements }o--o{ media : "lampiran"
    posts ||--o{ content_revisions : "riwayat"
    pages ||--o{ content_revisions : "riwayat"
    announcements ||--o{ content_revisions : "riwayat"
```

### 10.4 Ringkasan field penting

**`users`**: `id`, `username` (unik), `password_hash`, `display_name`, `role` ENUM(`super_admin`,`admin`,`editor`,`contributor`), `osis_position`, `osis_period_id`, `avatar_media_id`, `is_active`, `must_change_password`, `last_login_at`, `failed_attempts`, `locked_until`, `deleted_at`.

**`posts`**: `id`, `title`, `slug` (unik), `excerpt`, `content` (MEDIUMTEXT), `category_id`, `thumbnail_id`, `author_id`, `status` ENUM(`draft`,`submitted`,`revision`,`approved`,`published`,`archived`,`rejected`), `is_featured`, `published_at`, `views`, `lang`, `deleted_at`.

**`announcements`**: `id`, `title`, `slug`, `content`, `priority` ENUM(`normal`,`important`,`urgent`), `is_pinned`, `start_at`, `end_at`, `attachment_media_id`, `status`, `author_id`, `lang`.

**`events`**: `id`, `title`, `slug`, `description`, `start_at`, `end_at`, `all_day`, `location`, `organizer`, `category`, `status`, `author_id`.

**`achievements`**: `id`, `title`, `level` ENUM(`school`,`district`,`regency`,`province`,`national`,`international`), `placement`, `year`, `participant_display` ENUM(`full`,`initial`), `participant_name`, `class`, `mentor`, `photo_id`, `description`, `status`.

**`extracurriculars`**: `id`, `name`, `slug`, `category`, `description`, `mentor`, `schedule`, `location`, `join_info`, `photo_id`, `is_active`, `sort_order`.

**`aspirations`**: `id`, `ticket_code`, `category`, `content`, `contact_optional`, `status` ENUM(`new`,`in_progress`,`done`,`rejected`,`spam`), `internal_note`, `public_response`, `ip_hash`, `period_id`, `handled_by`, `handled_at`.

**`settings`**: `key` (PK), `value` (TEXT), `type` (`string`,`int`,`bool`,`json`), `group`, `updated_by`, `updated_at`. Kunci maintenance (daftar lengkap di C.3 butir 9): `maintenance_mode`, `maintenance_title`, `maintenance_message`, `maintenance_eta_text`, `maintenance_retry_after`, `maintenance_started_at`. Nilainya disalin ke `storage/state/maintenance.json` dan `storage/maintenance.html` saat saklar berubah (FR-MAINT-08).

**`media`**: `id`, `filename`, `original_name`, `mime`, `size`, `width`, `height`, `path`, `variants` (JSON), `alt_text`, `credit`, `uploaded_by`, `created_at`.

**`activity_logs`**: `id`, `user_id`, `action`, `entity_type`, `entity_id`, `summary`, `ip_hash`, `user_agent`, `created_at`.

Skema DDL lengkap ada di [Lampiran C](#lampiran-c--erd--skema-database).

### 10.5 Aturan retensi data

| Data | Retensi | Alasan |
|---|---|---|
| Berita/pengumuman | Permanen (arsip) | Nilai historis |
| Aspirasi selesai | 12 bulan (spam: 30 hari) | Evaluasi program; minimisasi data |
| `ip_hash` pada aspirasi | 30 hari lalu NULL | Hanya untuk rate limit |
| Pesan kontak | 12 bulan (spam: 30 hari) | Tindak lanjut |
| `ip_hash` pada pesan kontak | 30 hari lalu NULL | Hanya untuk rate limit |
| Log aktivitas | 90 hari | Audit ringan |
| Login attempts | 30 hari | Keamanan |
| Draft terhapus | 30 hari (tempat sampah) | Pemulihan |
| Statistik agregat | 2 tahun | Tren tahunan |
| Backup | Tidak disimpan di server (diunduh lalu dihapus, FR-BACKUP-07); salinan 3 versi terakhir ada di Drive/lokal pengelola | Ruang hosting & keamanan |

---

## 11. Alur Kerja Admin & Wireframe

### 11.1 Prinsip UX admin

1. **Mobile-first juga di admin** — pengurus menulis dari HP.
2. **Tiga klik maksimal** dari dashboard ke aksi utama (tulis berita, review).
3. **Status selalu terlihat** — badge warna konsisten di seluruh aplikasi.
4. **Tidak ada kehilangan data** — autosave + konfirmasi saat meninggalkan form.
5. **Bahasa manusia, bukan kode** — "Menunggu review", bukan `submitted`.

### 11.2 Struktur navigasi admin

```
Dashboard
├── Konten
│   ├── Berita
│   ├── Pengumuman
│   ├── Agenda
│   ├── Halaman
│   ├── Ekstrakurikuler
│   ├── Prestasi
│   ├── Fasilitas
│   ├── Galeri
│   └── Unduhan
├── OSIS
│   ├── Periode
│   ├── Pengurus
│   ├── Program Kerja
│   └── Aspirasi   (F2)
├── Interaksi
│   ├── Pesan Kontak
│   └── Notifikasi
├── Media
├── Statistik
└── Sistem
    ├── Pengguna
    ├── Pengaturan
    ├── Mode Maintenance   (saklar + pesan + Retry-After; Super Admin & Admin)
    ├── Log Aktivitas
    ├── Redirect
    └── Backup
```

### 11.3 Dashboard

Kartu ringkas: **Menunggu review** (jumlah), **Perlu revisi** (milik saya), **Draft saya**, **Aspirasi baru** (F2), **Pesan baru**, **Konten terbit bulan ini**. Di bawahnya: aktivitas terbaru (5 log), pengingat backup, dan tautan cepat "Tulis berita".

### 11.4 Alur publish (end-to-end)

```mermaid
sequenceDiagram
    participant K as Kontributor
    participant S as Sistem
    participant R as Reviewer (Admin)
    participant P as Publik
    K->>S: Simpan draft
    K->>S: Kirim review
    S->>R: Notifikasi + antrean
    alt Disetujui
        R->>S: Approve
        S->>P: Terbitkan (atau jadwalkan)
    else Perlu revisi
        R->>S: Minta revisi + catatan
        S->>K: Notifikasi
        K->>S: Perbaiki & kirim ulang
    end
```

### 11.5 Wireframe teks — halaman publik utama

**Home (mobile)**

```
┌─────────────────────────────┐
│ [logo] SMAN 2 BANAMA TINGANG│  ← header sticky
│                    ☰  🔍  🌙 │
├─────────────────────────────┤
│  HERO                       │
│  "Belajar, Berkarya,        │
│   Berbudaya"                │
│  [Lihat Pengumuman]         │
│  [Kenali Sekolah]           │
│  (motif Dayak opasitas 8%)  │
├─────────────────────────────┤
│  PENGUMUMAN TERBARU   [3]   │
│  ┌───────────────────────┐  │
│  │ 🔴 Mendesak · 20 Nov  │  │
│  │ Jadwal UTS Ganjil     │  │
│  └───────────────────────┘  │
├─────────────────────────────┤
│  BERITA               [>]   │
│  [thumb] Judul berita...    │
│  [thumb] Judul berita...    │
├─────────────────────────────┤
│  SOROTAN OSIS               │
│  Program kerja unggulan     │
├─────────────────────────────┤
│  AGENDA MENDATANG           │
│  25 Nov · Upacara...        │
├─────────────────────────────┤
│  [Profil] [Prestasi]        │
│  [Fasilitas] [Kontak]       │
├─────────────────────────────┤
│  FOOTER: alamat, sosmed,    │
│  disclaimer, privasi        │
└─────────────────────────────┘
```

**Halaman detail berita**

```
Breadcrumb: Beranda / Berita / Judul
Kategori · 22 November 2026 · oleh Rani
─────────────────────────────
JUDUL BERITA
Ringkasan (lead)
[Foto utama + caption/kredit]
Isi artikel...
Tag: #OSIS #Kegiatan
[Bagikan] [Salin tautan]
─────────────────────────────
Berita terkait
```

Wireframe halaman lain ada di [Lampiran B](#lampiran-b--wireframe-teks).

---

## 12. Design System

### 12.1 Prinsip visual

1. **Identitas dari logo, bukan tema generik.** Navy–cyan–emas–krem diturunkan langsung dari logo sekolah; tidak memakai template berbayar yang menyisakan teks asing.
2. **Terbaca di HP 3G sebelum cantik.** Kontras, ukuran teks, dan berat halaman diprioritaskan.
3. **Budaya sebagai aksen, bukan wallpaper.** Motif Dayak Ngaju hadir halus (≤ 16% opasitas) dan tidak pernah menutupi konten.
4. **Konsisten, bukan ramai.** Satu keluarga font, satu skala spacing, satu bahasa ikon.
5. **Ramah sentuhan.** Target minimal 44×44 px untuk aksi utama.

### 12.2 Palet warna

**Warna inti (diekspor dari `logo.png`, 391×391):**

| Token | Hex | Asal logo | Peran |
|---|---|---|---|
| `navy` | `#103E46` | Border perisai | Header/footer, teks utama |
| `cyan` | `#45C1D3` | Cincin cyan | Aksen dekoratif, ikon |
| `gold` | `#EB8B10` | Perisai emas | Aksen dekoratif, badge |
| `teal` | `#1EA08D` | Topi wisuda | Sekunder, tag OSIS |
| `maroon` | `#741F19` | Dasar perisai | Aksen budaya, status penting |
| `cream` | `#FBE4C1` | Latar dalam perisai | Permukaan aksen |
| `ink` | `#0F2E36` | Outline | Teks isi |

**Token semantik (light/dark):**

| Token | Light | Dark | Pemakaian |
|---|---|---|---|
| `bg` | `#FDF8F0` | `#06161A` | Latar halaman |
| `surface` | `#FFFFFF` | `#0C242A` | Kartu, panel, modal |
| `surface-alt` | `#F7EEDD` | `#113038` | Section bergantian, header tabel |
| `text` | `#0F2E36` | `#F4EDE1` | Teks isi & judul |
| `text-muted` | `#4A6469` | `#B9C9CB` | Metadata |
| `text-subtle` | `#566B70` | `#93A8AB` | Caption, placeholder |
| `primary` | `#0E4C59` | `#45C1D3` | Tombol utama, link |
| `on-primary` | `#FFFFFF` | `#04191D` | Teks di atas primary |
| `secondary` | `#1B7F6E` | `#4FCBAE` | Tombol sekunder |
| `on-secondary` | `#FFFFFF` | `#04211B` | Teks di atas secondary |
| `accent-text` | `#0A6A77` | `#7BDCE8` | Teks beraksen cyan |
| `gold-text` | `#8A5A00` | `#F6CE6F` | Teks beraksen emas |
| `on-gold` | `#3A2600` | `#2A1A00` | Teks di atas emas |
| `danger` | `#B3261E` | `#FF9C93` | Error, hapus |
| `success` | `#1B7A4B` | `#57D394` | Sukses |
| `warning` | `#8A5300` | `#F0B84E` | Peringatan |
| `border` | `#94815F` | `#5A7F87` | Border input & komponen |
| `border-subtle` | `#E3D5BC` | `#254249` | Pemisah dekoratif |
| `focus` | `#0A6A77` | `#7BDCE8` | Focus ring |

**Aturan kontras (terukur, WCAG 2.2 AA):**
- Teks utama/latar: 13,6:1 (light), 15,9:1 (dark) — lulus.
- `cyan` dan `gold` **hanya dekoratif** (2,0:1 dan 2,4:1 sebagai teks) — teks wajib memakai `accent-text`/`gold-text`.
- Putih di atas `gold` = 2,55:1 → **dilarang**; gunakan `on-gold`.
- `border-subtle` tidak boleh menjadi border input (1,45:1); input memakai `border`.
- Dark mode **bukan inversi**: navy header tetap navy, krem tetap krem dengan tinta gelap.

### 12.3 Tipografi

| Peran | Font | Ukuran mobile → desktop | Weight |
|---|---|---|---|
| Display (hero) | Plus Jakarta Sans | 40 → 56 px | 800 |
| H1 | Plus Jakarta Sans | 32 → 44 px | 700 |
| H2 | Plus Jakarta Sans | 26 → 34 px | 700 |
| H3 | Plus Jakarta Sans | 21 → 26 px | 600 |
| Body | Plus Jakarta Sans | 16 px (line-height 1.65) | 400 |
| Body large | Plus Jakarta Sans | 18 px | 400 |
| Caption | Plus Jakarta Sans | 13 px | 400 |
| Overline | Plus Jakarta Sans | 12 px, tracking .08em, uppercase | 700 |

- **Satu file variable font** (`woff2`, subset latin, ≤ 60 KB), self-hosted, `font-display: swap`, preload.
- Fallback: `system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif`.
- Tanpa Google Fonts CDN (hemat request + privasi). Jika `saveData`/2G, lewati webfont.
- Panjang baris isi 60–72 karakter (`max-width: 68ch`).
- `text-wrap: balance` untuk heading; `clamp()` untuk skala responsif.
- Angka tabel memakai `font-variant-numeric: tabular-nums`.

### 12.4 Spacing, radius, shadow, grid

**Spacing (grid 4 px):** 4 · 8 · 12 · 16 · 20 · 24 · 32 · 40 · 48 · 64 · 80 · 96 · 128.
Ritme section: 48 px mobile → 64–96 px desktop.

**Radius:** 4 (checkbox) · 6 (input/badge) · 8 (tombol) · 12 (kartu) · 16 (modal) · 24 (hero) · full (pill/avatar).

**Shadow (bertinta navy, bukan hitam):**
```css
--shadow-sm: 0 1px 2px rgba(15,46,54,.06), 0 1px 1px rgba(15,46,54,.04);
--shadow-md: 0 4px 12px rgba(15,46,54,.08), 0 1px 3px rgba(15,46,54,.06);
--shadow-lg: 0 12px 32px rgba(15,46,54,.12);
--focus-ring: 0 0 0 2px #FDF8F0, 0 0 0 5px #0A6A77;
```
Di dark mode, elevasi memakai `surface` → `surface-alt` + border 1 px (bayangan tidak terbaca).

**Breakpoint:** 360 (`xs`) · 480 (`sm`) · 640 (`md`) · 768 (`lg`) · 1024 (`xl`) · 1280 (`2xl`).
**Container:** maks 1200 px; artikel 720 px. **Grid:** 4 kolom mobile, 8 tablet, 12 desktop; gutter 16–32 px.
**Kartu berita:** 1 kolom < 640, 2 kolom 640–1023, 3 kolom ≥ 1024 (maks 3).

### 12.5 Inventaris komponen

| Kelompok | Komponen | Catatan wajib |
|---|---|---|
| Navigasi | Skip link, header sticky, drawer mobile, breadcrumb, pagination, bottom-nav mobile | `aria-current`, fokus terperangkap, Esc menutup |
| Konten | Hero, section header, kartu berita, kartu pengumuman, kartu ekskul, kartu pengurus, kartu prestasi, kartu fasilitas | Seluruh kartu dapat diklik via satu `<a>`; rasio gambar tetap |
| Status | Badge kategori, badge prioritas, badge status, alert, toast, empty state, skeleton | Jangan hanya warna — selalu ada teks/ikon |
| Form | Input, textarea, select native, checkbox/radio, upload, search, aspirasi | Label terlihat, error spesifik, `aria-invalid`, target 44 px |
| Overlay | Modal, drawer filter, lightbox galeri | `<dialog>` native, fokus trap, kembalikan fokus |
| Data | Tabel responsif, timeline, statistik angka, accordion FAQ | `<caption>`, `scope`, wrapper scroll + label |
| Media | Gambar responsif, video facade YouTube, peta statis | `srcset`, `width/height`, lazy, klik-untuk-muat |
| Global | Footer, back-to-top, language switch, theme toggle | Kontras di navy, label aksesibel |

State minimum semua komponen interaktif: `default`, `hover` (hanya perangkat hover), `focus-visible`, `active`, `disabled`, `loading`. Form menambah `error`, `success`, `readonly`.

### 12.6 Motif Dayak Ngaju

| Motif | Pemakaian | Opasitas | Larangan |
|---|---|---|---|
| **Batang Garing** | Pemisah section, footer, halaman sejarah | 6–10% light, 8–14% dark | Di belakang teks isi; dicerminkan/dipotong |
| **Burung Enggang** | Watermark hero sudut, kartu OSIS, footer | 8–12% light, 10–16% dark | Dikartunkan; menutupi wajah di foto |
| **Ukiran/pucuk rebung** | Divider, bingkai kutipan | 10–15% sebagai garis | Wallpaper rapat; area form |
| **Ornamen maroon/emas** | Badge acara, header agenda, kartu prestasi | Solid, area kecil | > 15% luas viewport |

- Format **SVG inline** (≤ 8 KB), `aria-hidden="true"`, `pointer-events: none`, di bawah konten (`z-index: -1`).
- Kontras teks di area bermotif wajib diukur ulang; tambahkan scrim jika < 4,5:1.
- Motif tidak boleh menjadi satu-satunya pembawa makna.
- Sertakan penjelasan singkat motif di halaman Tentang Situs (literasi budaya).
- Tidak ada animasi motif berulang; parallax maksimal 8 px dan dimatikan saat `prefers-reduced-motion`.

### 12.7 Mode gelap

- Default mengikuti `prefers-color-scheme`; toggle manual disimpan di `localStorage`.
- Skrip tema inline di `<head>` mencegah *flash of wrong theme*.
- Token dark diuji ulang kontrasnya (bukan diasumsikan).
- Gambar/ilustrasi tidak boleh bergantung pada latar putih mati; gunakan PNG transparan atau varian gelap.
- Status & badge tetap terbaca; jangan sekadar menggelapkan warna brand.

### 12.8 Checklist aksesibilitas (ringkas)

- [ ] Skip link sebagai fokus pertama; satu `<h1>` per halaman; heading berurutan.
- [ ] Semua fungsi dapat dioperasikan keyboard; tidak ada focus trap yang salah.
- [ ] Focus ring 3 px, kontras ≥ 3:1, tidak tertutup sticky header.
- [ ] `alt` deskriptif untuk gambar informatif; dekoratif `alt=""`.
- [ ] Kontras teks ≥ 4,5:1; komponen ≥ 3:1; status tidak hanya warna.
- [ ] Form: label terlihat, error spesifik, `aria-describedby`, `autocomplete`.
- [ ] Target sentuh ≥ 24 px (utama 44 px); reflow tanpa scroll horizontal di 320 px.
- [ ] `prefers-reduced-motion` mematikan animasi/parallax/count-up.
- [ ] Video punya caption/transkrip; embed YouTube memakai facade.
- [ ] `lang="id"` pada dokumen; istilah asing diberi `lang` bila perlu.
- [ ] Halaman diuji dengan keyboard, screen reader (NVDA/TalkBack), dan zoom 200%.

### 12.9 Performance budget

| Aset | Budget | Aturan |
|---|---|---|
| HTML | ≤ 30 KB gzip | Server-rendered, tanpa SPA |
| CSS | ≤ 40 KB gzip | Critical inline ≤ 14 KB, sisanya 1 file |
| JS publik | ≤ 20 KB gzip, 1 file, `defer` | Vanilla; tanpa jQuery/framework; hanya menu, tema, pencarian ringan, facade video |
| JS admin | ≤ 60 KB gzip, dimuat **hanya** di `/admin/*` | Editor Markdown (toolbar), kompresi gambar (Canvas), autosave; tidak pernah dimuat di halaman publik |
| Font | ≤ 60 KB, 1 file | Variable woff2, subset latin; lisensi OFL dicantumkan di `/kredit` |
| Gambar viewport | ≤ 250 KB (hero ≤ 120 KB) | WebP (JPEG fallback), `srcset`; AVIF tidak dipakai karena GD hosting belum tentu mendukung |
| Total halaman awal | Target ≤ 400 KB; batas keras 500 KB | Termasuk semua request |
| Request awal | ≤ 12 (target), maks 25 | Ikon via SVG sprite inline |
| LCP (3G) | ≤ 2,5 s | Elemen LCP: judul/gambar hero |
| CLS | ≤ 0,1 | `width`/`height`/`aspect-ratio` wajib |
| INP | ≤ 200 ms | Tidak ada JS di scroll |

**Taktik:** critical CSS inline; preload satu font; YouTube facade; peta statis (iframe hanya setelah klik); lazy-load di bawah fold (kecuali LCP); cache aset ber-hash `immutable`; Brotli; tanpa library slider/lightbox (pakai CSS scroll-snap + `<dialog>`).

### 12.10 Implementasi

> **Sumber tunggal token (perubahan v1.1):** nilai warna resmi adalah tabel **12.2**. Implementasi CSS lengkap hanya ada di **Lampiran D.1**, dengan penamaan variabel yang sama (`--bg`, `--surface`, `--text`, `--primary`, `--accent-text`, `--gold-text`, `--border`, `--border-subtle`, `--focus`). Cuplikan CSS paralel dengan penamaan `--color-*` pada v1.0 dihapus karena nilainya berbeda dari Lampiran D dan berisiko membuat dua palet hidup berdampingan.
>
> Mekanisme tema: `:root` = terang; `@media (prefers-color-scheme: dark)` berlaku selama tidak ada atribut `data-theme`; `[data-theme="dark"]` / `[data-theme="light"]` dari toggle manual menimpa preferensi sistem.

**Struktur aset:**
```
/assets
├── css/app.css            (satu file produksi)
├── js/app.js              (vanilla, ≤ 20 KB gzip, publik)
├── js/admin.js            (hanya /admin, ≤ 60 KB gzip)
├── fonts/plus-jakarta-sans.woff2
├── img/logo.svg, logo.png (fallback), favicon.ico, og-default.jpg
├── motif/batang-garing.svg, enggang.svg, ukir.svg
└── uploads/               (media, non-executable)
```

Token lengkap ada di [Lampiran D](#lampiran-d--design-token-lengkap).

## 13. Non-Functional Requirements

### 13.1 Performa (`NFR-PERF`)

| ID | Requirement | Target |
|---|---|---|
| NFR-PERF-01 | LCP halaman inti pada 3G | ≤ 2,5 s |
| NFR-PERF-02 | CLS | ≤ 0,1 |
| NFR-PERF-03 | INP | ≤ 200 ms |
| NFR-PERF-04 | TTFB (shared hosting, cache aktif) | ≤ 800 ms |
| NFR-PERF-05 | Total berat halaman awal | Target ≤ 400 KB; batas keras 500 KB |
| NFR-PERF-06 | Request per page view | ≤ 12 (maks 25) |
| NFR-PERF-07 | Lighthouse Performance mobile | ≥ 90 |
| NFR-PERF-08 | Waktu muat admin dashboard | ≤ 2 s pada 3G |
| NFR-PERF-09 | Query database per halaman publik | ≤ 10 (dengan cache ≤ 3) |
| NFR-PERF-10 | Gambar unggahan | Dikompres ≤ 300 KB; varian WebP |

### 13.2 Ketersediaan & keandalan (`NFR-REL`)

| ID | Requirement | Target |
|---|---|---|
| NFR-REL-01 | Uptime (di luar pemeliharaan) | ≥ 99% (batas hosting) |
| NFR-REL-02 | Halaman publik dapat diakses tanpa JavaScript | 100% konten inti |
| NFR-REL-03 | Graceful degradation jika DB lambat | Halaman cache/statis tetap tampil |
| NFR-REL-04 | Backup teruji restore | 1× sebelum rilis, lalu bulanan |
| NFR-REL-05 | Recovery point objective (RPO) | ≤ 7 hari (backup mingguan) |
| NFR-REL-06 | Recovery time objective (RTO) | ≤ 4 jam (restore manual) |
| NFR-REL-07 | Error 5xx | 0 per minggu (target) |

### 13.3 Kompatibilitas (`NFR-COMPAT`)

| ID | Requirement |
|---|---|
| NFR-COMPAT-01 | Chrome/Edge 100+, Firefox ESR+, Safari iOS 15+, Samsung Internet 16+ |
| NFR-COMPAT-02 | Android 8+ (WebView), RAM 2 GB, layar 320–430 px |
| NFR-COMPAT-03 | Berfungsi pada koneksi 3G/EDGE; tidak bergantung pada CDN eksternal |
| NFR-COMPAT-04 | Tanpa horizontal scroll pada 320 px |
| NFR-COMPAT-05 | Cetak halaman berita/pengumuman terbaca (print stylesheet dasar) |
| NFR-COMPAT-06 | Tidak memerlukan aplikasi tambahan untuk membaca konten |

### 13.4 SEO (`NFR-SEO`)

| ID | Requirement |
|---|---|
| NFR-SEO-01 | URL bersih, huruf kecil, tanpa `index.php`, tanpa ID angka |
| NFR-SEO-02 | Satu `<h1>` per halaman; title unik ≤ 60 karakter; meta description 140–155 karakter |
| NFR-SEO-03 | Canonical absolut self-referencing; pagination canonical ke dirinya sendiri |
| NFR-SEO-04 | `sitemap.xml` + `robots.txt`; sitemap di-rebuild saat publish |
| NFR-SEO-05 | JSON-LD `School`, `NewsArticle`, `Event`, `BreadcrumbList` (lihat Lampiran F) |
| NFR-SEO-06 | Open Graph + Twitter Card; gambar OG 1200×630 |
| NFR-SEO-07 | `hreflang` hanya untuk halaman yang benar-benar diterjemahkan |
| NFR-SEO-08 | Halaman admin, pencarian, dan form `noindex` |
| NFR-SEO-09 | Redirect 301 saat slug berubah; deteksi loop |
| NFR-SEO-10 | Tidak ada konten duplikat antar halaman; tahun ajaran sebagai filter, bukan duplikasi |

### 13.5 Aksesibilitas (`NFR-A11Y`)

| ID | Requirement |
|---|---|
| NFR-A11Y-01 | WCAG 2.2 Level AA untuk 12 halaman inti |
| NFR-A11Y-02 | Lighthouse Accessibility ≥ 95 (target 100) |
| NFR-A11Y-03 | Dapat dioperasikan penuh dengan keyboard |
| NFR-A11Y-04 | Kontras teks ≥ 4,5:1; komponen ≥ 3:1; focus ring terlihat |
| NFR-A11Y-05 | `prefers-reduced-motion` dihormati |
| NFR-A11Y-06 | Semua gambar punya alt; video punya caption/transkrip |
| NFR-A11Y-07 | Form punya label terlihat & error spesifik |
| NFR-A11Y-08 | Uji dengan NVDA/TalkBack dan zoom 200% |

### 13.6 Keamanan (`NFR-SEC`)

| ID | Requirement |
|---|---|
| NFR-SEC-01 | Semua input divalidasi & di-escape; query prepared statements |
| NFR-SEC-02 | CSRF token pada semua form mutasi |
| NFR-SEC-03 | Password hash kuat; lockout; sesi aman |
| NFR-SEC-04 | Upload divalidasi MIME & tidak dapat dieksekusi |
| NFR-SEC-05 | Security header (CSP, HSTS, nosniff, frame-ancestors) |
| NFR-SEC-06 | Log audit 90 hari; tidak dapat diedit pengguna |
| NFR-SEC-07 | Error produksi tidak membocorkan stack trace |
| NFR-SEC-08 | Tidak ada kredensial di repository/publik |

### 13.7 Privasi (`NFR-PRIV`)

| ID | Requirement |
|---|---|
| NFR-PRIV-01 | Tidak mengumpulkan NISN, NIK, KK, nilai, alamat rumah, no. HP pribadi |
| NFR-PRIV-02 | IP disimpan sebagai hash + pepper |
| NFR-PRIV-03 | Tidak ada pelacakan pihak ketiga secara default |
| NFR-PRIV-04 | Retensi data sesuai Bab 10.5; penghapusan otomatis |
| NFR-PRIV-05 | Persetujuan eksplisit pada form; bukti disimpan |
| NFR-PRIV-06 | Kebijakan privasi & disclaimer dapat diakses dari setiap halaman |
| NFR-PRIV-07 | Foto siswa hanya dengan izin; default inisial untuk prestasi |

### 13.8 Maintainability (`NFR-MAINT`)

| ID | Requirement |
|---|---|
| NFR-MAINT-01 | Kode terstruktur: `config/`, `src/`, `templates/`, `public/`, `storage/` |
| NFR-MAINT-02 | Tanpa dependensi berat; vendor minimal dan terdokumentasi |
| NFR-MAINT-03 | Dokumentasi setup, backup, restore, dan serah terima |
| NFR-MAINT-04 | Migrasi database berversi (file SQL bernomor) |
| NFR-MAINT-05 | Log error terpusat di file privat |
| NFR-MAINT-06 | Kode dapat dipahami siswa lain dengan pengetahuan PHP dasar |
| NFR-MAINT-07 | Tidak ada fitur "ajaib" tanpa dokumentasi |

### 13.9 Usability (`NFR-USE`)

| ID | Requirement |
|---|---|
| NFR-USE-01 | Pengunjung menemukan pengumuman terbaru ≤ 2 klik dari Home |
| NFR-USE-02 | Pengurus dapat menerbitkan konten ≤ 5 menit setelah login |
| NFR-USE-03 | Pesan error berbahasa manusia dan memberi jalan keluar |
| NFR-USE-04 | Konsistensi label: satu istilah untuk satu konsep |
| NFR-USE-05 | Tidak ada konten kosong atau placeholder tanpa label di produksi; satu-satunya dummy yang boleh tayang adalah ekskul berlabel `[contoh]` (17.4) |

---

## 14. Batasan Hosting InfinityFree & Mitigasi

> **Status verifikasi (22 Nov 2026):** angka pada bab ini berasal dari dokumentasi forum InfinityFree dan observasi panel 2025–2026, **bukan jaminan kontrak**. Nomor versi patch (mis. PHP 8.4.x, MariaDB 11.4.x) dan batas apa pun dapat berubah tanpa pengumuman; **wajib diuji ulang saat onboarding** (checklist 14.7) dan hasilnya dicatat di `docs/hosting-notes.md`. Bila hasil uji berbeda dari tabel ini, hasil uji yang berlaku dan PRD diperbarui. PRD merancang sistem agar tetap berjalan pada skenario terketat.

### 14.1 Fakta paket yang dipakai

| Item | Nilai terverifikasi | Implikasi desain |
|---|---|---|
| **Hits** | **50.000/hari** (1 hit = 1 request file: HTML, PHP, CSS, JS, gambar, font, AJAX) | Lewat batas → akun **offline total 24 jam**, tidak bisa dipercepat |
| Disk | **5 GB** | Cukup untuk teks + ±2.000 gambar terkompresi |
| **Inode** | **59.400** (file + folder) | Batasi varian gambar; satu thumbnail per media |
| Bandwidth | Unlimited (fair use) | Tetap hemat kuota pengguna |
| **Ukuran file** | **1 MB** untuk PHP/HTML/JS; **10 MB** untuk gambar/ZIP; upload via PHP maks **20 MB**; `.htaccess` maks **10 KB** | File >1 MB **dihapus diam-diam** (upload tampak sukses) |
| **PHP** | **8.4.27**, satu versi, tidak bisa diganti | Uji sintaks; jangan bergantung pada `imagick`/`intl` |
| Ekstensi | `pdo_mysql`, `mbstring`, `gd`, `curl`, `fileinfo`, `openssl`, `zip`, `opcache` aktif; **`imagick` tidak ada**; `intl` tidak pasti | Kompresi & thumbnail pakai **GD**; cek `intl` via phpinfo |
| **MySQL** | MariaDB **11.4.13**, 400 DB, **maks 4 koneksi bersamaan**, host bukan `localhost` | Satu koneksi PDO per request; hindari query paralel |
| Fitur DB | Tanpa stored procedure, view, trigger, temporary table; grant terbatas | Semua logika di PHP; migrasi berupa SQL biasa |
| **Akses** | FTP/File Manager, phpMyAdmin; **tanpa SSH, Git, Composer, cron, Redis, symlink** | Deploy via FTP/ZIP; cache file-based |
| **Web root** | Dipaku di `htdocs`; `open_basedir` membatasi PHP hanya ke `htdocs` | Kredensial **tidak bisa** disimpan di luar webroot |
| **Error log** | Tidak ada file log server | Wajib logger aplikasi sendiri |
| **Email** | `mail()` praktis gagal; tanpa mailbox; SMTP keluar hanya port **587 STARTTLS** | Jangan andalkan email; reset manual + notifikasi in-app |
| **Cron** | Tidak ada; cron eksternal/UptimeRobot/webhook **diblokir WAF** | Semua tugas terjadwal = *lazy job* |
| **SSL** | Otomatis system-wide untuk subdomain gratis; **tanpa `www`**; tanpa sub-subdomain | Canonical non-`www`; jangan tautkan `www.` |
| **Cloudflare** | Tidak bisa untuk free subdomain | Tidak ada CDN/proteksi tambahan |
| **Backup provider** | Tidak ada | Backup manual wajib + uji restore |
| Eksekusi PHP | ±60 detik; `memory_limit` tidak konsisten antar sumber | Hindari proses berat; ukur via phpinfo |
| Inaktivitas | <5 hits/30 hari → suspend | Pantau minimal 1 kunjungan/pekan |

### 14.2 Hit budget (perhitungan inti)

**Rumus:** `hits halaman = 1 HTML + jumlah CSS + JS + gambar + font + request AJAX`.

| Profil halaman | Hits/PV | Kapasitas PV/hari @50.000 | Catatan |
|---|---:|---:|---|
| Rampling (1 CSS, 1 JS, 3 gambar) | ~6 | **8.300** | Target Home/berita teks |
| Standar (1 CSS, 2 JS, 10 gambar, 2 font) | ~16 | **3.100** | Batas aman desain |
| Galeri 30 thumbnail | ~34 | **1.470** | Gunakan pagination 12–18 foto |
| Galeri + lightbox 60 gambar | ~64 | **780** | Hindari; pecah per album |

**Proyeksi beban sekolah:** 206 siswa + guru + orang tua + crawler ≈ **300–800 PV/hari** = **1.800–9.600 hits/hari** (4–19% budget). Lonjakan saat pengumuman penting dibagikan: 2.000–3.000 PV × 12 = **24.000–36.000 hits** (48–72%) — masih aman, tetapi mendekati alarm.

**Aturan disiplin hit:**
1. Target **≤12 request/halaman**, absolut 25.
2. Ikon = **SVG sprite inline** (0 request); jangan ikon per item.
3. **Satu** file CSS + **satu** file JS (minify, versi hash, cache 1 tahun).
4. **Satu** font variable (≤60 KB), bukan 4 weight.
5. Thumbnail 400 px untuk daftar; gambar besar hanya di detail.
6. Video YouTube **facade** (iframe hanya setelah klik).
7. Peta statis; iframe Maps hanya setelah klik.
8. Cache HTML publik 5–10 menit (tetap hit, tetapi hemat CPU/DB).
9. Jangan menaruh backup/ZIP di folder publik.
10. Pantau hits di panel; alarm di 70% (35.000). Ingat: counter panel terlambat ±24 jam.
11. Tanpa auto-refresh/AJAX polling di halaman publik (memakan entry process + hits).
12. Crawler Google dikecualikan dari WAF, tetapi tetap dihitung hits — pastikan `robots.txt` & sitemap rapi.

### 14.3 Arsitektur adaptif untuk shared hosting

**Struktur folder (semua di dalam `htdocs`, karena `open_basedir`):**

```
htdocs/
├── .htaccess                 ← rewrite ke public/, blokir file sensitif (maks 10 KB)
├── index.php                 ← front controller (opsional; bisa langsung public/)
├── public/
│   ├── index.php
│   ├── assets/               ← 1 css, 1 js, font, gambar, motif svg
│   └── uploads/              ← media publik, PHP dilarang eksekusi
├── app/                      ← kode aplikasi (diblokir .htaccess)
├── config/                   ← kredensial DB, pepper (diblokir); `maintenance.lock` = kunci darurat (FR-MAINT-10)
├── storage/                  ← cache, log, sesi, backup sementara (diblokir)
│   ├── sessions/             ← sesi PHP berbasis berkas
│   ├── state/maintenance.json   ← flag maintenance terbaca tanpa DB (FR-MAINT)
│   └── maintenance.html         ← halaman maintenance statis hasil render (FR-MAINT-08)
└── database/migrations/      ← file SQL bernomor (diblokir)
```

**Proteksi wajib — berlapis, karena seluruh pohon berada di dalam webroot `htdocs`** (di `htdocs/.htaccess`):
```apache
Options -Indexes
<FilesMatch "\.(env|sql|log|ini|md|lock|bak|zip|json)$">
  Require all denied
</FilesMatch>
```
> Catatan: `robots.txt` dan `sitemap.xml` harus tetap dapat diakses, sehingga `.txt`/`.xml` tidak diblokir global. Peringatan (temuan v1.1): daftar ekstensi saja **tidak cukup**. Berkas seperti `storage/cache/*.html`, `storage/backups/*.zip`, atau sesi tidak boleh bergantung pada daftar ekstensi. Karena itu:
> 1. Setiap direktori sensitif (`app/`, `config/`, `storage/`, `database/`) wajib memiliki `.htaccess` sendiri berisi `Require all denied` (+ `index.html` kosong sebagai lapis kedua).
> 2. Aturan rewrite di root mengarahkan semua permintaan ke `public/index.php`; permintaan langsung ke direktori sensitif dijawab 403/404.
> 3. File cache dan backup memakai nama acak/ber-hash dan tidak berekstensi yang bermakna.
> 4. Seluruh perlindungan **diuji dari browser** di F0 (checklist 14.7) sebelum fitur apa pun dibangun. Jika `Require all denied` ternyata tidak berfungsi di hosting, hentikan dan terapkan rencana di 14.8 (baris "`Require all denied` tidak berfungsi").
Di `public/uploads/.htaccess`:
```apache
<FilesMatch "\.(php|phtml|phar|cgi|pl|py|sh)$">
  Require all denied
</FilesMatch>
```
> `php_flag engine off` belum tentu diizinkan `AllowOverride` — **uji dulu**. Alternatif: simpan upload dengan ekstensi non-eksekusi + validasi MIME tiga lapis.

**Pola aplikasi:**
- Front controller + router sederhana; tanpa framework penuh.
- PDO prepared statements; **satu koneksi per request**; jangan `pconnect`.
- Template PHP murni + helper escaping `e()`.
- Cache halaman: HTML jadi di `storage/cache/{hash}.html`, TTL 300–600 detik; invalidasi saat konten terkait dipublish. Aturan lengkap di **14.3.1**.
- Cache fragmen untuk menu/footer/statistik.
- Gambar: varian `thumb` (400 px) + `large` (1600 px) dibuat **saat upload** dengan GD, bukan saat request.
- Sesi: **berbasis berkas** di `storage/sessions/` (`session.save_path`, diuji di 14.7); cookie `HttpOnly; Secure; SameSite=Lax`; sesi kedaluwarsa dibersihkan secara lazy. Tidak memakai tabel sesi agar peran admin terbaca saat DB mati (FR-MAINT).
- **Tanpa cron:** *lazy scheduler* di akhir request admin (atau probabilitas 1/50 di publik) **hanya untuk pemeliharaan**: pembersihan log/sesi/backup sementara, nulkan `ip_hash` lama, rebuild sitemap, pengingat backup. Kunci `flock()`; batasi durasi <5 detik; jangan dijalankan di setiap request. **Visibilitas konten (publish terjadwal, kedaluwarsa pengumuman, agenda lampau) tidak bergantung pada job**; ia dihitung oleh predikat query: `status='published' AND published_at <= UTC_NOW AND (end_at IS NULL OR end_at > UTC_NOW)`. Dengan begitu konten tetap tepat waktu meski tidak ada pengunjung yang memicu job; yang tertunda hanya sisa cache (TTL ≤ 10 menit).
- **Tanpa email:** form kontak → DB + notifikasi in-app; reset password → password sementara oleh admin; verifikasi → in-app; WhatsApp hanya tautan `wa.me`.
- **Tanpa SSH/Composer:** deploy via FTP/File Manager (ZIP + `install/update.php` terlindungi); migrasi SQL bernomor dijalankan dari admin.
- **Tanpa Node/build:** CSS custom properties, JS vanilla ES2020, satu file per jenis aset; minify lokal sebelum upload.
- **OPcache agresif:** jangan edit file live; deploy lalu naikkan versi aset (`?v=hash`); `opcache_reset()` mungkin disabled.
- **Tanpa error log server:** logger aplikasi ke `storage/logs/app-YYYY-MM-DD.log`, rotasi 14 hari, tampilan terbatas di admin.
- **Upload:** kompresi client-side (Canvas → WebP ≤300 KB, sisi terpanjang 1600 px); server hanya membuat thumbnail; upload massal via FTP (tidak dihitung IO) bila perlu.

#### 14.3.1 Kebijakan cache HTML (baru di v1.1)

Cache HTML menghemat CPU dan koneksi DB, tetapi salah kebijakan menimbulkan bug halus (token CSRF basi, konten privat bocor, pratinjau admin tidak muncul). Aturannya:

| Jenis halaman | Di-cache? | TTL | Invalidasi / catatan |
|---|---|---|---|
| Beranda, daftar & detail berita/pengumuman/agenda, profil, ekskul, prestasi, fasilitas, OSIS (publik) | ✅ | 300–600 dtk | Dihapus saat konten terkait dipublish/unpublish/diedit |
| Kontak, aspirasi, pencarian, halaman 404 | ❌ | — | Berformulir/dinamis; token dan honeypot harus segar |
| Semua `/admin/*`, pratinjau, unduhan terproteksi | ❌ | — | Tidak pernah disimpan; header `Cache-Control: private, no-store` |
| **Saat mode maintenance ON** (FR-MAINT) | ❌ untuk non-admin | — | Pemeriksaan maintenance dilakukan **sebelum** membaca cache; respons 503 + `no-store`; cache HTML dikosongkan saat saklar berubah |
| Permintaan dengan cookie sesi admin | ❌ (bypass) | — | Admin selalu melihat versi terbaru |
| Permintaan `POST`, atau URL dengan query string selain `page`/`q`/filter yang dibolehkan | ❌ | — | Mencegah ledakan jumlah file cache (inode) |

Kunci cache memuat path + bahasa + nomor halaman. Tema gelap/terang ditangani di klien, bukan di cache. Cache aset statis memakai nama berversi (`?v=hash`) dengan `Cache-Control: public, max-age=31536000, immutable`. Jumlah file cache dibatasi (mis. maks. 500 berkas; terlama dihapus) agar inode terkendali.

### 14.4 Domain, DNS & SSL

- **Domain rencana:** `sman2bt.page.gd`. Akhiran `.page.gd` terbukti dipakai situs lain sepanjang 2025–2026 (bukti empiris, bukan halaman resmi), tetapi **ketersediaan nama `sman2bt` baru pasti saat didaftarkan** (checklist 14.7). Siapkan fallback di bawah bila nama sudah terpakai.
- **SSL:** otomatis system-wide, aktif segera setelah subdomain dibuat; tidak perlu Let's Encrypt/CNAME.
- **Tanpa `www`:** `www.sman2bt.page.gd` tidak tercakup SSL → semua tautan wajib non-`www`, dan canonical menunjuk non-`www`.
- **Tanpa sub-subdomain:** `blog.sman2bt.page.gd` tidak didukung.
- **Tanpa Cloudflare** pada free subdomain; tidak ada CDN, WAF tambahan, atau cache edge.
- **Risiko reputasi:** free subdomain pernah kena flag Google Safe Browsing (2026). Pantau Search Console; siapkan domain sendiri jika terjadi.
- **DNS `.page.gd`:** ada laporan SERVFAIL sporadis di sebagian ISP (Malaysia/India, 2026) — bukan global, tetapi nyata.
- **Fallback subdomain:** `sman2bt.rf.gd`, `sman2bt.wuaze.com`, `sman2bt.42web.io`, `sman2bt.kesug.com`, `sman2bt.infinityfreeapp.com`; jangka panjang `.my.id`/`.sch.id` bila diizinkan.
- **Email domain:** tidak mungkin (tanpa mailbox, MX subdomain tidak bisa diubah) — jangan cantumkan `@sman2bt.page.gd`.

### 14.5 Kepatuhan ToS & batas operasional

- Tidak menjalankan proxy/VPN, mining, streaming video, file sharing, atau aplikasi chat realtime.
- Tidak menyimpan backup besar di hosting (unduh ke lokal/Drive, hapus dari server).
- Tidak mengirim email massal; SMTP hanya untuk transaksional bila benar-benar diperlukan.
- Tidak memakai folder upload untuk file pribadi.
- Tidak melanggar hak cipta (foto/logo/kutipan).
- Menghormati fair use CPU/IO: hindari loop berat, query tanpa index, regenerasi gambar saat request, dan query analitik di halaman publik.
- **WAF InfinityFree** (tidak bisa dimatikan) memblokir: REST API eksternal, XML-RPC, cron/monitoring eksternal, webhook, **PWA manifest**, **preview Open Graph WhatsApp/Facebook**, hotlink, CORS. Yang tetap jalan: browser normal, AJAX same-domain, outbound request dari server, crawler Google.
- Konsekuensi: **PWA tidak layak di free subdomain**; pratinjau tautan di WhatsApp/Facebook tidak dijamin muncul. Mitigasi: judul halaman jelas, deskripsi meta baik untuk Google, dan pertimbangkan domain sendiri bila pratinjau sosial penting.

### 14.6 Rencana keluar (exit plan)

**Pemicu pindah hosting:**
- Hits >70% (35.000/hari) selama 7 hari, atau suspend berulang.
- Inode >70% (±41.500) atau disk >70% (3,5 GB).
- Kebutuhan nyata: cron, email transaksional, PWA, API, atau pratinjau sosial.
- Free subdomain terkena Safe Browsing atau DNS tidak stabil di wilayah pengguna.

**Langkah migrasi:**
1. Ekspor DB via phpMyAdmin + unduh `uploads/` via FTP.
2. Siapkan hosting baru (PHP 8.x, MySQL, SSL, cron).
3. Impor DB (BigDump jika besar), sesuaikan `config`, uji 20 URL kunci.
4. Arahkan DNS, pantau 48 jam, nonaktifkan hosting lama.
5. Perbarui dokumentasi & backup.

### 14.7 Checklist onboarding hosting (wajib sebelum coding fitur)

- [ ] Buat `phpinfo.php`, catat `memory_limit`, `max_execution_time`, `post_max_size`, `upload_max_filesize`, dan ekstensi (`intl`, `zip`, `gd`, `fileinfo`, `exif`). **Hapus file setelahnya.**
- [ ] `SELECT VERSION();` → konfirmasi MariaDB 11.4.x.
- [ ] Catat panel: `Hits Usage Today x/50000`, `Inode x/59400`, `Disk x/5 GB`.
- [ ] Daftarkan `sman2bt.page.gd` → konfirmasi ketersediaan & SSL aktif.
- [ ] Uji `https://` tanpa `www`; uji `www.` (harus gagal).
- [ ] Upload file 11 MB via FTP → konfirmasi terhapus.
- [ ] Upload `test.php` 1,1 MB → konfirmasi hilang.
- [ ] Uji SMTP port 587 STARTTLS (opsional) dan `mail()` → catat hasil.
- [ ] Uji akses `curl` ke `/api/test.json` → konfirmasi challenge `aes.js`/`?i=1`.
- [ ] Uji `.htaccess` rewrite + `Require all denied` pada `config/`, `storage/`.
- [ ] Uji upload gambar 5 MB via PHP → ukur waktu & IO.
- [ ] Uji 50 request paralel → lihat entry process error.
- [ ] Uji `extension_loaded('intl')`.
- [ ] Uji `gd_info()`: dukungan **WebP**, JPEG, PNG (menentukan format varian gambar, FR-MEDIA-03).
- [ ] Uji `Require all denied` **per direktori** (`app/`, `config/`, `storage/`, `database/`): akses `…/storage/cache/x.html` langsung harus 403/404.
- [ ] Uji `SET time_zone = '+00:00'` pada koneksi PDO dan `SELECT UTC_TIMESTAMP()`.
- [ ] Uji `session.save_path` ke `storage/sessions/` dapat ditulis dan sesi bertahan antar-request.
- [ ] Uji kunci maintenance: buat `config/maintenance.lock` lewat FTP → halaman publik menjawab **503** + `Retry-After`; `/robots.txt` tetap 200; hapus lock → situs normal. Pastikan `config/maintenance.lock` dan `storage/state/maintenance.json` tidak dapat diunduh langsung dari browser.
- [ ] Uji unduhan dump SQL streaming untuk database ±beberapa MB: tidak melewati batas waktu/memori.
- [ ] Ukur total hits satu halaman via panel (akurat setelah ±24 jam).
- [ ] Uji backup: ekspor SQL + ZIP uploads, restore di lokal.
- [ ] Catat semua temuan di `docs/hosting-notes.md`.

### 14.8 Strategi jika batas lebih ketat dari perkiraan

| Jika… | Maka… |
|---|---|
| Hits mendekati 50.000 | Turunkan request/page ke ≤8; cache HTML; kurangi gambar daftar; matikan fitur non-inti |
| Inode mendekati 59.400 | Dua varian gambar saja; hapus file sementara; kompresi lebih agresif |
| File PHP >1 MB | Pecah file; hindari library besar; gunakan autoloader ringan |
| Tidak ada `.htaccess` | Query string routing; hilangkan URL cantik (trade-off SEO) |
| `Require all denied` tidak berfungsi di direktori sensitif | Kredensial dan rahasia hanya berada di file `.php` yang mengembalikan kosong bila diakses langsung (tidak ada `.env`/`.json`/`.sql` berisi rahasia); cache, sesi, dan backup tidak disimpan sebagai berkas statis berekstensi bermakna; bila tetap bocor, pindah hosting sebelum fitur login dirilis |
| Tidak ada GD | Kompresi 100% client-side; satu ukuran gambar |
| Koneksi DB terbatas (4) | Satu koneksi/request; tutup cepat; hindari query di loop |
| SSL bermasalah | Pindah hosting (situs sekolah wajib HTTPS) |
| Butuh cron/email/PWA | Pindah ke hosting berbayar/domain sendiri |

### 14.9 Fitur yang tidak mungkin di free tier (dan penggantinya)

| Kebutuhan | Status | Pengganti |
|---|---|---|
| Reset password via email | ❌ | Reset manual oleh admin |
| Cron (publish terjadwal, backup harian) | ❌ | Publish/kedaluwarsa via predikat query (D12); lazy job hanya pemeliharaan; backup = pengingat mingguan |
| Backup otomatis/plugin | ❌ | Unduh manual dump SQL (stream) + unggahan via FTP/ZIP per bagian, simpan di Drive |
| PWA (manifest/service worker) | ❌ (diblokir WAF) | Tunda sampai pindah hosting |
| Pratinjau tautan WhatsApp/Facebook | ❌ (WAF) | Judul & meta jelas; domain sendiri bila perlu |
| REST API untuk aplikasi | ❌ (WAF) | Tidak ada; web saja |
| Email `@sman2bt.page.gd` | ❌ | Tidak dicantumkan |
| Redis/Memcached | ❌ | Cache file |
| Git deploy/SSH | ❌ | FTP + ZIP |
| PDF generation di server | ⚠️ | Print-to-PDF di browser |
| Stored procedure/view/trigger | ❌ | Logika di PHP |

### 14.10 Risiko operasional hosting

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Suspensi 24 jam karena hits | Situs mati sehari | Cache HTML, request ≤12, pantau 70%, halaman pengumuman ringan |
| Entry process jebol saat jam masuk | 5xx | Tanpa AJAX polling; aset sedikit; cache |
| Counter hits terlambat | Tidak bisa reaksi cepat | Alarm internal + catat manual |
| OPcache menyajikan versi lama | Bug "sudah diperbaiki tapi masih muncul" | Versi aset, deploy bersih, tunggu/segarkan |
| Tanpa error log | Sulit debug | Logger aplikasi + halaman diagnosa admin |
| Free subdomain kena Safe Browsing | Peringatan merah di browser | Ajukan review, siapkan domain sendiri |
| Shared IP reputasi buruk | Email/deliverability (tidak dipakai) | Tidak relevan |

---

## 15. Keamanan, Privasi & Kepatuhan

### 15.1 Model ancaman ringkas

| Aset | Ancaman | Dampak | Mitigasi utama |
|---|---|---|---|
| Akun admin | Brute force, credential stuffing, password lemah | Pengambilalihan situs | Lockout, password policy, sesi aman, log, 2FA (F3) |
| Konten | XSS via editor, HTML berbahaya | Defacement, pencurian sesi | Sanitasi allowlist, escaping output, CSP |
| Database | SQL injection | Kebocoran/kerusakan data | PDO prepared statements, least privilege DB user |
| Unggahan | Webshell, file berbahaya | Eksekusi kode | Validasi MIME, re-encode gambar, direktori non-executable |
| Form publik | Spam, flood, doxing | Beban server, konten berbahaya | Honeypot, time-trap, rate limit, moderasi |
| Data pribadi | Kebocoran data siswa | Pelanggaran UU PDP, reputasi | Minimisasi data, larangan field sensitif, audit konten |
| Hosting | Suspension karena limit | Situs mati | Hit budget, cache, monitoring, rencana pindah |
| Backup | Kehilangan data | Kehilangan arsip | Backup rutin + uji restore |

### 15.2 Kontrol keamanan wajib

**Autentikasi & sesi**
- Password minimal 10 karakter, kombinasi huruf/angka; tolak password umum (daftar 1.000 password terlarang).
- `password_hash()` + `password_verify()`; algoritma bcrypt cost ≥ 10 (atau Argon2id bila tersedia).
- Regenerasi session ID setelah login; hapus sesi saat logout; timeout idle 60 menit.
- Cookie: `HttpOnly`, `Secure`, `SameSite=Lax`; nama cookie kustom (bukan `PHPSESSID` default).
- Lockout 5 percobaan/15 menit; pesan error generik; delay 300–800 ms pada login gagal.
- Reset password hanya oleh peran berwenang; password sementara wajib diganti saat login pertama.
- Tidak ada akun bersama; akun lama dinonaktifkan saat pergantian periode.

**Otorisasi**
- Setiap endpoint admin memeriksa sesi **dan** izin peran (server-side), bukan hanya menyembunyikan menu.
- Object-level check: kontributor hanya dapat mengubah konten miliknya (`author_id`).
- Aksi destruktif (hapus permanen, restore backup, ubah pengaturan, kelola pengguna) hanya Super Admin. Satu-satunya aksi tingkat-sistem yang juga boleh dilakukan Admin adalah mode maintenance (FR-MAINT-01).

**Input & output**
- Semua query memakai PDO prepared statements; tidak ada string SQL yang digabung dari input.
- Escape output dengan `htmlspecialchars($s, ENT_QUOTES, 'UTF-8')`; konten kaya disanitasi allowlist.
- Validasi tipe & panjang di server; validasi klien hanya untuk UX.
- CSRF token per form; verifikasi metode HTTP untuk aksi mutasi.
- Slug & parameter rute divalidasi regex; ID selalu integer.

**Unggahan file**
- Validasi MIME via `finfo_file()` + ekstensi allowlist; tolak file ganda ekstensi.
- Gambar di-re-encode dengan **GD** (Imagick tidak tersedia) untuk membuang metadata & payload tersembunyi. SVG, GIF animasi, dan HTML ditolak.
- Nama file acak; simpan di luar direktori yang dapat dieksekusi; `.htaccess` melarang `php`, `phtml`, `cgi`.
- Batas ukuran: gambar maks. 10 MB di server (hasil kompresi klien normalnya ≤ 300 KB), PDF maks. 5 MB (FR-MEDIA-01, FR-MEDIA-09).
- Alt text wajib; EXIF GPS dihapus (privasi lokasi).

**Header HTTP**
```
Content-Security-Policy: default-src 'self'; img-src 'self' data:; frame-src https://www.youtube-nocookie.com https://www.google.com; style-src 'self' 'unsafe-inline'; script-src 'self' 'sha256-<HASH_SKRIP_TEMA>'; font-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=(), camera=()
Strict-Transport-Security: max-age=31536000; includeSubDomains
```
> Catatan (revisi v1.1): `script-src` **tidak** memakai `unsafe-inline`. Satu-satunya skrip inline (penentu tema, statis) diizinkan lewat hash SHA-256; **nonce per-request tidak dipakai** karena halaman di-cache (nonce akan basi). `style-src 'unsafe-inline'` dipertahankan hanya untuk critical CSS inline. `img-src` tidak lagi memuat `i.ytimg.com` karena facade YouTube memakai poster lokal. `frame-src` mencakup `www.google.com` **hanya** untuk iframe Google Maps yang dimuat setelah pengunjung menekan tombol (tidak ada request ke Google/YouTube sebelum klik). Uji CSP agar tidak memblokir fungsi sah; setiap perubahan skrip inline mengharuskan hash diperbarui.

**Privasi & log**
- IP disimpan sebagai `HMAC-SHA256(ip + pepper)`; pepper di `config/` yang diblokir `.htaccess`.
- Log akses aplikasi tidak menyimpan isi pesan/aspirasi.
- Tidak ada pelacakan pihak ketiga secara default (tanpa Google Analytics, tanpa pixel).
- Halaman admin `noindex` + `Disallow`.

**Hardening tambahan**
- `.htaccess` memblokir akses ke `.env`, `config/`, `vendor/`, file `.sql`, `.md`.
- Direktori `storage/` dan `backups/` tidak dapat diakses langsung.
- Tampilkan error generik di produksi; log detail ke file privat.
- Hapus `install/` setelah instalasi; tidak ada file contoh/default.
- Pantau `activity_logs` untuk pola anomali (banyak gagal login, publish di luar jam wajar).

### 15.3 Klasifikasi data

| Kelas | Contoh | Boleh tampil publik? | Penyimpanan |
|---|---|---|---|
| **Publik** | Nama sekolah, alamat, akreditasi, berita, pengumuman, nama pengurus OSIS | ✅ | DB |
| **Internal** | Draft, catatan review, log aktivitas, pesan kontak, aspirasi | ❌ | DB, akses terbatas |
| **Pribadi** | Nama + kontak pengirim form (opsional), IP hash | ❌ (kecuali diizinkan) | DB, retensi terbatas |
| **Sensitif / terlarang** | NISN, NIK, KK, nilai, absensi, alamat rumah, no. HP siswa/guru, data kesehatan, KIP | ❌ **tidak boleh dikumpulkan** | — |

**Aturan tegas:** jika sebuah field tidak diperlukan untuk tujuan yang terdokumentasi, **jangan dikumpulkan**. Formulir tidak boleh memiliki field NISN/NIK/alamat.

### 15.4 Kepatuhan UU PDP (UU 27/2022)

| Kewajiban | Penerapan di situs |
|---|---|
| Dasar pemrosesan (Pasal 20) | Persetujuan (form, foto), kepentingan sah (keamanan/log), kewajiban hukum (permintaan resmi) |
| Persetujuan (Pasal 22, 24) | Checkbox eksplisit sebelum kirim aspirasi/kontak; bukti persetujuan disimpan (timestamp + versi kebijakan) |
| Data anak (Pasal 25) | Foto/nama siswa hanya dengan izin orang tua/wali; default inisial untuk prestasi |
| Hak subjek data (Pasal 5–13) | Kanal permintaan akses/koreksi/hapus; SLA 3×24 jam; verifikasi identitas |
| Pencatatan aktivitas (Pasal 31) | `activity_logs` + log moderasi |
| Pemusnahan (Pasal 44) | Retensi otomatis (Bab 10.5) + prosedur hapus |
| Notifikasi kebocoran (Pasal 46) | Prosedur 3×24 jam ke subjek data & lembaga |
| Transparansi | Kebijakan privasi berbahasa awam, tanggal berlaku, riwayat perubahan |

> **Verifikasi rujukan:** nomor pasal pada tabel di atas ditulis sebagai panduan kerja dan **harus dicocokkan dengan naskah resmi UU 27/2022** sebelum dikutip di Kebijakan Privasi atau dokumen formal. Fokus implementasi adalah prinsipnya: minimisasi data, persetujuan eksplisit, perlakuan khusus data anak, retensi terbatas, dan prosedur insiden.
>
> **Catatan yuridis:** PRD ini bukan nasihat hukum. Untuk keputusan sensitif (foto anak, data kesehatan), konsultasikan dengan pembina/sekolah. Kewajiban UU PDP tetap berlaku meski situs dikelola siswa dan non-komersial.

### 15.5 Kebijakan konten & hak cipta

- **Status non-resmi** dinyatakan di footer setiap halaman + `/tentang-situs`.
- **Logo & nama sekolah** dipakai untuk identifikasi; izin sekolah diminta secara tertulis (atau minimal tercatat).
- **Foto** wajib mencantumkan kredit/fotografer; foto siswa memerlukan izin; tidak memakai foto stok dan mengklaimnya sebagai dokumentasi sekolah.
- **Kutipan** mencantumkan sumber + tautan; tidak menyalin artikel utuh.
- **Takedown:** permintaan koreksi/penghapusan diproses ≤ 7 hari; kontak tercantum di `/tentang-situs`.
- **Konten yang dilarang:** doxing, SARA, ancaman, konten seksual, impersonasi, tuduhan tanpa bukti, data pribadi orang lain.

### 15.6 Moderasi aspirasi & pesan

| Kontrol | Keputusan |
|---|---|
| Anti-spam | **Honeypot + time-trap + pertanyaan kontekstual sederhana** (mis. "Nama sekolah ini SMAN 2 …?"). Layanan captcha pihak ketiga (mis. Turnstile) **tidak dipakai**: bertentangan dengan prinsip nol pelacak pihak ketiga, memerlukan perubahan CSP, dan belum teruji di balik WAF hosting. Dapat dievaluasi lagi di F3 bila spam tak terkendali |
| Rate limit | Aspirasi: 2/jam dan 5/hari per IP hash; kontak: 3/jam per IP hash; 1 kiriman/10 menit per sesi (angka sama dengan FR-ASPIRASI-06 dan FR-KONTAK-05) |
| Duplikat | Tolak isi identik dalam 24 jam |
| Panjang | 20–1.000 karakter, teks polos (tanpa HTML/lampiran) |
| Filter | Pada **isi** aspirasi: kata kasar, NIK 16 digit, nomor HP, email, tautan, alamat → ditahan untuk review (kolom kontak opsional pengirim dikecualikan karena memang disengaja) |
| Antrean | `baru → diproses → selesai/ditolak`; SLA tanggapan awal 7 hari, penutupan ≤ 14 hari; eskalasi ke pembina untuk isu sensitif (perundungan, keselamatan, tuduhan terhadap individu). Hanya Admin/Super Admin yang melihat isi |
| Akses teknis | Pengelola teknis (Super Admin) secara teknis dapat membaca basis data; mitigasi: kode etik pengelola yang disetujui pembina, akses DB seperlunya, dan pencatatan setiap pembukaan/ekspor aspirasi di log aktivitas (risiko R18) |
| Publikasi | Default **tidak** dipublikasikan; hanya versi tersunting tanpa identitas, dengan izin pengirim |
| Retensi | 12 bulan setelah selesai; spam dihapus 30 hari; `ip_hash` dikosongkan setelah 30 hari (sesuai Bab 10.5) |
| Transparansi | Statistik agregat (jumlah masuk/ditindaklanjuti), tanpa isi pribadi |

### 15.7 Cookie & penyimpanan lokal

| Nama | Tujuan | Jenis | Durasi |
|---|---|---|---|
| `sman2bt_session` | Sesi login admin | Esensial | Sesi/60 menit |
| `sman2bt_lang` | Preferensi bahasa | Fungsional | 12 bulan |
| `sman2bt_theme` (localStorage) | Preferensi tema | Fungsional | Persisten |
| `sman2bt_csrf` | Token CSRF panel admin (di dalam sesi login) | Esensial | Sesi |

Form publik (kontak, aspirasi) memakai token **tanpa cookie** (HMAC dari waktu + pepper, juga dipakai sebagai time-trap), sehingga pengunjung biasa tidak menerima cookie sesi/CSRF. Cookie `sman2bt_lang` hanya dibuat bila pengunjung mengganti bahasa. Tidak ada cookie iklan/analitik pihak ketiga. Banner cookie tidak diperlukan jika hanya cookie esensial/fungsional, tetapi tetap dijelaskan di kebijakan privasi.

### 15.8 Prosedur insiden

1. **Deteksi** — log anomali, laporan pengguna, atau peringatan hosting.
2. **Isolasi** — nonaktifkan akun terkait, aktifkan **mode maintenance** (FR-MAINT; atau buat `config/maintenance.lock` bila panel tidak dapat dipercaya), ganti kredensial.
3. **Analisis** — tentukan data yang terdampak (jenis, jumlah, subjek).
4. **Notifikasi** — subjek data & pihak berwenang ≤ 3×24 jam bila memenuhi kriteria.
5. **Pemulihan** — restore backup terverifikasi, patch akar masalah.
6. **Dokumentasi** — catat kronologi, dampak, tindakan; perbarui prosedur.
7. **Pencegahan** — tambah kontrol, uji ulang, komunikasikan ke pengurus.

---

## 16. Risiko & Asumsi

### 16.1 Asumsi

| ID | Asumsi | Dampak jika salah |
|---|---|---|
| A1 | Sekolah mengizinkan penggunaan nama & logo untuk situs siswa | Situs harus mengganti branding atau ditutup |
| A2 | Hosting gratis cukup untuk traffic sekolah (±300–800 PV/hari) | Perlu pindah hosting lebih cepat |
| A3 | Pengurus OSIS mau menulis & direview | Konten stagnan; perlu editor dari luar OSIS |
| A4 | Ada minimal 3 pengurus dengan HP Android yang memadai | Publikasi terhambat |
| A5 | Data sekolah (akreditasi, jumlah siswa, alamat) dapat diverifikasi | Konten profil harus diberi label "perlu verifikasi" |
| A6 | Tidak ada situs resmi sekolah yang aktif | Tidak ada konflik kanal; jika ada, harus ditautkan & disclaimer diperjelas |
| A7 | Pemilik proyek masih aktif minimal 1 tahun ajaran | Perlu rencana serah terima lebih awal |
| A8 | Foto kegiatan tersedia dan memiliki izin | Gunakan ilustrasi/placeholder, bukan foto stok yang diklaim asli |

### 16.2 Risk register (ringkas)

| ID | Risiko | Peluang | Dampak | Mitigasi | Pemicu |
|---|---|---|---|---|---|
| R1 | Hosting suspend karena hits/CPU | Sedang | Tinggi | Hit budget, cache, monitoring, exit plan | Hits >70% 7 hari |
| R2 | Kehilangan data (DB/uploads) | Rendah | Tinggi | Backup mingguan + uji restore | Backup >7 hari |
| R3 | Akun admin diambil alih | Rendah | Tinggi | Password kuat, lockout, log, 2FA F3 | Login gagal berulang |
| R4 | Konten sensitif/data pribadi terpublikasi | Sedang | Tinggi | Review wajib, checklist privasi, audit bulanan | Laporan/audit |
| R5 | Konten kedaluwarsa & situs terbengkalai | Tinggi | Sedang | Pemilik konten, jadwal review, arsip otomatis | Tidak ada post 30 hari |
| R6 | Penolakan/permintaan takedown dari sekolah | Sedang | Tinggi | Izin tertulis, disclaimer, prosedur takedown ≤7 hari | Surat/permintaan |
| R7 | Domain/subdomain hilang atau diblokir | Rendah | Sedang | Cadangan domain, ekspor konten, dokumentasi | Notifikasi hosting |
| R8 | Scope creep (fitur terus bertambah) | Tinggi | Sedang | MoSCoW, fase rilis, change log | Permintaan di luar PRD |
| R9 | Desain berat / lambat di HP low-end | Sedang | Tinggi | Budget performa, uji 3G, review aset | LCP >3 s |
| R10 | Konten salah informasi | Sedang | Sedang | Sumber dicantumkan, review pembina, koreksi terbuka | Koreksi publik |
| R11 | Salah tafsir motif budaya | Rendah | Sedang | Konsultasi, opasitas rendah, kredit & penjelasan | Masukan komunitas |
| R12 | Pemilik lulus & tidak ada penerus | Tinggi | Tinggi | Dokumentasi, minimal 2 super admin, mode read-only | Mendekati kelulusan |
| R13 | Serangan spam pada aspirasi/kontak | Sedang | Rendah | Honeypot, rate limit, moderasi | Lonjakan kiriman |
| R14 | Kehilangan akses akun hosting | Rendah | Tinggi | Email pemulihan dipegang 2 orang, kredensial di password manager | Gagal login |
| R15 | Ketergantungan pada satu library/versi PHP | Rendah | Sedang | Kode vanilla, uji versi PHP, hindari ekstensi eksotis | Update hosting |
| R16 | Free subdomain kena flag Safe Browsing | Rendah | Sedang | Pantau Search Console, ajukan review, siapkan domain sendiri | Peringatan browser |
| R17 | PWA/pratinjau sosial tidak berfungsi | Tinggi | Rendah | Tidak dijanjikan; catat di Tentang Situs | Uji berbagi tautan |
| R18 | Pengelola teknis (siswa) dapat membaca aspirasi/pesan; konflik kepentingan antar-teman | Sedang | Tinggi | Kode etik pengelola disetujui pembina; akses DB seperlunya; log pembukaan/ekspor aspirasi; hanya Admin yang memakai UI aspirasi | Keluhan kebocoran |
| R19 | Cache menyajikan konten kedaluwarsa/privat atau token form basi | Sedang | Sedang | Kebijakan cache 14.3.1; form & admin tidak di-cache; visibilitas via query (D12) | Laporan "konten lama masih tampil" |
| R20 | Backup tak dapat dibuat di server karena batas waktu/memori; kehilangan data | Sedang | Tinggi | Dump streaming per potongan; fallback phpMyAdmin; unggahan lewat FTP; uji restore sebelum rilis | Backup gagal/terpotong |
| R21 | Proteksi direktori sensitif gagal (`config/`, `storage/` terbaca publik) | Rendah | Tinggi | `.htaccess` per direktori + uji browser di F0; tanpa rahasia di berkas statis | Uji akses langsung berhasil |
| R22 | Lingkup MVP melebihi kapasitas satu pengembang; kualitas menurun | Tinggi | Tinggi | Gerbang fase, aturan pemotongan lingkup (5.4), fitur "Won't/F2" tidak ditarik maju | Satu paket kerja macet berulang |
| R23 | Mode maintenance lupa dimatikan (situs tertutup lama) atau mengunci semua admin | Sedang | Tinggi | Lencana merah di dashboard + banner admin; pengingat di dashboard bila ON >24 jam; `Retry-After` jelas; kunci darurat berkas (FR-MAINT-10) dan ≥2 Super Admin; prosedur di `docs/maintenance.md` | Maintenance ON >24 jam tanpa alasan tercatat |

### 16.3 Risiko yang diterima (accepted risks)

- Tidak ada SLA uptime dari hosting gratis.
- Tidak ada email transaksional; pengguna diberi tahu secara eksplisit.
- Tanpa 2FA di MVP (ditunda ke F3) — dikompensasi dengan password policy & lockout.
- Tanpa CDN berbayar; performa bergantung pada cache lokal.
- Tanpa pratinjau tautan sosial & PWA selama memakai free subdomain.

---

## 17. Roadmap Fase & Gerbang Kelulusan

> **Prinsip:** dokumen ini **tidak memuat estimasi waktu**. Proyek dikerjakan satu siswa di sela kegiatan sekolah (ujian, kegiatan OSIS, libur), sehingga tanggal yang dijanjikan hampir pasti meleset. Sebagai gantinya, setiap fase punya **gerbang kelulusan** yang objektif dan dapat diuji. Fase/paket berikutnya dimulai hanya bila gerbang sebelumnya lulus. Urutan, bukan kalender, adalah komitmen proyek.

### 17.1 Ringkasan fase dan paket kerja

| Fase / Paket | Hasil utama | Gerbang kelulusan (semua harus benar) |
|---|---|---|
| **F0 — Fondasi** | Hosting siap & teruji, repo, skema DB, struktur folder + `.htaccess` per direktori, token desain, layout & komponen dasar, login admin, logger aplikasi | Checklist onboarding 14.7 terisi; direktori sensitif terbukti 403 dari browser; admin bisa login/logout; halaman "hello" live di HTTPS |
| **F1 / 1A — Konten inti & review** | CRUD **dan halaman publik** (daftar + detail) berita, pengumuman, agenda; editor Markdown; media library + kompresi; alur review (tanpa persetujuan sendiri); dashboard & notifikasi in-app; log aktivitas | Kontributor menulis → Admin lain menyetujui → tayang di halaman publik Berita/Pengumuman/Agenda; uji paket 1A lulus (pemetaan di 18.2): TC-01–TC-13, TC-15, TC-16, TC-25, TC-26, TC-29; XSS & upload berbahaya ditolak; **maintenance lulus** (TC-M01, M04–M06, M08–M12): pengunjung 503, hanya Admin/Super Admin lolos |
| **F1 / 1B — Halaman publik** | Beranda, Profil, Akademik, Kesiswaan, Ekskul, Prestasi, Fasilitas, Kontak, Tentang Situs (disclaimer/privasi/kredit), Pencarian, 404, sitemap & robots | Seluruh 12 halaman inti (5.4) live bersama 1A; tanpa JS konten inti terbaca; form kontak tersimpan ke DB; TC-14, TC-17, TC-18, TC-21, TC-22, TC-30 lulus; TC-M02 & TC-M03 lulus untuk pencarian/kontak |
| **F1 / 1C — OSIS inti** | Periode, pengurus, bidang (dapat dikonfigurasi), program kerja, halaman OSIS + berita bertag OSIS | Halaman OSIS tampil dari data; pengurus nonaktif tidak tampil; hanya satu periode aktif |
| **F1 / 1D — Kualitas** | Dark mode (no-FOUC), SEO dasar + JSON-LD, audit aksesibilitas, optimasi performa & hit budget, uji lintas perangkat | Lighthouse mobile ≥90 performa & ≥95 aksesibilitas; ≤12 request & ≤400 KB per halaman inti (batas keras 25 request / 500 KB); axe 0 pelanggaran kritis; cache HTML (14.3.1) aktif dan TC-12c, TC-12d, TC-M07, TC-20 lulus |
| **F1 / 1E — Rilis MVP** | QA penuh, backup + uji restore, dokumentasi, UAT bersama OSIS & pembina, konten minimum (17.4), peluncuran | Checklist Lampiran J 100%; 0 Blocker/Critical; TC-12e, TC-12f, TC-27, TC-28 lulus (backup DB teruji restore); UAT disetujui; izin nama/logo sudah diajukan |
| **F2 — Komunitas & Bilingual** | Aspirasi anonim + moderasi, galeri album, unduhan, arsip periode, statistik admin, tampilan & konten EN, revisi tertunda untuk konten terbit | OSIS menindaklanjuti aspirasi dengan status & catatan; halaman EN prioritas tersedia dengan fallback berlabel; hits tetap <70% batas |
| **F3 — Pasca-rilis** | 2FA TOTP, laporan bulanan, perbaikan berdasar data pemakaian; PWA hanya jika pindah hosting | Ditetapkan setelah data pemakaian nyata tersedia |

### 17.2 Rincian pekerjaan per fase

**F0 — Fondasi**
- Onboarding hosting (checklist 14.7): SSL, versi PHP/DB, GD/WebP, `Require all denied` per direktori, zona waktu, uji batas file.
- Struktur folder di `htdocs`, front controller, router, config rahasia, `.htaccess` berlapis (14.3).
- Skema DB awal (Lampiran C) + migrasi bernomor; seeder admin pertama; koneksi PDO UTC.
- Design token CSS (sumber tunggal: Bab 12.2 = Lampiran D), font, layout dasar, komponen tombol/kartu/form.
- Kamus bahasa `lang/id.php` dan helper terjemahan (tanpa string UI yang di-hardcode sejak hari pertama).
- Autentikasi admin + login + logout + lockout + logger aplikasi.

**F1 / 1A — Konten inti & review**
- CRUD berita + kategori + tag + thumbnail; editor Markdown terbatas + pratinjau (D9).
- CRUD pengumuman (pin, prioritas, masa berlaku, lampiran) dan agenda; CRUD halaman statis (tanpa antrean review, FR-CONTENT-13).
- Halaman publik daftar + detail untuk Berita, Pengumuman, Agenda (dengan visibilitas via query, D12), agar gerbang "disetujui → tayang" dapat diuji; redirect slug (FR-REDIRECT).
- Media library + kompresi client-side + dua varian gambar (GD).
- Alur review (draft → submitted → revision/approved → published), tanpa persetujuan sendiri, jalur cepat pengumuman.
- Dashboard admin + notifikasi in-app + log aktivitas.
- **Mode maintenance (FR-MAINT):** saklar, halaman statis 503, pemeriksaan paling awal di front controller, fail-safe DB-mati dan kunci berkas. Sengaja dibuat di 1A (bukan di akhir) karena dibutuhkan sepanjang pengembangan di hosting nyata dan saat restore backup.

**F1 / 1B — Halaman publik**
- Beranda lengkap (pinned, berita, agenda, statistik, shortcut).
- Profil (sejarah, visi-misi, struktur, sambutan, guru & tendik, fasilitas).
- Akademik (kurikulum; kalender sebagai daftar + tautan PDF) dan Kesiswaan.
- Ekstrakurikuler (daftar + detail), Prestasi (filter), Fasilitas.
- Kontak (form DB, Maps klik-untuk-muat, sosmed), Tentang Situs + privasi + disclaimer + kredit.
- Pencarian global + halaman 404; sitemap & robots.

**F1 / 1C — OSIS inti**
- Periode, pengurus, bidang (dapat dikonfigurasi), program kerja.
- Halaman OSIS + integrasi berita bertag OSIS; label periode pada konten OSIS.

**F1 / 1D — Kualitas**
- Dark mode + toggle + no-FOUC.
- SEO: meta, canonical, JSON-LD + uji Rich Results.
- Audit aksesibilitas (keyboard, kontras, screen reader).
- Optimasi performa (critical CSS, font, gambar, cache sesuai 14.3.1, hit budget).
- Uji lintas perangkat (HP low-end, iOS Safari, Firefox).

**F1 / 1E — Rilis MVP**
- QA fungsional & keamanan (Bab 18) + checklist Lampiran J.
- Backup DB streaming + uji restore di lokal.
- Dokumentasi: setup, admin guide, backup/restore, hosting-notes, handover.
- UAT bersama OSIS & pembina; pengisian konten minimum (17.4); peluncuran dan pengumuman di medsos.

**F2 — Komunitas & Bilingual**
- Aspirasi anonim + moderasi + tiket status + kode etik pengelola.
- Galeri album + lightbox + video facade; unduhan + FAQ; arsip periode OSIS.
- Statistik admin + ekspor CSV.
- Tampilan EN (kamus `en.php`, `translations`, hreflang) dengan fallback berlabel.
- Revisi tertunda untuk konten terbit + riwayat 10 versi + diff.

**F3 — Pasca-rilis**
- 2FA TOTP, laporan bulanan, perbaikan berdasar data pemakaian.
- PWA hanya jika pindah hosting/domain sendiri.

### 17.3 Dependensi & critical path

```
Hosting teruji → Skema DB → Auth → CRUD konten → Review → Halaman publik → OSIS → Kualitas → Rilis MVP → Komunitas & Bilingual
```
- Tanpa hosting yang lolos checklist 14.7, jangan membangun fitur apa pun di atasnya.
- Tanpa alur review, konten tidak boleh tayang.
- Tanpa konten awal yang terverifikasi, peluncuran ditahan (lihat 17.4).
- Dependensi non-teknis yang harus **dimulai sejak F0** karena menunggu pihak lain: izin tertulis nama/logo (OQ-01), data profil terverifikasi (OQ-02, OQ-03, OQ-13), izin foto (OQ-06), persetujuan nama guru (OQ-14), dan penunjukan minimal 2 Super Admin (OQ-09). Ini bukan pekerjaan kode, tetapi sering menjadi penghambat rilis nyata.

### 17.4 Konten minimum saat launch

| Jenis | Jumlah | Catatan |
|---|---:|---|
| Berita | 6 | Minimal 2 per kategori utama |
| Pengumuman | 4 | 1 pinned, 1 mendesak |
| Agenda | 4 | 2 mendatang, 2 lampau |
| Profil | 4 halaman | Sejarah, visi-misi, struktur, sambutan |
| Guru & tendik | 8–12 entri | Nama + jabatan/mapel; tanpa kontak pribadi |
| Ekstrakurikuler | 8 | Dummy ditandai `[contoh]` sampai data asli |
| Prestasi | 5 | Gunakan inisial siswa |
| Fasilitas | 6 | Foto asli/ilustrasi berlabel |
| OSIS | 1 periode | Struktur inti + 5 program kerja |

> **Aturan:** tidak ada konten asal-asalan tanpa label ("Test Pengumuman", "Lorem ipsum"). Satu-satunya dummy yang boleh tayang adalah daftar ekstrakurikuler berlabel `[contoh]` (Lampiran E.1) bila data asli belum ada; ia wajib diganti data asli pada pembaruan konten pertama setelah rilis. Untuk jenis lain, lebih baik halaman dengan *empty state* yang jujur daripada data karangan.

---

## 18. QA, Test Plan & Acceptance Criteria

### 18.1 Strategi pengujian

| Level | Fokus | Kapan | Alat |
|---|---|---|---|
| Unit (ringan) | Helper, validasi, format tanggal | Selama development | PHP assert/skrip sederhana |
| Integrasi | CRUD + DB + upload | Akhir tiap fitur | Manual + data uji |
| End-to-end | Alur publish, review, aspirasi | Sebelum rilis | Manual skenario |
| Non-fungsional | Performa, aksesibilitas, keamanan | Paket 1D–1E (keamanan dasar sudah diuji sejak F0) | Lighthouse, axe, uji manual |
| UAT | Kesesuaian kebutuhan pengguna | Sebelum launch | OSIS + pembina |
| Regresi | Fitur lama tetap jalan | Setiap rilis | Checklist 20 kasus kunci |

**Lingkungan:**
- **Lokal:** PHP 8.x + MySQL, data uji.
- **Staging:** subdomain terpisah di hosting yang sama (jika memungkinkan) atau lokal.
- **Produksi:** hanya setelah checklist lulus; backup sebelum deploy.

### 18.2 Test case fungsional (contoh kunci)

| ID | Modul | Skenario | Ekspektasi |
|---|---|---|---|
| TC-01 | Auth | Login valid | Masuk dashboard, sesi dibuat |
| TC-02 | Auth | 5× password salah | Akun terkunci 15 menit, pesan generik |
| TC-03 | Auth | Akses `/admin` tanpa login | Redirect ke login |
| TC-04 | Auth | CSRF token salah | Ditolak 403 |
| TC-05 | Konten | Buat berita + upload thumbnail | Tersimpan, thumbnail terkompresi |
| TC-06 | Konten | Publish tanpa judul | Validasi gagal, data tidak tersimpan |
| TC-07 | Konten | XSS `<script>` di isi | Skrip disanitasi |
| TC-08 | Konten | Slug duplikat | Otomatis `-2` atau ditolak |
| TC-09 | Review | Kontributor kirim review | Status `submitted`, notifikasi reviewer |
| TC-10 | Review | Revisi tanpa catatan | Ditolak |
| TC-11 | Review | Approve | Status `published`, tampil publik |
| TC-12 | Review | (F1) Admin menyunting konten terbit; (F2) Editor menyunting konten terbit | F1: snapshot lama tersimpan & tercatat di log, Editor ditolak. F2: versi publik tetap sampai revisi disetujui |
| TC-12a | Review | Penulis menyetujui kontennya sendiri | Ditolak 403, tercatat di log |
| TC-12b | Review | Admin menerbitkan pengumuman lewat jalur cepat | Terbit, bertanda "tanpa review", notifikasi ke Admin lain |
| TC-12c | Cache | Buka `/kontak` dua kali berurutan | Token form berbeda/segar; halaman tidak berasal dari cache |
| TC-12d | Cache | Admin login melihat konten yang baru diedit | Versi terbaru tampil (bypass cache) |
| TC-12e | Keamanan | Akses langsung `/storage/cache/…`, `/config/…`, `/database/…` | 403/404 |
| TC-12f | Backup | Unduh dump DB | File diunduh sebagai stream, tidak ada berkas tertinggal di server |
| TC-13 | Pengumuman | `end_at` kemarin | Tidak tampil di Home; detail label "berakhir" |
| TC-14 | Pengumuman | 5 pinned | Home hanya 3 teratas |
| TC-15 | Upload | File `.php` sebagai `.jpg` | Ditolak (MIME) |
| TC-16 | Upload | Gambar 8 MB | Diterima setelah kompresi ≤300 KB |
| TC-17 | Pencarian | Kata kunci 2 karakter | Ditolak/validasi minimal 3 |
| TC-18 | Pencarian | Kata kunci berbahaya | Di-escape, tidak XSS |
| TC-19 | i18n | Pilih EN | URL `/en/`, string EN, konten fallback diberi label |
| TC-20 | Tema | Toggle gelap | Tema berubah, tersimpan setelah reload |
| TC-21 | Kontak | Kirim form valid | Tersimpan, tiket tampil, muncul di admin |
| TC-22 | Kontak | Honeypot terisi | Dianggap spam, tidak masuk |
| TC-23 | Aspirasi | Kirim anonim | Masuk antrean, IP hash, tanpa nama |
| TC-24 | Aspirasi | Rate limit (2/jam, 5/hari per IP hash) | Kiriman ke-3 dalam satu jam ditolak dengan pesan jelas |
| TC-25 | Peran | Editor akses pengaturan | 403 |
| TC-26 | Peran | Kontributor edit konten orang lain | Ditolak |
| TC-27 | Backup | Unduh backup DB dan unggahan (ZIP per bagian/FTP) | SQL lengkap; ZIP unggahan dapat dibuka |
| TC-28 | Restore | Impor backup di lokal | Data & gambar utuh |
| TC-29 | Routing | URL slug lama | Redirect 301 ke slug baru |
| TC-30 | Error | URL tidak ada | Halaman 404 ramah, status 404 |
| TC-M01 | Maintenance | Aktifkan saklar sebagai Admin, buka beranda sebagai pengunjung (tanpa login) | Halaman maintenance, status 503, header `Retry-After` + `X-Robots-Tag: noindex` |
| TC-M02 | Maintenance | Mode ON; pengunjung membuka `/berita`, `/pengumuman`, `/pencarian?q=a`, `/kontak`, `/sitemap.xml`, URL ngawur | Semuanya maintenance 503; tidak ada konten bocor di hasil/sitemap. `/robots.txt` tetap 200 (statis) |
| TC-M03 | Maintenance | Mode ON; pengunjung mengirim POST form kontak | Ditolak 503; **tidak ada baris baru** di `contact_messages` |
| TC-M04 | Maintenance | Mode ON; Super Admin dan Admin login, buka beranda & `/admin` | Situs tampil normal + banner maintenance + tautan nonaktifkan |
| TC-M05 | Maintenance | Mode ON; Editor/Kontributor login | Diarahkan ke halaman maintenance, sesi diakhiri dengan pesan jelas |
| TC-M06 | Maintenance | Mode ON; buka `/admin/login` tanpa login | Form login tetap tampil (daftar putih) |
| TC-M07 | Maintenance | Mode ON lalu Admin membuka halaman yang sebelumnya ter-cache | Admin melihat versi terbaru; pengunjung tetap 503 (tidak dari cache) |
| TC-M08 | Maintenance | Matikan database (kredensial salah sementara di lingkungan uji) lalu buka beranda | Halaman maintenance 503 bersih, tanpa pesan error/stack trace; tercatat di log aplikasi |
| TC-M09 | Maintenance | Buat `config/maintenance.lock`, nonaktifkan saklar di panel | Situs tetap maintenance sampai berkas dihapus |
| TC-M10 | Maintenance | Aktifkan/nonaktifkan saklar | Dialog konfirmasi bernama muncul; tercatat di log; lencana "MAINTENANCE" di dashboard; cache dikosongkan |
| TC-M11 | Maintenance | Mode ON; ukur halaman maintenance | ≤ 15 KB, tanpa query DB, kontras AA, tema gelap otomatis |
| TC-M12 | Maintenance | Mode ON; kunjungan pengunjung | Tidak menambah `page_views` (diuji setelah tabel statistik ada; sebelumnya cukup memastikan tidak ada penulisan DB) |

**Pemetaan uji ke paket kerja** (agar gerbang 17.1 hanya menguji fitur yang sudah ada):
- **F0:** TC-01–TC-04, TC-12e.
- **1A:** TC-05–TC-13, TC-15, TC-16, TC-25, TC-26, TC-29, TC-12a, TC-12b, TC-M01, TC-M04–TC-M06, TC-M08–TC-M12.
- **1B:** TC-14, TC-17, TC-18, TC-21, TC-22, TC-30, TC-M02, TC-M03.
- **1D:** TC-20, TC-12c, TC-12d, TC-M07 (bergantung pada cache HTML).
- **1E:** TC-12f, TC-27, TC-28 + regresi seluruh uji di atas.
- **F2:** TC-19, TC-23, TC-24, serta TC-12 (varian F2).

### 18.3 Uji non-fungsional

**Performa**
- Lighthouse mobile (Home, berita detail, OSIS): Performance ≥90, LCP ≤2,5 s, CLS ≤0,1.
- Uji 3G throttling; hitung request ≤12 (batas keras 25); total ≤400 KB (batas keras 500 KB).
- Uji 10 request paralel ke Home (cache aktif) — tidak error.

**Aksesibilitas**
- axe DevTools: 0 pelanggaran kritis.
- Navigasi keyboard penuh; focus terlihat; skip link.
- NVDA/TalkBack membaca heading, form, dan tombol dengan benar.
- Zoom 200% & reflow 320 px tanpa scroll horizontal.
- Kontras diuji di light & dark.

**Keamanan**
- Uji XSS di semua field teks.
- Uji SQL injection pada parameter rute & pencarian.
- Uji upload file berbahaya (PHP, SVG berisi script, polyglot).
- Uji akses langsung ke `config/`, `storage/`, `backup/`.
- Uji CSRF pada form mutasi.
- Uji session fixation & cookie flags.
- Cek security header via `curl -I`.

**Kompatibilitas**
- Chrome Android, Samsung Internet, Safari iOS, Firefox desktop, Edge.
- Mode hemat data & JS dimatikan (konten inti tetap terbaca).

**SEO**
- `curl` semua URL sitemap → 200.
- Rich Results Test untuk Article/Event/Breadcrumb.
- Canonical & hreflang resiprokal.
- Tidak ada halaman admin terindeks.

### 18.4 UAT (User Acceptance Test)

| Skenario | Aktor | Kriteria lulus |
|---|---|---|
| Menulis & menerbitkan berita | Sekretaris + Pembina | Selesai ≤10 menit, tanpa bantuan developer |
| Menemukan pengumuman | Siswa | ≤2 klik dari Home |
| Mengirim pesan lewat form kontak | Siswa | Berhasil, tampil di inbox admin |
| Mereset password anggota | Ketua | Anggota bisa login dengan password sementara |
| Mengaktifkan lalu menonaktifkan mode maintenance | Admin (Ketua/Pembina) | Pengunjung melihat halaman maintenance saat ON dan situs normal saat OFF; admin paham cara kerja kunci berkas |
| Backup & restore | Super Admin | Data utuh setelah restore |
| *(F2)* Mengirim aspirasi | Siswa | Berhasil, dapat tiket, muncul di admin |
| *(F2)* Menindaklanjuti aspirasi | Ketua OSIS | Status berubah + catatan |

### 18.5 Severity & exit criteria

| Severity | Definisi | Contoh |
|---|---|---|
| **Blocker** | Tidak bisa rilis | Login gagal, data hilang, XSS, halaman putih |
| **Critical** | Fungsi inti rusak | Publish gagal, upload gagal, backup korup |
| **Major** | Fungsi penting terganggu | Filter salah, layout rusak di mobile |
| **Minor** | Kosmetik/teks | Typo, spacing, ikon tidak sejajar |

**Rilis hanya jika:** 0 Blocker, 0 Critical, ≤3 Major dengan workaround, seluruh checklist Lampiran J tercentang, backup teruji, dan UAT disetujui.

---

## 19. Operasional & Serah Terima

### 19.1 Kepemilikan konten

| Area | Pemilik konten | Reviewer | Frekuensi update |
|---|---|---|---|
| Berita sekolah | Sekretaris OSIS | Ketua/Wakil/Pembina | 1–2/minggu |
| Pengumuman | Ketua/Wakil | Pembina | Sesuai kebutuhan |
| Agenda | Sekretaris | Ketua | Mingguan |
| Profil & akademik | Super Admin | Kepala sekolah/Pembina | Per semester |
| Guru & tendik | Super Admin | Pembina | Awal tahun ajaran |
| Prestasi | Wakil Ketua | Pembina | Setiap ada prestasi |
| Ekstrakurikuler | Wakil Ketua | Pembina | Awal tahun ajaran |
| OSIS (struktur/program) | Ketua | Pembina | Awal & akhir periode |
| Aspirasi | Ketua/Wakil | Pembina (isu sensitif) | Harian/mingguan |
| Galeri | Sekretaris | Ketua | Setiap kegiatan |
| Tentang situs/privasi | Super Admin | — | Perubahan kebijakan |

### 19.2 Ritme operasional

**Harian (10 menit)**
- Cek notifikasi: konten menunggu review, aspirasi baru, pesan kontak.
- Pastikan tidak ada error 5xx dan **mode maintenance berstatus OFF** (kecuali sedang ada pekerjaan yang tercatat).

**Mingguan (30 menit)**
- Review antrean konten (SLA 3 hari).
- Publikasikan minimal 1 konten.
- Cek tautan rusak & gambar hilang.
- Backup manual (unduh ZIP + SQL) → simpan di Google Drive/lokal.

**Bulanan (1 jam)**
- Audit konten kedaluwarsa (pengumuman, agenda).
- Cek statistik: hits, halaman populer, error.
- Perbarui halaman yang berubah (prestasi, agenda).
- Uji restore backup di lokal (bergilir).

**Per semester**
- Perbarui profil, akreditasi, jumlah siswa, kalender akademik.
- Audit akses pengguna (nonaktifkan yang tidak aktif).
- Review privasi: pastikan tidak ada data pribadi baru.
- Uji aksesibilitas & performa ulang.

**Per tahun ajaran**
- Buat periode OSIS baru; arsipkan periode lama.
- Rotasi password semua akun.
- Perbarui struktur pengurus & pembina.
- Evaluasi roadmap & backlog.

### 19.3 Prosedur backup

1. Login sebagai Super Admin → `/admin/backup`.
2. Klik "Unduh Backup Database" → file `.sql` dialirkan langsung ke perangkat; periksa ringkasan jumlah tabel/baris. (Fallback: ekspor via phpMyAdmin.)
3. Unduh unggahan: lewat FTP/File Manager, atau ZIP per bulan unggah dari halaman backup (FR-BACKUP-05).
4. Simpan di **dua tempat** (Google Drive pribadi + penyimpanan lokal), beri nama `sman2bt-db-YYYY-MM-DD.sql` dan `sman2bt-uploads-YYYY-MM.zip`.
5. Pastikan tidak ada file backup tersisa di server (FR-BACKUP-07).
6. Catat di log backup (tanggal, ukuran, lokasi).
7. **Uji restore** minimal 1×/bulan di lokal.

**Restore (ringkas):**
- Siapkan lingkungan lokal (PHP/MySQL).
- Impor SQL via phpMyAdmin.
- Ekstrak `uploads/` ke folder yang benar.
- Sesuaikan `config` (DB, URL).
- Uji 10 URL kunci + login admin.
- Jika berhasil, pulihkan ke produksi **saat mode maintenance ON**; bila database sedang diimpor/tidak stabil, buat `config/maintenance.lock` lewat FTP (FR-MAINT-10) dan hapus setelah uji URL kunci lulus.

### 19.4 Dokumentasi wajib

| Dokumen | Isi | Lokasi |
|---|---|---|
| `README.md` | Ringkasan, stack, cara menjalankan lokal | Root repo |
| `docs/setup.md` | Instalasi, konfigurasi, migrasi | Repo |
| `docs/admin-guide.md` | Panduan menulis, review, upload, aspirasi | Repo |
| `docs/hosting-notes.md` | Batas hosting, hasil uji, kredensial (tanpa password) | Repo privat |
| `docs/backup-restore.md` | Prosedur langkah demi langkah | Repo |
| `docs/handover.md` | Daftar akun, kontak, status, risiko | Repo privat |
| `CHANGELOG.md` | Riwayat rilis | Repo |

### 19.5 Serah terima (handover)

**Sebelum lulus / mundur:**
1. Pastikan minimal **2 Super Admin** aktif.
2. Rotasi semua password (hosting, DB, admin, email pemulihan).
3. Transfer kepemilikan akun hosting/domain ke email sekolah atau penerus yang disetujui pembina.
4. Ekspor DB + uploads; verifikasi restore.
5. Nonaktifkan akun lama (jangan hapus, agar riwayat penulis utuh).
6. Perbarui `/tentang-situs` (tim, kontak) dan `/kredit`.
7. Serahkan dokumen: arsitektur, akun, prosedur backup, kontak pembina.
8. Masa tumpang-tindih dengan penerus berlangsung **sampai penerus berhasil menyelesaikan checklist serah terima ini sendiri** (login, publish, review, backup + restore, ganti password), bukan sampai batas waktu tertentu.
9. Jika tidak ada penerus: ubah situs menjadi **read-only/statis**, umumkan, dan simpan arsip.

### 19.6 Rencana sunset

- Nonaktifkan form (aspirasi/kontak) terlebih dahulu.
- Arsipkan konten ke ZIP statis + SQL.
- Tampilkan halaman "Arsip" dengan penjelasan.
- Lepaskan domain setelah 12 bulan atau alihkan ke kanal resmi.

---

## 20. Open Questions

| ID | Pertanyaan | Mengapa penting | Default sementara |
|---|---|---|---|
| OQ-01 | Apakah sekolah memberi izin tertulis penggunaan nama & logo? | Legalitas & keberlanjutan | Ajukan surat; tampilkan disclaimer |
| OQ-02 | Siapa kepala sekolah saat ini? | Halaman sambutan & struktur | Kosongkan, jangan mengarang |
| OQ-03 | Kode pos benar: 74863 atau 73563? | JSON-LD & kontak | Kosongkan field `postalCode` di JSON-LD sampai terverifikasi (jangan menayangkan angka tebakan) |
| OQ-04 | Berapa jumlah & nama ekstrakurikuler aktual? | Konten | Dummy berlabel `[contoh]` |
| OQ-05 | Apakah ada logo OSIS terpisah? | Identitas | Gunakan logo sekolah |
| OQ-06 | Foto kegiatan mana yang boleh dipublikasikan? | Privasi & hak cipta | Placeholder/ilustrasi |
| OQ-07 | Apakah nama `sman2bt` tersedia di `.page.gd` InfinityFree? | Domain | Dipastikan saat pendaftaran (14.7); fallback subdomain di 14.4 |
| OQ-08 | Apakah akan ada domain permanen (`.my.id`/`.sch.id`)? | Kredibilitas & SEO | Subdomain gratis |
| OQ-09 | Siapa penerus pengelola? | Keberlanjutan | Minimal 2 Super Admin |
| OQ-10 | Apakah ada situs resmi sekolah yang harus ditautkan? | Menghindari duplikasi/konflik | Cari & tautkan jika ada |
| OQ-11 | Nomor telepon/email publik mana yang boleh ditampilkan? | Kontak | Hanya kanal sekolah yang terverifikasi |
| OQ-12 | Apakah nama siswa boleh tampil lengkap di prestasi? | Privasi | Inisial + kelas |
| OQ-13 | Data kalender akademik tahun ini? | Konten akademik | Kosong + ajakan hubungi sekolah |
| OQ-14 | Apakah guru setuju nama & foto ditampilkan? | Privasi | Nama + jabatan saja, tanpa foto |
| OQ-15 | Siapa yang memegang akun hosting/domain? | Keamanan | Pemilik + pembina |

> Pertanyaan ini **tidak menghambat** pengembangan; default sementara dipakai sampai jawaban tersedia, dan ditandai di konten.

---

## Lampiran A — Sitemap Detail

| URL | Halaman | Template | Akses | Fase | SEO |
|---|---|---|---|---|---|
| `/` | Beranda | `home` | Publik | MVP | index, priority 1.0 |
| `/profil` | Profil (hub) | `page-hub` | Publik | MVP | index |
| `/profil/sejarah` | Sejarah sekolah | `page` | Publik | MVP | index |
| `/profil/visi-misi` | Visi & Misi | `page` | Publik | MVP | index |
| `/profil/struktur` | Struktur organisasi | `page-staff` | Publik | MVP | index |
| `/profil/sambutan` | Sambutan kepala sekolah | `page` | Publik | MVP | index |
| `/profil/guru` | Guru & tenaga kependidikan | `staff-list` | Publik | MVP | index |
| `/akademik` | Akademik (hub) | `page-hub` | Publik | MVP | index |
| `/akademik/kurikulum` | Kurikulum | `page` | Publik | MVP | index |
| `/akademik/kalender` | Kalender akademik | `calendar` | Publik | MVP | index |
| `/kesiswaan` | Kesiswaan (hub) | `page-hub` | Publik | MVP | index |
| `/kesiswaan/tata-tertib` | Tata tertib | `page` | Publik | F2 | index |
| `/osis` | OSIS (hub + berita) | `osis-home` | Publik | MVP | index |
| `/osis/struktur` | Struktur pengurus | `osis-structure` | Publik | MVP | index |
| `/osis/program-kerja` | Program kerja | `osis-programs` | Publik | MVP | index |
| `/osis/bergabung` | Cara bergabung OSIS | `page` | Publik | F2 | index |
| `/osis/aspirasi` | Form aspirasi | `form` | Publik | F2 | **noindex** (halaman form; tidak di-cache) |
| `/osis/arsip/{periode}` | Arsip periode | `osis-archive` | Publik | F2 | index |
| `/ekstrakurikuler` | Daftar ekskul | `list-cards` | Publik | MVP | index |
| `/ekstrakurikuler/{slug}` | Detail ekskul | `detail` | Publik | MVP | index |
| `/prestasi` | Daftar prestasi | `list-filter` | Publik | MVP | index |
| `/berita` | Daftar berita | `list-news` | Publik | MVP | index |
| `/berita/kategori/{slug}` | Berita per kategori | `list-news` | Publik | MVP | index |
| `/berita/{slug}` | Detail berita | `article` | Publik | MVP | index, Article |
| `/pengumuman` | Daftar pengumuman | `list-ann` | Publik | MVP | index |
| `/pengumuman/{slug}` | Detail pengumuman | `announcement` | Publik | MVP | index |
| `/agenda` | Agenda | `list-events` | Publik | MVP | index |
| `/agenda/{slug}` | Detail agenda | `event` | Publik | MVP | index, Event |
| `/fasilitas` | Fasilitas | `list-cards` | Publik | MVP | index |
| `/galeri` | Album galeri | `gallery` | Publik | F2 | index |
| `/galeri/{album}` | Detail album | `gallery-album` | Publik | F2 | index |
| `/unduhan` | Pusat unduhan | `downloads` | Publik | F2 | index |
| `/kontak` | Kontak | `contact` | Publik | MVP | index |
| `/pencarian` | Hasil pencarian | `search` | Publik | MVP | **noindex** |
| `/tentang-situs` | Tentang situs | `page` | Publik | MVP | index |
| `/tentang-situs/privasi` | Kebijakan privasi | `page` | Publik | MVP | index |
| `/tentang-situs/disclaimer` | Disclaimer | `page` | Publik | MVP | index |
| `/kredit` | Kredit & atribusi | `page` | Publik | MVP | index |
| `/en/...` | Cermin bahasa Inggris | semua | Publik | F2 | hreflang |
| `/profil/fasilitas` | Redirect 301 ke `/fasilitas` | — | Publik | MVP | — |
| `/admin/login` | Login admin | `auth` | Publik | MVP | **noindex** |
| `/admin` | Dashboard | `admin` | Login | MVP | noindex |
| `/admin/{modul}` | CRUD modul | `admin` | Login + izin | MVP/F2 | noindex |
| `/404` | Tidak ditemukan | `error` | Publik | MVP | noindex |
| `/sitemap.xml` | Sitemap | XML | Publik | MVP | — |
| `/robots.txt` | Robots | text | Publik | MVP | — |

**Aturan:** setiap URL publik punya canonical; URL admin & pencarian `noindex, nofollow`; URL `/en/` hanya dibuat jika halaman benar-benar diterjemahkan.

---

## Lampiran B — Wireframe Teks

### B.1 Profil (mobile)

```
┌─────────────────────────────┐
│ [logo] Profil               │
├─────────────────────────────┤
│ TAB: Sejarah | Visi |       │
│      Struktur | Sambutan    │
├─────────────────────────────┤
│ Gambar/ilustrasi 16:9       │
│ Judul bagian                │
│ Paragraf isi...             │
│                             │
│ Info singkat:               │
│ • NPSN [terverifikasi]      │
│ • Akreditasi [terverifikasi]│
│ • Jumlah siswa [terverifikasi]│
├─────────────────────────────┤
│ [Guru & Tendik] [Fasilitas] │
└─────────────────────────────┘
```

### B.2 Daftar berita

```
Judul halaman: Berita
Filter: [Semua] [Akademik] [OSIS] [Prestasi]
─────────────────────────────
[thumb 16:9] Kategori · 22 Nov
Judul berita yang panjang
Ringkasan satu–dua baris...
─────────────────────────────
[thumb] ...
─────────────────────────────
[ Sebelumnya ]  1 2 3  [ Berikutnya ]
```

### B.3 Halaman OSIS

```
Hero: Logo OSIS + "OSIS SMAN 2 Banama Tingang"
Periode 2026/2027
[Tentang] [Struktur] [Program] [Aspirasi*] [Arsip*]   (*F2)
─────────────────────────────
PROGRAM UNGGULAN
[Kartu] [Kartu] [Kartu]
─────────────────────────────
BERITA OSIS
[Kartu berita]
─────────────────────────────
STRUKTUR SINGKAT
Ketua · Wakil · Sekretaris · Bendahara
[Lihat struktur lengkap →]
─────────────────────────────
CTA (F2; disembunyikan sampai fitur aspirasi aktif): "Punya aspirasi? Sampaikan secara anonim →"
```

### B.4 Form aspirasi (F2)

```
Kategori: [Akademik ▾]
Isi aspirasi (20–1000 karakter)
┌─────────────────────────────┐
│                             │
└─────────────────────────────┘
[ ] Saya ingin dihubungi (opsional)
    Nama/WA: ________________
Pertanyaan singkat: Nama sekolah ini SMAN 2 ______ ?
[ ] Saya setuju dengan kebijakan privasi
(field honeypot tersembunyi + time-trap; tanpa captcha pihak ketiga)
[Kirim aspirasi]
```

### B.5 Admin — editor berita (mobile)

```
← Kembali        [Draft ▾]  [⋯]
─────────────────────────────
Judul: ______________________
Slug:  otomatis-berita-...
─────────────────────────────
[ Thumbnail + ]  [ Tambah media ]
─────────────────────────────
B I  H2 H3  • Daftar  🔗  🖼  ▶   [Tulis | Pratinjau]
┌─────────────────────────────┐
│ Tulis isi berita (Markdown  │
│ terbatas; tombol di atas    │
│ menyisipkan sintaksnya)...  │
└─────────────────────────────┘
─────────────────────────────
Kategori [OSIS ▾]  Tag [+]
Ringkasan: __________________
─────────────────────────────
[Preview]  [Simpan draft]
[Kirim untuk review]
```

### B.6 Admin — antrean review

```
Review Konten            [3]
Filter: [Menunggu] [Revisi] [Semua]
─────────────────────────────
┌─────────────────────────────┐
│ [thumb] Judul konten        │
│ Rani · OSIS · 2 jam lalu    │
│ [Lihat] [Setujui] [Revisi]  │
└─────────────────────────────┘
```

---

## Lampiran C — ERD & Skema Database

### C.1 ERD lengkap

```mermaid
erDiagram
    users ||--o{ posts : author
    users ||--o{ announcements : author
    users ||--o{ events : author
    users ||--o{ media : uploads
    users ||--o{ review_logs : reviews
    users ||--o{ activity_logs : acts
    users }o--o| osis_periods : belongs
    categories ||--o{ posts : has
    posts }o--o{ tags : post_tags
    posts }o--o| media : thumbnail
    announcements }o--o| media : attachment
    achievements }o--o| media : photo
    extracurriculars }o--o| media : photo
    facilities }o--o| media : photo
    albums ||--o{ album_items : contains
    album_items }o--o| media : uses
    osis_periods ||--o{ osis_members : has
    osis_periods ||--o{ osis_programs : has
    osis_periods ||--o{ aspirations : receives
    pages ||--o{ content_revisions : history
    posts ||--o{ content_revisions : history
```

### C.2 DDL inti (MariaDB 11.4)

```sql
-- 1. Pengguna
CREATE TABLE users (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  display_name VARCHAR(100) NOT NULL,
  role ENUM('super_admin','admin','editor','contributor') NOT NULL DEFAULT 'contributor',
  osis_position VARCHAR(100) NULL,
  osis_period_id INT UNSIGNED NULL,
  avatar_media_id INT UNSIGNED NULL,
  is_active TINYINT(1) NOT NULL DEFAULT 1,
  must_change_password TINYINT(1) NOT NULL DEFAULT 0,
  last_login_at DATETIME NULL,
  failed_attempts TINYINT UNSIGNED NOT NULL DEFAULT 0,
  locked_until DATETIME NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  deleted_at DATETIME NULL,
  INDEX idx_users_role (role),
  INDEX idx_users_period (osis_period_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 2. Kategori & tag
CREATE TABLE categories (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(80) NOT NULL,
  slug VARCHAR(100) NOT NULL UNIQUE,
  description VARCHAR(255) NULL,
  sort_order SMALLINT NOT NULL DEFAULT 0,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE tags (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(60) NOT NULL,
  slug VARCHAR(80) NOT NULL UNIQUE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 3. Berita
CREATE TABLE posts (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(160) NOT NULL,
  slug VARCHAR(180) NOT NULL UNIQUE,
  excerpt VARCHAR(320) NULL,
  content MEDIUMTEXT NOT NULL,
  category_id INT UNSIGNED NULL,
  thumbnail_id INT UNSIGNED NULL,
  author_id INT UNSIGNED NOT NULL,
  status ENUM('draft','submitted','revision','approved','published','archived','rejected')
         NOT NULL DEFAULT 'draft',
  is_featured TINYINT(1) NOT NULL DEFAULT 0,
  published_at DATETIME NULL,
  views INT UNSIGNED NOT NULL DEFAULT 0,
  lang CHAR(2) NOT NULL DEFAULT 'id',
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  deleted_at DATETIME NULL,
  INDEX idx_posts_status_date (status, published_at),
  INDEX idx_posts_category (category_id),
  INDEX idx_posts_author (author_id),
  FULLTEXT KEY ft_posts (title, excerpt, content)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE post_tags (
  post_id INT UNSIGNED NOT NULL,
  tag_id INT UNSIGNED NOT NULL,
  PRIMARY KEY (post_id, tag_id),
  INDEX idx_pt_tag (tag_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 4. Pengumuman
CREATE TABLE announcements (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(160) NOT NULL,
  slug VARCHAR(180) NOT NULL UNIQUE,
  content MEDIUMTEXT NOT NULL,
  priority ENUM('normal','important','urgent') NOT NULL DEFAULT 'normal',
  is_pinned TINYINT(1) NOT NULL DEFAULT 0,
  start_at DATETIME NOT NULL,
  end_at DATETIME NULL,
  attachment_media_id INT UNSIGNED NULL,
  status ENUM('draft','submitted','revision','approved','published','archived','rejected')
         NOT NULL DEFAULT 'draft',
  author_id INT UNSIGNED NOT NULL,
  lang CHAR(2) NOT NULL DEFAULT 'id',
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  deleted_at DATETIME NULL,
  INDEX idx_ann_active (status, start_at, end_at),
  INDEX idx_ann_pin (is_pinned, priority)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 5. Agenda
CREATE TABLE events (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(160) NOT NULL,
  slug VARCHAR(180) NOT NULL UNIQUE,
  description TEXT NULL,
  start_at DATETIME NOT NULL,
  end_at DATETIME NULL,
  all_day TINYINT(1) NOT NULL DEFAULT 0,
  location VARCHAR(200) NULL,
  organizer VARCHAR(120) NULL,
  category VARCHAR(60) NULL,
  status ENUM('draft','submitted','revision','approved','published','archived','rejected')
         NOT NULL DEFAULT 'draft',
  author_id INT UNSIGNED NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  deleted_at DATETIME NULL,
  INDEX idx_events_start (start_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 6. Halaman statis & revisi
CREATE TABLE pages (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(160) NOT NULL,
  slug VARCHAR(180) NOT NULL UNIQUE,
  content MEDIUMTEXT NOT NULL,
  template VARCHAR(40) NOT NULL DEFAULT 'page',
  meta_title VARCHAR(160) NULL,
  meta_description VARCHAR(200) NULL,
  status ENUM('draft','published','archived') NOT NULL DEFAULT 'draft',
  lang CHAR(2) NOT NULL DEFAULT 'id',
  updated_by INT UNSIGNED NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE content_revisions (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  entity_type ENUM('post','page','announcement') NOT NULL,
  entity_id INT UNSIGNED NOT NULL,
  title VARCHAR(160) NULL,
  content MEDIUMTEXT NOT NULL,
  edited_by INT UNSIGNED NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_rev_entity (entity_type, entity_id, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 7. Media
CREATE TABLE media (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  filename VARCHAR(120) NOT NULL UNIQUE,
  original_name VARCHAR(200) NOT NULL,
  mime VARCHAR(80) NOT NULL,
  size INT UNSIGNED NOT NULL,
  width SMALLINT UNSIGNED NULL,
  height SMALLINT UNSIGNED NULL,
  path VARCHAR(255) NOT NULL,
  variants JSON NULL,
  alt_text VARCHAR(200) NULL,
  credit VARCHAR(150) NULL,
  uploaded_by INT UNSIGNED NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_media_user (uploaded_by)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 8. Ekskul, prestasi, fasilitas
CREATE TABLE extracurriculars (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(120) NOT NULL,
  slug VARCHAR(140) NOT NULL UNIQUE,
  category VARCHAR(60) NULL,
  description TEXT NULL,
  mentor VARCHAR(120) NULL,
  schedule VARCHAR(120) NULL,
  location VARCHAR(120) NULL,
  join_info VARCHAR(255) NULL,
  photo_id INT UNSIGNED NULL,
  is_active TINYINT(1) NOT NULL DEFAULT 1,
  sort_order SMALLINT NOT NULL DEFAULT 0,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE achievements (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(180) NOT NULL,
  level ENUM('school','district','regency','province','national','international') NOT NULL,
  placement VARCHAR(60) NULL,
  year SMALLINT NOT NULL,
  participant_display ENUM('full','initial') NOT NULL DEFAULT 'initial',
  participant_name VARCHAR(160) NULL,
  class VARCHAR(20) NULL,
  mentor VARCHAR(120) NULL,
  photo_id INT UNSIGNED NULL,
  description TEXT NULL,
  status ENUM('draft','published','archived') NOT NULL DEFAULT 'draft',
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_ach_year (year),
  INDEX idx_ach_level (level)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE staff_members (   -- guru & tenaga kependidikan (nama + jabatan/mapel saja)
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(120) NOT NULL,
  position VARCHAR(120) NOT NULL,
  subject VARCHAR(80) NULL,
  photo_id INT UNSIGNED NULL,          -- hanya bila ada izin tertulis
  is_visible TINYINT(1) NOT NULL DEFAULT 1,
  sort_order SMALLINT NOT NULL DEFAULT 0,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_staff_visible (is_visible, sort_order)
  -- TIDAK ADA kolom NIP/NUPTK/HP/email/alamat (Bab 15.3)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE facilities (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(120) NOT NULL,
  slug VARCHAR(140) NOT NULL UNIQUE,
  category VARCHAR(60) NULL,
  description TEXT NULL,
  photo_id INT UNSIGNED NULL,
  sort_order SMALLINT NOT NULL DEFAULT 0,
  is_active TINYINT(1) NOT NULL DEFAULT 1
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 9. Galeri & unduhan
CREATE TABLE albums (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(160) NOT NULL,
  slug VARCHAR(180) NOT NULL UNIQUE,
  description TEXT NULL,
  event_date DATE NULL,
  cover_media_id INT UNSIGNED NULL,
  status ENUM('draft','published','archived') NOT NULL DEFAULT 'draft',
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE album_items (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  album_id INT UNSIGNED NOT NULL,
  media_id INT UNSIGNED NULL,
  video_url VARCHAR(255) NULL,
  caption VARCHAR(255) NULL,
  sort_order SMALLINT NOT NULL DEFAULT 0,
  INDEX idx_items_album (album_id, sort_order)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE downloads (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(160) NOT NULL,
  media_id INT UNSIGNED NOT NULL,
  category VARCHAR(60) NULL,
  description VARCHAR(255) NULL,
  is_public TINYINT(1) NOT NULL DEFAULT 1,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 10. OSIS
CREATE TABLE osis_periods (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(40) NOT NULL,
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  is_active TINYINT(1) NOT NULL DEFAULT 0,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  UNIQUE KEY uq_period_name (name)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE osis_members (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  period_id INT UNSIGNED NOT NULL,
  position VARCHAR(100) NOT NULL,
  name VARCHAR(120) NOT NULL,
  class VARCHAR(20) NULL,
  photo_id INT UNSIGNED NULL,
  sort_order SMALLINT NOT NULL DEFAULT 0,
  is_visible TINYINT(1) NOT NULL DEFAULT 1,
  INDEX idx_members_period (period_id, sort_order)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE osis_programs (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  period_id INT UNSIGNED NOT NULL,
  field VARCHAR(80) NULL,
  title VARCHAR(160) NOT NULL,
  description TEXT NULL,
  target VARCHAR(160) NULL,
  status ENUM('planned','ongoing','done','cancelled') NOT NULL DEFAULT 'planned',
  start_date DATE NULL,
  end_date DATE NULL,
  sort_order SMALLINT NOT NULL DEFAULT 0,
  INDEX idx_programs_period (period_id, status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE aspirations (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  ticket_code VARCHAR(20) NOT NULL UNIQUE,
  category VARCHAR(60) NOT NULL,
  content TEXT NOT NULL,
  contact_optional VARCHAR(120) NULL,
  status ENUM('new','in_progress','done','rejected','spam') NOT NULL DEFAULT 'new',
  internal_note TEXT NULL,
  public_response TEXT NULL,
  is_published TINYINT(1) NOT NULL DEFAULT 0,
  ip_hash CHAR(64) NULL,
  period_id INT UNSIGNED NULL,
  handled_by INT UNSIGNED NULL,
  handled_at DATETIME NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_asp_status (status, created_at),
  INDEX idx_asp_period (period_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 11. Interaksi
CREATE TABLE contact_messages (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  ticket_code VARCHAR(20) NOT NULL UNIQUE,
  name VARCHAR(100) NOT NULL,
  contact VARCHAR(150) NULL,   -- WhatsApp atau email, opsional (diisi pengirim)
  subject VARCHAR(160) NOT NULL,
  message TEXT NOT NULL,
  status ENUM('new','read','replied','archived','spam') NOT NULL DEFAULT 'new',
  ip_hash CHAR(64) NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_msg_status (status, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE review_logs (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  entity_type VARCHAR(30) NOT NULL,
  entity_id INT UNSIGNED NOT NULL,
  reviewer_id INT UNSIGNED NOT NULL,
  action ENUM('submit','approve','revision','reject','publish','unpublish') NOT NULL,
  note TEXT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_review_entity (entity_type, entity_id, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE notifications (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  user_id INT UNSIGNED NOT NULL,
  type VARCHAR(40) NOT NULL,
  title VARCHAR(160) NOT NULL,
  url VARCHAR(255) NULL,
  is_read TINYINT(1) NOT NULL DEFAULT 0,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_notif_user (user_id, is_read, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 12. Sistem
CREATE TABLE settings (
  `key` VARCHAR(80) PRIMARY KEY,
  `value` TEXT NULL,
  `type` ENUM('string','int','bool','json') NOT NULL DEFAULT 'string',
  `group` VARCHAR(40) NOT NULL DEFAULT 'general',
  updated_by INT UNSIGNED NULL,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE activity_logs (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  user_id INT UNSIGNED NULL,
  action VARCHAR(60) NOT NULL,
  entity_type VARCHAR(30) NULL,
  entity_id INT UNSIGNED NULL,
  summary VARCHAR(255) NULL,
  ip_hash CHAR(64) NULL,
  user_agent VARCHAR(255) NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_log_user (user_id, created_at),
  INDEX idx_log_action (action, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE login_attempts (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) NOT NULL,
  ip_hash CHAR(64) NOT NULL,
  success TINYINT(1) NOT NULL DEFAULT 0,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_attempt (username, ip_hash, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE redirects (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  from_path VARCHAR(255) NOT NULL UNIQUE,
  to_path VARCHAR(255) NOT NULL,
  code SMALLINT NOT NULL DEFAULT 301,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE page_views (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  view_date DATE NOT NULL,
  path VARCHAR(255) NOT NULL,
  hits INT UNSIGNED NOT NULL DEFAULT 1,
  UNIQUE KEY uq_view (view_date, path)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 13. Terjemahan (dibuat di F2; arsitektur kamus UI sudah ada sejak F0)
CREATE TABLE translations (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  entity_type VARCHAR(30) NOT NULL,
  entity_id INT UNSIGNED NOT NULL,
  field VARCHAR(40) NOT NULL,
  lang CHAR(2) NOT NULL,
  value MEDIUMTEXT NOT NULL,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE KEY uq_tr (entity_type, entity_id, field, lang)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### C.3 Catatan implementasi

1. **Tanpa view/trigger/stored procedure** — MariaDB InfinityFree tidak mengizinkannya; semua agregasi di PHP.
2. **FK opsional.** Jika ditambahkan, gunakan `ON DELETE RESTRICT`; soft delete tetap di aplikasi. Untuk impor cepat, index saja sudah cukup.
3. **FULLTEXT** tersedia di InnoDB; jika tidak, fallback `LIKE` dengan batas hasil.
4. **JSON** didukung MariaDB 11.4; jika ragu, simpan sebagai TEXT.
5. **Timezone:** simpan UTC, konversi ke `Asia/Jakarta` saat tampil. Karena `CURRENT_TIMESTAMP` mengikuti zona waktu server DB, setiap koneksi PDO wajib menjalankan `SET time_zone = '+00:00'` sebelum query (diuji di onboarding 14.7).
6. **Konten Markdown:** kolom `content` pada `posts`/`announcements`/`pages` menyimpan **teks Markdown**; HTML hasil render hanya ada di cache. Gambar dirujuk lewat `media:ID`.
7. **Bidang OSIS (FR-OSIS-10):** daftar bidang yang dapat dikonfigurasi disimpan di `settings` (`osis_fields`, tipe `json`), bukan di-hardcode; `osis_programs.field` menyimpan namanya.
8. **Pengosongan `ip_hash`:** lazy job pemeliharaan menjalankan `UPDATE aspirations SET ip_hash = NULL WHERE created_at < (UTC_NOW - 30 hari)`.
9. **Kunci `settings` untuk maintenance (FR-MAINT):** `maintenance_mode` (bool, default `0`), `maintenance_title`, `maintenance_message`, `maintenance_eta_text` (teks bebas), `maintenance_retry_after` (int detik, default `3600`), `maintenance_started_at` (UTC, untuk pengingat >24 jam). Nilai efektif **disalin** ke `storage/state/maintenance.json` setiap kali berubah agar dapat dibaca tanpa database.
10. **Migrasi:** file `001_init.sql`, `002_seed.sql`, dst.; dijalankan dari admin, dicatat di `settings.schema_version`.

---

## Lampiran D — Design Token Lengkap

### D.1 Warna (CSS custom properties)

```css
:root {
  /* Merek */
  --navy-900:#0B2F36; --navy-800:#103E46; --navy-700:#17525C;
  --cyan-500:#45C1D3; --cyan-600:#2AA6B8;
  --gold-500:#EB8B10; --gold-600:#C97407;
  --teal-500:#1EA08D; --teal-600:#177F71;
  --maroon-700:#741F19; --cream-100:#FBE4C1; --cream-50:#FDF3E3;

  /* Light theme — NILAI MENGIKUTI TABEL 12.2 (sumber tunggal) */
  --bg:#FDF8F0;
  --surface:#FFFFFF;
  --surface-alt:#F7EEDD;
  --text:#0F2E36;            /* 13,6:1 di --bg */
  --text-muted:#4A6469;
  --text-subtle:#566B70;
  --border:#94815F;          /* border input/komponen (≥3:1) */
  --border-subtle:#E3D5BC;   /* pemisah dekoratif — BUKAN border input */
  --primary:#0E4C59;
  --primary-hover:#0B3A44;
  --on-primary:#FFFFFF;
  --secondary:#1B7F6E;
  --on-secondary:#FFFFFF;
  --accent:#45C1D3;          /* dekoratif saja */
  --accent-text:#0A6A77;     /* teks beraksen cyan */
  --gold:#EB8B10;            /* dekoratif saja */
  --gold-text:#8A5A00;       /* teks beraksen emas */
  --on-gold:#3A2600;         /* teks di atas emas */
  --danger:#B3261E; --success:#1B7A4B; --warning:#8A5300;
  --focus:#0A6A77;           /* cyan #45C1D3 TIDAK boleh jadi focus ring di tema terang (2,0:1) */

  /* Tipografi */
  --font-sans:"Plus Jakarta Sans", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --fs-display:2.5rem; --lh-display:1.1;
  --fs-h1:2rem;        --lh-h1:1.15;
  --fs-h2:1.625rem;    --lh-h2:1.2;
  --fs-h3:1.375rem;    --lh-h3:1.25;
  --fs-h4:1.125rem;    --lh-h4:1.3;
  --fs-body:1rem;      --lh-body:1.65;
  --fs-sm:.875rem;     --lh-sm:1.5;
  --fs-xs:.75rem;      --lh-xs:1.4;

  /* Spasi, radius, bayangan */
  --sp-1:.25rem; --sp-2:.5rem; --sp-3:.75rem; --sp-4:1rem;
  --sp-6:1.5rem; --sp-8:2rem; --sp-12:3rem; --sp-16:4rem; --sp-24:6rem;
  --r-sm:6px; --r-md:8px; --r-lg:12px; --r-xl:20px; --r-pill:999px;
  --shadow-sm:0 1px 2px rgba(16,62,70,.08);
  --shadow-md:0 4px 12px rgba(16,62,70,.10);
  --shadow-lg:0 12px 32px rgba(16,62,70,.14);
  --container:1200px; --article:720px; --gutter:1rem;
}

@media (min-width:768px){ :root{ --fs-display:3rem; --fs-h1:2.5rem; --fs-h2:2rem; --gutter:1.5rem; } }
@media (min-width:1024px){ :root{ --fs-display:3.5rem; --fs-h1:2.75rem; --fs-h2:2.125rem; } }

/* Tema gelap — nilai mengikuti tabel 12.2. Dua selektor berbagi satu set nilai:
   (1) mengikuti sistem selama pengguna belum memilih manual,
   (2) pilihan manual lewat atribut data-theme="dark". */
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg:#06161A; --surface:#0C242A; --surface-alt:#113038;
    --text:#F4EDE1; --text-muted:#B9C9CB; --text-subtle:#93A8AB;
    --border:#5A7F87; --border-subtle:#254249;
    --primary:#45C1D3; --primary-hover:#6FD3E1; --on-primary:#04191D;
    --secondary:#4FCBAE; --on-secondary:#04211B;
    --accent-text:#7BDCE8; --gold-text:#F6CE6F; --on-gold:#2A1A00;
    --danger:#FF9C93; --success:#57D394; --warning:#F0B84E;
    --focus:#7BDCE8;
    --shadow-sm:0 1px 2px rgba(0,0,0,.4);
    --shadow-md:0 4px 12px rgba(0,0,0,.45);
    --shadow-lg:0 12px 32px rgba(0,0,0,.55);
  }
}
:root[data-theme="dark"] {
  --bg:#06161A; --surface:#0C242A; --surface-alt:#113038;
  --text:#F4EDE1; --text-muted:#B9C9CB; --text-subtle:#93A8AB;
  --border:#5A7F87; --border-subtle:#254249;
  --primary:#45C1D3; --primary-hover:#6FD3E1; --on-primary:#04191D;
  --secondary:#4FCBAE; --on-secondary:#04211B;
  --accent-text:#7BDCE8; --gold-text:#F6CE6F; --on-gold:#2A1A00;
  --danger:#FF9C93; --success:#57D394; --warning:#F0B84E;
  --focus:#7BDCE8;
  --shadow-sm:0 1px 2px rgba(0,0,0,.4);
  --shadow-md:0 4px 12px rgba(0,0,0,.45);
  --shadow-lg:0 12px 32px rgba(0,0,0,.55);
}
```

**Aturan kontras:**
- Cyan `#45C1D3` (2,0:1) dan emas `#EB8B10` (2,4:1) **hanya dekoratif** — jangan untuk teks.
- Putih di atas emas = 2,55:1 → **dilarang**.
- Tombol emas memakai `--on-gold` (`#3A2600` terang / `#2A1A00` gelap), bukan putih.
- Border input memakai `--border`; `--border-subtle` hanya untuk pemisah dekoratif (1,45:1).
- Focus ring memakai `--focus` (`#0A6A77` terang, `#7BDCE8` gelap), bukan cyan dekoratif.
- Nilai kontras di atas adalah hasil hitung awal; **ukur ulang dengan alat** (mis. axe/WebAIM) pada implementasi nyata sebelum rilis.

### D.2 Skala tipografi

| Token | Mobile | Desktop | Line-height | Pemakaian |
|---|---:|---:|---:|---|
| `display` | 40 px | 56 px | 1.1 | Hero |
| `h1` | 32 px | 44 px | 1.15 | Judul halaman |
| `h2` | 26 px | 34 px | 1.2 | Seksi |
| `h3` | 22 px | 26 px | 1.25 | Sub-seksi |
| `h4` | 18 px | 20 px | 1.3 | Kartu |
| `body` | 16 px | 16 px (artikel panjang: 18 px) | 1.65 | Paragraf |
| `sm` | 14 px | 14 px | 1.5 | Meta |
| `xs` | 12 px | 12 px | 1.4 | Caption |

Bobot: 400 body, 500 label, 600 heading, 700 hero. Maksimal 2 baris judul kartu (line-clamp).

### D.3 Spesifikasi komponen

| Komponen | Spesifikasi |
|---|---|
| Tombol primer | Tinggi 44 px (mobile) / 48 px; padding 12–20 px; radius 8; bg `--primary`; teks `--on-primary`; hover gelap 8%; focus ring 3 px `--focus` offset 2 |
| Tombol sekunder | Border 1.5 px `--border`; bg transparan; hover `--surface-alt` |
| Input | Tinggi 44 px; border 1.5 px `--border`; radius 8; label terlihat di atas; error teks + ikon; `aria-describedby` |
| Kartu | bg `--surface`; border 1 px `--border-subtle`; radius 12; shadow-sm; hover shadow-md (hanya jika dapat diklik) |
| Badge | Radius pill; padding 4×10; teks 12/600; varian: normal (navy 10%), penting (gold 15%), mendesak (merah 12%), sukses, netral |
| Navbar | Tinggi 56 px mobile / 72 px desktop; sticky; bg surface 95% + blur (fallback solid); border-bottom |
| Drawer | Full-height; fokus terperangkap; `Esc` menutup; overlay 50% |
| Bottom-nav | 5 item; tinggi 56 px + safe-area; ikon 24; label 11; hanya mobile |
| Tabel | Header sticky; scroll horizontal; zebra; kolom aksi kanan |
| Modal | `<dialog>`; maks 560 px; padding 24; fokus awal ke judul/tombol tutup |
| Toast | Pojok bawah; 4 detik; `role="status"`; maks 2 baris |
| Galeri | Grid 2 kolom mobile / 4 desktop; aspect-ratio 1:1; lazy; lightbox dengan caption |
| Peta | Placeholder statis + tombol "Buka peta"; iframe hanya setelah klik |
| Footer | 4 kolom desktop / akordeon mobile; logo, alamat, tautan, disclaimer, sosial |

**State wajib:** hover, focus-visible, active, disabled, loading (spinner + teks), error, empty, skeleton.

### D.4 Motif Dayak

| Motif | Pemakaian | Opasitas | Larangan |
|---|---|---|---|
| Batang Garing | Hero, divider footer | 6–10% light; 8–14% dark | Jangan di belakang teks panjang |
| Burung Enggang | Aksen sudut, ikon OSIS | 8–12%; 10–16% dark | Jangan dipotong sembarangan |
| Ukiran garis | Border seksi, pola latar | 10–15% | Jangan menutupi konten |

- SVG inline ≤8 KB, `aria-hidden="true"`, `pointer-events:none`.
- Tidak mengubah warna sakral; gunakan monokrom navy/cyan.
- Kredit & penjelasan singkat di `/tentang-situs` dan `/kredit`.

### D.5 Aset & struktur file

```
public/assets/
├── css/app.css              (≤40 KB gzip)
├── js/app.js                (publik ≤20 KB gzip, defer)
├── js/admin.js              (hanya /admin, ≤60 KB gzip)
├── fonts/plus-jakarta-sans.woff2 (≤60 KB, subset latin)
├── img/logo-192.png, logo-512.png, og-default.jpg
└── motif/batang-garing.svg, enggang.svg, ukir.svg
```

---

## Lampiran E — Konten Dummy

> **Peringatan:** seluruh isi di bawah adalah **data contoh untuk pengembangan lokal (seed)**, bukan fakta sekolah. Di produksi, aturan 17.4 berlaku: semua jenis konten harus data terverifikasi; **satu-satunya pengecualian** adalah daftar ekstrakurikuler (E.1) yang boleh tayang berlabel `[contoh]` sampai data asli tersedia. Angka (jumlah ruang, kapasitas, target program), nama lomba, dan judul berita pada lampiran ini karangan dan **tidak boleh** tayang sebagai fakta. Jangan menayangkan nama siswa/guru fiktif.

### E.1 Ekstrakurikuler (10)

| Nama | Kategori | Jadwal (contoh) | Pembina (contoh) |
|---|---|---|---|
| Pramuka | Kepemimpinan | Jumat 14.00–16.00 | [Nama Pembina] |
| PMR | Sosial | Sabtu 08.00–10.00 | [Nama Pembina] |
| Paskibra | Kepemimpinan | Senin 15.00–17.00 | [Nama Pembina] |
| Rohis | Keagamaan | Kamis 14.00–15.30 | [Nama Pembina] |
| Futsal | Olahraga | Rabu 15.30–17.00 | [Nama Pembina] |
| Bola Voli | Olahraga | Selasa 15.30–17.00 | [Nama Pembina] |
| Bulu Tangkis | Olahraga | Sabtu 09.00–11.00 | [Nama Pembina] |
| Seni Tari Dayak | Seni | Jumat 15.00–17.00 | [Nama Pembina] |
| Paduan Suara | Seni | Kamis 15.00–16.30 | [Nama Pembina] |
| KIR (Karya Ilmiah Remaja) | Akademik | Rabu 14.00–16.00 | [Nama Pembina] |

### E.2 Guru & tendik (struktur contoh)

| Jabatan | Nama (contoh) |
|---|---|
| Kepala Sekolah | [Nama Kepala Sekolah] |
| Wakil Kepala Bidang Kurikulum | [Nama] |
| Wakil Kepala Bidang Kesiswaan | [Nama] |
| Guru Matematika | [Nama] |
| Guru Bahasa Indonesia | [Nama] |
| Guru Bahasa Inggris | [Nama] |
| Guru IPA | [Nama] |
| Guru IPS | [Nama] |
| Guru PJOK | [Nama] |
| Operator Sekolah | [Nama] |

> Tampilkan hanya nama + jabatan/mapel. Tanpa NIP, NUPTK, nomor HP, atau foto tanpa izin.

### E.3 Prestasi (6)

| Judul | Tingkat | Tahun | Peserta (mode inisial) |
|---|---|---|---|
| Juara 2 Lomba Cerdas Cermat | Kabupaten | 2026 | A. P., kelas XI |
| Juara 1 Futsal Pelajar | Kecamatan | 2026 | Tim Putra |
| Juara 3 Olimpiade Matematika | Kabupaten | 2025 | R. S., kelas XII |
| Juara 1 Tari Tradisional | Provinsi | 2025 | Sanggar Seni |
| Juara 2 Pidato Bahasa Inggris | Kabupaten | 2025 | M. F., kelas XI |
| Juara 1 Pramuka Penggalang | Kecamatan | 2024 | Regu Putra |

### E.4 Program kerja OSIS (contoh)

| Bidang | Program | Status | Target |
|---|---|---|---|
| Keagamaan | Pesantren Kilat Ramadan | Rencana | 80 siswa |
| Olahraga | Turnamen Antar Kelas | Berjalan | 12 tim |
| Seni | Pentas Seni Akhir Tahun | Rencana | 300 penonton |
| Pendidikan | Bimbingan Belajar Peer-to-Peer | Berjalan | 40 siswa |
| Sosial | Bakti Sosial Desa Hanua | Selesai | 50 paket |
| Humas | Kelas Media & Jurnalistik | Rencana | 20 peserta |

### E.5 Berita & pengumuman (judul contoh)

**Berita**
1. "Peringatan HUT RI ke-81 di SMAN 2 Banama Tingang Berlangsung Khidmat"
2. "OSIS Gelar Turnamen Futsal Antar Kelas"
3. "Siswa SMAN 2 Banama Tingang Raih Juara 2 Cerdas Cermat Kabupaten"
4. "Program Peer-to-Peer Bantu Siswa Kelas XII Hadapi Ujian"
5. "Kegiatan Pramuka Latih Kemandirian di Alam Terbuka"
6. "Workshop Jurnalistik untuk Pengurus OSIS"

**Pengumuman**
1. "Jadwal Ujian Tengah Semester Ganjil 2026/2027" — Mendesak, pinned
2. "Pendaftaran Ekstrakurikuler Dibuka" — Penting
3. "Perubahan Jam Belajar Selama Ramadan" — Normal
4. "Libur Hari Besar Nasional" — Normal

**Agenda**
1. Upacara Bendera — Senin, 07.00, Lapangan Sekolah
2. Turnamen Futsal Antar Kelas — 25–28 Nov, Lapangan
3. Pentas Seni Akhir Tahun — 12 Des, Aula
4. Bakti Sosial Desa Hanua — 20 Des, Desa Hanua

### E.6 Fasilitas (6)

| Nama | Kategori | Deskripsi singkat |
|---|---|---|
| Ruang Kelas | Ruang Belajar | 9 ruang, kapasitas ±25 siswa |
| Laboratorium IPA | Laboratorium | Peralatan dasar fisika, kimia, biologi |
| Perpustakaan | Pendukung | Buku pelajaran & fiksi, area baca |
| Mushola | Ibadah | Kapasitas ±50 orang |
| Lapangan Serbaguna | Olahraga | Futsal, voli, upacara |
| Ruang Guru | Pendukung | Ruang kerja & rapat guru |

### E.7 FAQ (untuk halaman kontak/PPDB)

1. **Apakah situs ini resmi?** Bukan. Dikelola siswa; informasi resmi tetap melalui sekolah.
2. **Bagaimana cara mendaftar?** Ikuti SPMB resmi; tautan disediakan di halaman Akademik.
3. **Apakah ada biaya?** Tidak ada biaya untuk mengakses situs.
4. **Bagaimana melaporkan kesalahan informasi?** Gunakan form kontak atau "Laporkan konten".
5. **Apakah data siswa ditampilkan?** Tidak; hanya informasi publik dan nama dengan izin.

---

## Lampiran F — SEO, Meta & JSON-LD

### F.1 Pola judul & deskripsi

| Halaman | Title | Description |
|---|---|---|
| Home | `SMAN 2 Banama Tingang — Portal Informasi Sekolah & OSIS` | `Portal informasi SMA Negeri 2 Banama Tingang: berita, pengumuman, agenda, prestasi, ekstrakurikuler, dan kegiatan OSIS.` |
| Profil | `Profil Sekolah — SMAN 2 Banama Tingang` | `Sejarah, visi misi, struktur organisasi, dan sambutan kepala SMA Negeri 2 Banama Tingang, Pulang Pisau.` |
| Berita detail | `{Judul} — SMAN 2 Banama Tingang` | `{Ringkasan 140–155 karakter}` |
| Pengumuman | `{Judul} — Pengumuman SMAN 2 Banama Tingang` | `{Ringkasan}` |
| OSIS | `OSIS SMAN 2 Banama Tingang — Periode {tahun}` | `Struktur pengurus, program kerja, dan kegiatan OSIS SMAN 2 Banama Tingang.` |
| Ekskul | `{Nama} — Ekstrakurikuler SMAN 2 Banama Tingang` | `{Deskripsi singkat}` |
| Prestasi | `Prestasi Siswa — SMAN 2 Banama Tingang` | `Daftar prestasi siswa SMAN 2 Banama Tingang di tingkat kecamatan hingga nasional.` |
| Kontak | `Kontak & Lokasi — SMAN 2 Banama Tingang` | `Alamat, peta, dan kanal komunikasi SMA Negeri 2 Banama Tingang, Desa Hanua, Pulang Pisau.` |

**Aturan:** title ≤60 karakter (ideal), description 140–155, satu H1 per halaman, slug pendek, tanpa tanggal di URL.

### F.2 Canonical, hreflang, Open Graph

```html
<link rel="canonical" href="https://sman2bt.page.gd/berita/contoh">
<link rel="alternate" hreflang="id" href="https://sman2bt.page.gd/berita/contoh">
<link rel="alternate" hreflang="en" href="https://sman2bt.page.gd/en/berita/contoh">
<link rel="alternate" hreflang="x-default" href="https://sman2bt.page.gd/berita/contoh">

<meta property="og:type" content="article">
<meta property="og:title" content="Judul — SMAN 2 Banama Tingang">
<meta property="og:description" content="Ringkasan...">
<meta property="og:image" content="https://sman2bt.page.gd/assets/img/og-default.jpg">
<meta property="og:url" content="https://sman2bt.page.gd/berita/contoh">
<meta property="og:site_name" content="SMAN 2 Banama Tingang">
<meta name="twitter:card" content="summary_large_image">
```

> Catatan: WAF InfinityFree dapat memblokir bot pratinjau WhatsApp/Facebook, sehingga OG **tidak dijamin** tampil di aplikasi tersebut. OG tetap dipasang untuk Google & crawler yang diizinkan.

### F.3 JSON-LD `School`

> **Catatan v1.1:** properti `postalCode` sengaja **dihapus** sampai kode pos terverifikasi (OQ-03). Jangan menayangkan angka tebakan di data terstruktur.

```json
{
  "@context": "https://schema.org",
  "@type": "School",
  "name": "SMA Negeri 2 Banama Tingang",
  "alternateName": "SMAN 2 Banama Tingang",
  "url": "https://sman2bt.page.gd/",
  "logo": "https://sman2bt.page.gd/assets/img/logo-512.png",
  "image": "https://sman2bt.page.gd/assets/img/og-default.jpg",
  "description": "SMA Negeri 2 Banama Tingang, Kabupaten Pulang Pisau, Kalimantan Tengah.",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Jl. Lintas Trans Kalimantan, Desa Hanua",
    "addressLocality": "Hanua",
    "addressRegion": "Kalimantan Tengah",
    "addressCountry": "ID"
  },
  "identifier": {
    "@type": "PropertyValue",
    "propertyID": "NPSN",
    "value": "30205112"
  },
  "sameAs": [
    "https://www.instagram.com/sman2_banama_tingang/",
    "https://www.instagram.com/osis_smada_banting/"
  ],
  "additionalProperty": [
    { "@type": "PropertyValue", "name": "Akreditasi", "value": "B" },
    { "@type": "PropertyValue", "name": "Jumlah Siswa", "value": "206" }
  ]
}
```

### F.4 JSON-LD `NewsArticle`

```json
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "Judul berita",
  "description": "Ringkasan berita",
  "image": ["https://sman2bt.page.gd/uploads/2026/11/foto.webp"],
  "datePublished": "2026-11-22T08:00:00+07:00",
  "dateModified": "2026-11-22T08:00:00+07:00",
  "author": { "@type": "Person", "name": "Nama Penulis" },
  "publisher": {
    "@type": "Organization",
    "name": "SMAN 2 Banama Tingang",
    "logo": { "@type": "ImageObject", "url": "https://sman2bt.page.gd/assets/img/logo-512.png" }
  },
  "mainEntityOfPage": "https://sman2bt.page.gd/berita/judul",
  "inLanguage": "id-ID"
}
```

### F.5 JSON-LD `Event`

```json
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "Turnamen Futsal Antar Kelas",
  "startDate": "2026-11-25T08:00:00+07:00",
  "endDate": "2026-11-28T16:00:00+07:00",
  "eventAttendanceMode": "https://schema.org/OfflineEventAttendanceMode",
  "eventStatus": "https://schema.org/EventScheduled",
  "location": {
    "@type": "Place",
    "name": "Lapangan SMAN 2 Banama Tingang",
    "address": { "@type": "PostalAddress", "addressLocality": "Hanua", "addressRegion": "Kalimantan Tengah", "addressCountry": "ID" }
  },
  "organizer": { "@type": "Organization", "name": "OSIS SMAN 2 Banama Tingang" }
}
```

### F.6 `sitemap.xml` & `robots.txt`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://sman2bt.page.gd/</loc><lastmod>2026-11-22</lastmod><priority>1.0</priority></url>
  <url><loc>https://sman2bt.page.gd/berita</loc><lastmod>2026-11-22</lastmod><priority>0.8</priority></url>
  <!-- URL publik terbit saja; tanpa /admin, /pencarian, /en jika belum diterjemahkan -->
</urlset>
```

```txt
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /pencarian
Disallow: /config/
Disallow: /storage/
Sitemap: https://sman2bt.page.gd/sitemap.xml
```

> `robots.txt` **bukan** pengaman; folder sensitif tetap diblokir `.htaccess`.

### F.7 Checklist SEO

- [ ] Semua halaman publik punya title & description unik.
- [ ] Canonical self-referencing; non-`www`.
- [ ] Satu H1; heading berurutan.
- [ ] URL deskriptif, tanpa ID/tanggal.
- [ ] Sitemap di-rebuild saat publish (lazy, tanpa cron).
- [ ] `robots.txt` benar; admin & pencarian `noindex`.
- [ ] JSON-LD valid (Rich Results Test).
- [ ] Gambar punya alt & ukuran eksplisit.
- [ ] 404 mengembalikan status 404, bukan 200.
- [ ] Redirect 301 saat slug berubah.
- [ ] `hreflang` resiprokal hanya untuk halaman yang diterjemahkan.
- [ ] Kecepatan: LCP ≤2,5 s, CLS ≤0,1.

---

## Lampiran G — Backlog MoSCoW

| Modul/Fitur | Must | Should | Could | Won't |
|---|:--:|:--:|:--:|:--:|
| Beranda | Hero, pengumuman, berita, shortcut | Agenda, statistik, sorotan OSIS | Slider | Auto-carousel berat |
| Profil | Sejarah, visi-misi, struktur, sambutan | Guru & tendik, tanggal update | Peta situs | Data internal |
| Akademik | Kurikulum | Kalender + PDF | Filter semester | Jadwal per kelas |
| OSIS | Struktur, program, berita, periode | Arsip, bergabung | Statistik program | E-voting |
| Aspirasi | Form + moderasi (F2) | Tiket status, tanggapan | Publikasi tersunting | Aspirasi publik bebas; captcha pihak ketiga |
| Ekskul | Daftar + detail | Filter kategori | Jumlah di beranda | Pendaftaran online |
| Prestasi | Daftar + filter | Inisial/full, pencarian | Sorotan beranda | Database lomba eksternal |
| Berita | CRUD, kategori, thumbnail, detail | Tag, terkait, jadwal | Views | Komentar |
| Pengumuman | Pin, prioritas, masa berlaku | Lampiran, sisa waktu | Notifikasi | Push |
| Agenda | Daftar + detail | Tab lampau, .ics | Kalender bulanan | Sinkronisasi Google |
| Fasilitas | Daftar + foto | Kategori, detail | Galeri 6 foto | Denah keamanan |
| Galeri | Album + grid (F2) | Lightbox, video facade | Cover otomatis | Hosting video |
| Unduhan | Daftar + validasi (F2) | Kategori, ukuran | Hit unduhan | Dokumen internal |
| Kontak | Alamat, Maps, form DB | WhatsApp, jam layanan | Tiket | Email keluar |
| Pencarian | Global, min 3 char | Filter tipe | Saran kata kunci | Search engine eksternal |
| i18n | Kamus UI | Konten EN, hreflang | Deteksi bahasa | Terjemahan penuh semua konten |
| Tema | Toggle + no-FOUC | Ikut sistem | Jadwal otomatis | Tema kustom pengguna |
| Admin | Auth, CRUD, review, peran | Log, statistik, notifikasi | 2FA | Multi-tenant |
| Media | Upload + kompresi + alt | Varian, usage | Kuota | Editor gambar online |
| Backup | Dump SQL streaming + unggahan via FTP/ZIP per bagian | Verifikasi ringkasan | Restore via UI | Backup otomatis; ZIP seluruh unggahan sekali jalan |
| Mode maintenance | Saklar ON/OFF, 503 + Retry-After, hanya Admin/Super Admin lolos, tahan DB mati, kunci darurat berkas | Pesan dapat diubah, banner admin, lencana dashboard | Tautan pratinjau tamu sekali-pakai (F2) | Hitung mundur otomatis; pengecualian per-IP |
| SEO | Meta, sitemap, canonical | JSON-LD, OG | AMP | — |
| PWA | — | — | — | **Tidak layak di free tier** |

**Prioritas eksekusi:** Must F0–F1 (paket 1A–1E) → Should yang masih muat di F1 (urutan pemangkasan di 5.4) → semua yang berlabel F2 → Could/F3. Fitur "Won't" tidak dikerjakan tanpa perubahan PRD.

**Tambahan v1.1:** editor WYSIWYG = Won't (diganti Markdown terbatas, D9); AVIF = Won't; captcha pihak ketiga = Won't; ZIP seluruh unggahan dalam satu proses = Won't (D11).

---

## Lampiran H — Risk Register (rinci)

### H.1 Matriks 5×5

| Peluang \ Dampak | 1 Rendah | 2 | 3 Sedang | 4 | 5 Tinggi |
|---|---|---|---|---|---|
| **5 Hampir pasti** (peluang "Tinggi" di 16.2) | R17 | | R5, R8 | | R12, R22 |
| **4 Sering** | | | | | |
| **3 Mungkin** (peluang "Sedang") | R13 | | R10, R19 | | R1, R4, R6, R9, R18, R20, R23 |
| **2 Jarang** (peluang "Rendah") | | | R7, R11, R15, R16 | | R2, R3, R14, R21 |
| **1 Sangat jarang** | | | | | |

> Pemetaan dari Bab 16.2: peluang Tinggi/Sedang/Rendah → baris 5/3/2; dampak Rendah/Sedang/Tinggi → kolom 1/3/5. Baris 4 dan 1 sengaja kosong (skala 5×5 dipakai bila ada penilaian lebih halus). Bila Bab 16.2 berubah, matriks ini ikut diperbarui.

### H.2 Rencana respons

| ID | Respons | PIC | Indikator awal | Rencana kontingensi |
|---|---|---|---|---|
| R1 | Mitigasi | Super Admin | Hits >70% 3 hari | Aktifkan cache agresif; nonaktifkan galeri; pindah hosting |
| R2 | Mitigasi | Super Admin | Backup >7 hari | Backup darurat; uji restore |
| R3 | Mitigasi | Super Admin | Login gagal berulang | Kunci akun; rotasi password; audit log |
| R4 | Hindari | Reviewer | Temuan audit | Takedown; koreksi; permintaan maaf |
| R5 | Mitigasi | Pemilik konten | 30 hari tanpa post | Jadwal editorial; arsip |
| R6 | Mitigasi | Super Admin | Surat/permintaan | Nonaktifkan konten dalam 7 hari; mediasi |
| R7 | Mitigasi | Super Admin | Notifikasi hosting | Restore dari backup; domain cadangan |
| R8 | Kendalikan | Pemilik | Permintaan baru | Evaluasi MoSCoW; tolak dengan alasan |
| R9 | Mitigasi | Developer | LCP >3 s | Optimasi aset; hapus fitur berat |
| R10 | Mitigasi | Reviewer | Koreksi publik | Perbaiki + catatan koreksi |
| R11 | Mitigasi | Pemilik | Masukan budaya | Konsultasi; kurangi/hentikan motif |
| R12 | Mitigasi | Pemilik | Mendekati kelulusan | Rekrut penerus; dokumentasi; read-only |
| R13 | Mitigasi | Admin | Lonjakan spam | Perketat rate limit dan pertanyaan kontekstual; evaluasi captcha hanya di F3 bila tak terkendali |
| R14 | Mitigasi | Pemilik | Gagal login | Pemulihan via email cadangan; kontak hosting |
| R15 | Terima | Developer | Error versi | Uji PHP; hindari ekstensi eksotis |
| R16 | Mitigasi | Super Admin | Peringatan browser | Ajukan review; pindah domain |
| R17 | Terima | Pemilik | Uji berbagi | Dokumentasikan; domain sendiri |
| R18 | Mitigasi | Super Admin + Pembina | Keluhan kebocoran | Kode etik pengelola; audit log pembukaan aspirasi; batasi akses DB |
| R19 | Mitigasi | Developer | Laporan "konten lama masih tampil" | Periksa kebijakan 14.3.1; kosongkan cache; perpendek TTL |
| R20 | Mitigasi | Super Admin | Backup gagal/terpotong | Ekspor via phpMyAdmin; unggahan via FTP; uji restore ulang |
| R21 | Mitigasi | Developer | Uji akses langsung berhasil | Hentikan rilis; terapkan baris "`Require all denied` tidak berfungsi" (14.8) atau pindah hosting |
| R22 | Kendalikan | Pemilik | Satu paket kerja macet berulang | Terapkan urutan pemangkasan lingkup (5.4); tahan paket berikutnya |
| R23 | Mitigasi | Super Admin | Maintenance ON >24 jam tanpa alasan | Nonaktifkan saklar; bila terkunci, hapus `config/maintenance.lock` via FTP; kontak Super Admin kedua |

### H.3 Monitoring rutin

| Metrik | Ambang | Frekuensi | Tindakan |
|---|---|---|---|
| Hits harian | >35.000 | Harian | Kurangi aset/cache |
| Inode | >41.500 | Mingguan | Hapus varian/temp |
| Disk | >3,5 GB | Mingguan | Arsipkan media lama |
| Error 5xx | >5/hari | Harian | Cek log aplikasi |
| Backup terakhir | >7 hari | Mingguan | Backup sekarang |
| Mode maintenance ON | >24 jam | Harian | Konfirmasi alasan; nonaktifkan bila pekerjaan selesai |
| Konten baru | 0 dalam 30 hari | Bulanan | Hubungi pemilik konten |
| Aspirasi terbuka | >14 hari | Mingguan | Eskalasi ke pembina |
| Akses admin | Akun tidak dikenal | Bulanan | Nonaktifkan |

---

## Lampiran I — Prompt untuk AI Coding Agent

> Salin prompt ini ke coding agent (Claude Code, Cursor, OpenCode, dll.) setelah PRD disetujui. Ganti bagian `[...]` sesuai kebutuhan.

```text
KONTEKS
Bangun "Portal SMAN 2 Banama Tingang": situs publik + CMS admin + sub-portal OSIS.
Ini proyek pribadi seorang siswa, BUKAN situs resmi sekolah. Konten hanya data publik.
Stack: PHP 8.4 native + MySQL/MariaDB, tanpa framework, tanpa Composer, tanpa Node build.
Hosting: InfinityFree (shared): 50.000 hits/hari, 59.400 inode, 5 GB, file PHP/HTML/JS maks 1 MB,
tanpa SSH/cron/Redis/Git/email keluar, webroot dipaku di htdocs, opcache agresif.
Target: HP low-end, 3G, ≤12 request/halaman (batas keras 25), total ≤400 KB (batas keras 500 KB), LCP ≤2,5 s, WCAG 2.2 AA.

DELIVERABLE
1. Struktur folder: htdocs/{public,app,config,storage,database}, front controller + router.
2. Skema DB sesuai PRD Lampiran C (migrasi SQL bernomor).
3. Halaman publik (F1): /, /profil/*, /akademik/*, /kesiswaan, /osis/*, /ekstrakurikuler/*,
   /prestasi, /berita/*, /pengumuman/*, /agenda/*, /fasilitas, /kontak, /tentang-situs, /kredit,
   /privasi, /pencarian. (Aspirasi, galeri, unduhan = F2: jangan dibuat dulu.)
4. Admin (F1): /admin/login, dashboard, CRUD berita/pengumuman/agenda/halaman/ekskul/prestasi/fasilitas,
   media library, alur review, pengguna & peran, pengaturan, MODE MAINTENANCE, log, backup, pesan kontak,
   redirect, notifikasi.
5. Sistem: kamus bahasa (lang/id.php dulu; en.php menyusul di F2), dark mode, SEO (meta, canonical,
   sitemap, robots, JSON-LD), pencarian, 404, redirect 301.
6. Kerjakan HANYA fase yang diminta (lihat URUTAN KERJA). Fitur berlabel F2/F3 di PRD jangan dibuat dulu.

ATURAN WAJIB
- PDO prepared statements; satu koneksi per request; tidak ada query di dalam loop.
- Escape semua output dengan helper e(); sanitasi HTML dengan allowlist (tanpa script/style/on*).
- CSRF token di semua form mutasi; session regenerate saat login; cookie HttpOnly/Secure/SameSite=Lax.
- password_hash() + password_verify(); lockout 5 percobaan/15 menit; log login.
- Upload: whitelist ekstensi + finfo MIME + getimagesize(); nama acak; folder uploads non-eksekusi;
  kompresi client-side (Canvas → WebP, fallback JPEG bila WebP tak didukung; ≤300 KB, maks 1600 px); SVG ditolak; hanya dua varian (thumb 400 px, large 1600 px) via GD.
- Tanpa cron: lazy job hanya untuk pemeliharaan (bersih-bersih log/sesi, nulkan ip_hash lama, sitemap), dijalankan di akhir request admin atau dengan probabilitas 1/50 di request publik (flock, <5 detik); saat maintenance ON hanya di request admin. Visibilitas konten TIDAK memakai job.
- Sesi PHP berbasis berkas di storage/sessions/ (tanpa tabel sesi); form publik memakai token HMAC tanpa cookie.
- Tanpa email: reset password manual oleh admin; form kontak disimpan ke DB; notifikasi in-app.
- Cache HTML file-based di storage/cache, TTL 300–600 s; invalidasi saat publish; versi aset ?v=hash.
- Satu file CSS + satu file JS; SVG sprite inline; satu font woff2 subset; gambar lazy + width/height.
- Tanpa jQuery/Bootstrap/library besar. JS vanilla ES2020, progressive enhancement.
- Jangan pernah menampilkan NISN, NIK, nilai, alamat rumah, nomor HP siswa/guru, atau dokumen internal.
- Semua teks UI dalam kamus lang/id.php (en.php di F2); fallback Indonesia dengan label.
- Editor konten = Markdown terbatas (parser tunggal di-vendor, mode aman) + sanitasi allowlist; tanpa WYSIWYG.
- Tidak ada persetujuan sendiri: penulis tidak boleh approve/publish kontennya sendiri (kecuali jalur cepat pengumuman Admin).
- Cache HTML: ikuti PRD 14.3.1 (halaman berformulir, admin, pencarian, dan sesi admin TIDAK di-cache).
- Visibilitas konten via predikat query (status + tanggal UTC), bukan lazy job. Koneksi PDO: SET time_zone='+00:00'.
- MODE MAINTENANCE (PRD 8.3.14): cek PALING AWAL di front controller (sebelum router/cache/lazy job). Urutan: config/maintenance.lock → storage/state/maintenance.json (tanpa DB) → peran dari sesi. Super Admin & Admin lolos (+ banner); semua lainnya 503 + Retry-After + noindex + no-store, halaman statis storage/maintenance.html. Whitelist hanya /admin/login, logout, /assets/*. DB mati = tampilkan maintenance 503, bukan error mentah. POST non-admin ditolak tanpa menulis DB.
- .htaccess `Require all denied` di SETIAP direktori sensitif (app, config, storage, database) dan diuji dari browser.
- Backup: dump SQL dialirkan per potongan; tidak ada file backup tertinggal di server; unggahan lewat FTP/ZIP per bagian.
- Anti-spam: honeypot + time-trap + pertanyaan kontekstual; tanpa captcha/skrip pihak ketiga; tanpa request ke ytimg/YouTube sebelum klik facade.
- Tulis kode sederhana, terbaca, berkomentar seperlunya; hindari abstraksi berlebihan.

DESAIN
Gunakan token PRD Lampiran D: navy #103E46, cyan #45C1D3 (dekoratif), emas #EB8B10 (dekoratif),
krem #FBE4C1, teal #1EA08D, maroon #741F19. Nilai TEKS, LATAR, dan dark mode memakai token
semantik Lampiran D.1 (mis. bg #FDF8F0, text #0F2E36; dark bg #06161A) — bukan warna logo mentah.
Font Plus Jakarta Sans (self-host). Radius 8/12, spacing 4px, container 1200/artikel 720.
Motif Dayak halus (opasitas 6–14%, aria-hidden). Fokus 3px, target sentuh 44px, skip link.

URUTAN KERJA
F0 fondasi → F1/1A konten inti & review → 1B halaman publik → 1C OSIS inti → 1D kualitas → 1E rilis MVP. Jangan mulai paket berikutnya sebelum gerbang paket sebelumnya (PRD Bab 17.1) lulus. Fitur berlabel F2/F3 TIDAK dikerjakan sebelum MVP dirilis.
Untuk setiap fitur: tulis acceptance criteria singkat, implementasi, uji manual, catat di CHANGELOG.

JANGAN
- Jangan membuat klaim resmi, data dummy tanpa label, atau mengarang nama guru/siswa.
- Jangan menambah fitur di luar PRD tanpa persetujuan.
- Jangan menyimpan kredensial di file publik atau JS.
- Jangan mengandalkan cron, email, PWA, atau REST API (diblokir hosting).
- Jangan menaruh backup besar di folder publik.

SERAHKAN
Kode + SQL migrasi + README + docs/{setup,admin-guide,backup-restore,hosting-notes}.md +
CHANGELOG + checklist rilis terisi. Jelaskan cara menjalankan lokal dan cara deploy via FTP.
```

---

## Lampiran J — Checklist Rilis

### J.1 Konten

- [ ] 12 halaman publik inti live tanpa error.
- [ ] 6 berita, 4 pengumuman, 4 agenda terbit.
- [ ] Profil, visi-misi, struktur, sambutan terisi & terverifikasi.
- [ ] Guru & tendik: nama + jabatan, tanpa kontak pribadi.
- [ ] Ekskul: data asli atau dummy berlabel `[contoh]`.
- [ ] Prestasi memakai inisial (default).
- [ ] OSIS: periode 2026/2027, struktur, 5 program kerja.
- [ ] Tidak ada teks template/dummy tanpa label.
- [ ] Semua gambar punya alt & kredit.
- [ ] Tanggal "terakhir diperbarui" benar.

### J.2 Teknis

- [ ] Semua URL sitemap → 200.
- [ ] Tidak ada tautan mati (cek internal & eksternal).
- [ ] 404 & 500 tampil benar.
- [ ] Redirect 301 slug lama berfungsi.
- [ ] Pencarian mengembalikan hasil relevan.
- [ ] Toggle tema bekerja dan preferensi tersimpan (toggle bahasa EN: F2).
- [ ] Form kontak tersimpan di DB (aspirasi: F2).
- [ ] Upload gambar terkompresi ≤300 KB; thumbnail dibuat.
- [ ] Dump DB (stream) dapat diunduh; ZIP unggahan per bagian/FTP dapat dibuka; tidak ada berkas backup tersisa di server.
- [ ] Restore di lokal berhasil (DB + unggahan).
- [ ] Halaman berformulir, admin, dan pencarian terbukti tidak di-cache (TC-12c, TC-12d).
- [ ] Visibilitas konten benar tanpa job: pengumuman kedaluwarsa & berita terjadwal tampil/hilang tepat waktu.
- [ ] Log aktivitas mencatat aksi kunci.
- [ ] Notifikasi in-app muncul.

### J.3 Keamanan

- [ ] Tidak ada kredensial di repo/publik.
- [ ] `app/`, `config/`, `storage/`, `database/` diblokir **per direktori** (uji via browser, termasuk `storage/cache/*.html`).
- [ ] Penulis tidak dapat menyetujui kontennya sendiri (TC-12a); jalur cepat pengumuman tercatat.
- [ ] CSP tanpa `unsafe-inline` pada `script-src`; hash skrip tema sesuai; tidak ada request ke domain pihak ketiga pada halaman publik.
- [ ] `config/maintenance.lock`, `storage/state/maintenance.json`, dan `storage/sessions/` tidak dapat diunduh langsung dari browser.
- [ ] Upload PHP ditolak (uji polyglot).
- [ ] XSS di semua field teks gagal.
- [ ] SQL injection pada parameter gagal.
- [ ] CSRF token valid & wajib.
- [ ] Cookie `HttpOnly`, `Secure`, `SameSite=Lax`.
- [ ] Lockout login bekerja.
- [ ] Security header terpasang (CSP, X-Frame-Options, Referrer-Policy, HSTS).
- [ ] `display_errors=Off`; error tercatat di log aplikasi.
- [ ] Akun default diganti; tidak ada akun uji aktif.
- [ ] Hak akses per peran diuji (403 untuk yang tidak berwenang).

### J.4 Aksesibilitas

- [ ] Skip link berfungsi.
- [ ] Navigasi keyboard penuh; focus terlihat.
- [ ] Kontras teks ≥4,5:1 (light & dark).
- [ ] Satu H1 per halaman; heading berurutan.
- [ ] Semua gambar punya alt bermakna.
- [ ] Form punya label & pesan error.
- [ ] Target sentuh ≥44 px.
- [ ] Reflow 320 px tanpa scroll horizontal.
- [ ] Zoom 200% tetap terbaca.
- [ ] `prefers-reduced-motion` dihormati.
- [ ] axe: 0 pelanggaran kritis.

### J.5 Performa & SEO

- [ ] Lighthouse mobile Performance ≥90, Accessibility ≥95.
- [ ] LCP ≤2,5 s (3G), CLS ≤0,1, INP ≤200 ms.
- [ ] Request ≤12/halaman; total ≤400 KB (batas keras 25 request / 500 KB).
- [ ] CSS ≤40 KB, JS ≤60 KB, font ≤60 KB.
- [ ] Gambar WebP + lazy + dimensi eksplisit.
- [ ] Title & description unik.
- [ ] Canonical non-`www`.
- [ ] JSON-LD valid.
- [ ] `robots.txt` & `sitemap.xml` benar.
- [ ] Admin & pencarian `noindex`.

### J.6 Legal & operasional

- [ ] Disclaimer "bukan situs resmi" terlihat.
- [ ] Kebijakan privasi & hak cipta tersedia.
- [ ] Tidak ada data pribadi sensitif (audit manual).
- [ ] Izin foto/logo terdokumentasi.
- [ ] Minimal 2 Super Admin aktif.
- [ ] **Mode maintenance teruji penuh:** TC-M01 s.d. TC-M12 lulus; kunci darurat `config/maintenance.lock` dicoba dan prosedurnya tertulis di `docs/maintenance.md`; mode **OFF** saat peluncuran.
- [ ] Kode etik pengelola teknis (akses aspirasi/pesan) disetujui pembina (relevan penuh di F2).
- [ ] Prosedur backup & restore tertulis.
- [ ] Kontak pengelola aktif.
- [ ] Dokumentasi serah terima lengkap.
- [ ] Rencana sunset/handover disepakati.
- [ ] UAT disetujui OSIS & pembina.

---

## Lampiran K — Referensi & Glosarium

### K.1 Referensi utama

| Sumber | Kegunaan |
|---|---|
| InfinityFree Forum — [What does the hits limit mean](https://forum.infinityfree.com/t/what-does-the-hits-limit-mean/49330) | Definisi hit & batas 50.000/hari |
| InfinityFree — [File size and upload limits](https://forum.infinityfree.com/t/file-size-and-upload-limits/49308) | 1 MB PHP/HTML/JS, 10 MB file lain |
| InfinityFree — [What can I do with my account](https://forum.infinityfree.com/t/what-can-i-do-with-my-hosting-account/49316) | Fitur & larangan |
| InfinityFree — [Which PHP version](https://forum.infinityfree.com/t/which-php-version-does-my-website-use/122048) | PHP 8.4 |
| InfinityFree — [Email](https://forum.infinityfree.com/t/emails-from-my-website-arent-working/49242) | Keterbatasan email |
| InfinityFree — [Browser Security System](https://forum.infinityfree.com/t/browser-security-system-features-and-limitations/49353) | WAF & fitur yang diblokir |
| InfinityFree — [SSL free subdomain](https://forum.infinityfree.com/t/why-ssl-doesnt-work-on-www-subdomains-and-other-free-subdomain-ssl-issues/116209) | SSL & `www` |
| InfinityFree — [MySQL limitations](https://forum.infinityfree.com/t/complete-list-of-all-mysql-limitations/17174) | Tanpa view/trigger/SP |
| WCAG 2.2 — <https://www.w3.org/TR/WCAG22/> | Standar aksesibilitas |
| UU 27/2022 (PDP) — <https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022> | Privasi data (cocokkan nomor pasal dengan naskah resmi) |
| Schema.org School — <https://schema.org/School> | JSON-LD |
| web.dev — Core Web Vitals — <https://web.dev/vitals/> | LCP/CLS/INP |
| SMKN 2 Banama Tingang — <https://smkn2banting.sch.id> | Benchmark lokal |

### K.2 Glosarium

| Istilah | Arti |
|---|---|
| **PRD** | Product Requirements Document — dokumen kebutuhan produk |
| **CMS** | Content Management System — panel pengelola konten |
| **OSIS** | Organisasi Siswa Intra Sekolah |
| **NPSN** | Nomor Pokok Sekolah Nasional |
| **SPMB** | Sistem Penerimaan Murid Baru (pengganti PPDB) |
| **Hit** | Satu request file ke server (HTML/CSS/JS/gambar) |
| **Inode** | Satuan file/folder di filesystem hosting |
| **Lazy job** | Tugas terjadwal yang dijalankan saat ada request, karena tanpa cron |
| **Soft delete** | Menandai `deleted_at` alih-alih menghapus permanen |
| **Slug** | Bagian URL yang deskriptif, mis. `upacara-hut-ri` |
| **CSRF** | Cross-Site Request Forgery |
| **XSS** | Cross-Site Scripting |
| **SQLi** | SQL Injection |
| **LCP** | Largest Contentful Paint — metrik kecepatan muat |
| **CLS** | Cumulative Layout Shift — metrik stabilitas layout |
| **INP** | Interaction to Next Paint — metrik responsivitas |
| **WCAG** | Web Content Accessibility Guidelines |
| **JSON-LD** | Format data terstruktur untuk mesin pencari |
| **OG** | Open Graph — metadata pratinjau tautan |
| **PWA** | Progressive Web App |
| **TOTP** | Time-based One-Time Password (2FA) |
| **Mode maintenance** | Kondisi saat seluruh situs ditutup untuk publik (HTTP 503) dan hanya Super Admin/Admin yang dapat mengakses |
| **503 + Retry-After** | Kode status "layanan sementara tidak tersedia" + petunjuk kapan mencoba lagi; aman untuk SEO karena tidak dianggap halaman hilang |
| **Gerbang kelulusan (exit gate)** | Syarat objektif yang harus terpenuhi sebelum fase/paket berikutnya dimulai; pengganti estimasi waktu |
| **Front controller** | Satu berkas PHP (`public/index.php`) yang menerima semua permintaan lalu meneruskannya ke router |
| **UU PDP** | Undang-Undang Perlindungan Data Pribadi |
| **MoSCoW** | Must/Should/Could/Won't — priorisasi kebutuhan |
| **SLA** | Service Level Agreement — target layanan |
| **UAT** | User Acceptance Test |
| **Canonical** | URL utama yang dipilih untuk mencegah duplikasi SEO |
| **hreflang** | Penanda bahasa/region untuk mesin pencari |

---

### Riwayat Dokumen

| Versi | Tanggal | Perubahan |
|---|---|---|
| 1.0 | 22 Nov 2026 | Draft lengkap: 20 bab + Lampiran A–K; verifikasi hosting InfinityFree; design token dari logo; IA & benchmark sekolah |
| 1.1 | 24 Nov 2026 | Revisi pasca-analisis: estimasi waktu dihapus (diganti fase + gerbang kelulusan); fase disatukan (F0–F3, paket 1A–1E); MVP dipangkas realistis; keputusan baru D9–D14; **mode maintenance (FR-MAINT, TC-M01–M12)**; keamanan (proteksi direktori, CSP, cache, backup); sumber tunggal token desain; DDL disinkronkan; Lampiran L. Putaran verifikasi kedua (L.1b): konsistensi fase/gerbang/uji, kebijakan dummy, batas performa, matriks risiko, detail mode maintenance (robots, sesi berkas, token form tanpa cookie) |

---

## Lampiran L — Log Analisis & Perubahan v1.1

Lampiran ini mencatat **apa yang ditemukan** saat menganalisis v1.0 dan **apa yang diubah**, diurutkan dari tingkat keparahan **rendah → kritis**, agar pemilik produk dan pembina dapat menelusuri alasan setiap perubahan. Tidak ada estimasi waktu; urutan pengerjaan mengikuti fase (Bab 17).

### L.1 Temuan dan tindakan (rendah → kritis)

| # | Tingkat | Temuan v1.0 | Tindakan di v1.1 | Lokasi |
|---:|:--:|---|---|---|
| 1 | Rendah | Penomoran C.3 loncat; typo "thumbnak"; label "Overlap 2 minggu" bersifat kalender | Dirapikan; overlap diganti syarat berbasis hasil | C.3, Lamp. I, 19 |
| 2 | Rendah | `/fasilitas` dan `/profil/fasilitas` sama-sama disebut | Satu URL kanonik `/fasilitas`; yang lain redirect 301 | 6.4, FR-PROF-08, Lamp. A |
| 3 | Rendah | Bottom-nav memuat Agenda, padahal kebutuhan utama pengunjung adalah Pengumuman | Bottom-nav: Beranda, Pengumuman, Berita, OSIS, Menu | 6.3 |
| 4 | Rendah | Sitemap memperlihatkan "Informasi" seperti halaman URL | Dijelaskan sebagai pengelompokan menu, bukan URL | 6.3 |
| 5 | Rendah | Status verifikasi domain `sman2bt.page.gd` bertentangan antara header dan Bab 14 | Dibedakan: akhiran `.page.gd` terbukti dipakai, ketersediaan nama dipastikan saat pendaftaran | 14.4, OQ-07 |
| 6 | Rendah | Kode pos tidak pasti tetapi tertulis di JSON-LD | `postalCode` dihapus dari JSON-LD sampai terverifikasi | F.3, OQ-03 |
| 7 | Rendah | Bab 12.9 dan DDL memakai kolom `rank` (kata cadangan SQL); `agenda` tanpa `deleted_at`; tabel `staff_members`/`translations` hilang | `placement`; kolom dan tabel ditambahkan | C.2, 10.2 |
| 8 | Rendah | Metrik G1/G6 tidak terukur ("≥ 90% konten") | Diganti metrik yang dapat diaudit | 3.1, 3.3 |
| 9 | Sedang | Peta fase tidak sinkron antara Bab 1, 5, 6, 8, 17 (F2 berarti OSIS di satu bab, Halaman publik di bab lain) | Satu konvensi: F0 → F1 (paket 1A–1E) → F2 → F3; label fase pada tiap requirement disesuaikan | Header, 5.3, 17, Lamp. G/I |
| 10 | Sedang | Dua palet token berbeda (12.2 vs Lamp. D): `bg`, `primary`, `border`, `focus` | Satu sumber kebenaran (12.2); Lamp. D disamakan; ditambah `--border-subtle`, `--on-gold`; focus ring cyan (kontras 2,0:1) diganti `#0A6A77` | 12.10, D.1, D.3 |
| 11 | Sedang | Pembagian peran terlalu luas: Editor melihat/ubah aspirasi dan menghapus media siapa pun | Aspirasi hanya Admin/Super Admin; Editor hanya menghapus media miliknya | 9.2, 9.3 |
| 12 | Sedang | Ada pertentangan batas laju aspirasi (2/jam vs 3/jam & 10/hari) | Satu angka: 2/jam, 5/hari | FR-ASPIRASI-06, 15.6 |
| 13 | Sedang | Kontak: field `email` padahal sasaran siswa tanpa email; captcha pihak ketiga | Field `contact` (WA/email opsional); honeypot + time-trap | FR-KONTAK-03, C.2 |
| 14 | Sedang | MVP terlalu besar untuk satu pengembang; bilingual & revisi tertunda ikut MVP | MVP dipangkas: EN, riwayat 10 versi, revisi tertunda → F2; aturan urutan pemangkasan | 5.4, 17 |
| 15 | Sedang | Angka versi PHP/DB dan batas hosting ditulis seperti jaminan | Ditandai "wajib diuji ulang"; hasil uji dicatat di `docs/hosting-notes.md` | 14 |
| 16 | Sedang | Rujukan nomor pasal UU PDP belum diverifikasi | Ditambah catatan verifikasi terhadap naskah resmi | 15 |
| 17 | Tinggi | Editor WYSIWYG di HP murah rapuh dan sulit disanitasi | Diganti Markdown terbatas + sanitasi allowlist | D9, FR-NEWS-07, FR-CONTENT-10 |
| 18 | Tinggi | Tabel `settings` bisa dipakai untuk rahasia; kredensial dan pepper rawan | Larangan menyimpan rahasia di DB; hanya di `config/` | 10.1 |
| 19 | Tinggi | Aspirasi "anonim" tetapi `ip_hash` disimpan tanpa batas; janji ke publik berlebihan | `ip_hash` dikosongkan setelah 30 hari; wording jujur; kode etik pengelola; risiko R18 | FR-ASPIRASI-06, 15.6, R18 |
| 20 | Tinggi | Visibilitas konten bergantung lazy job (meleset tanpa cron) | Visibilitas via predikat query (D12); job hanya pemeliharaan | 14.3, D12 |
| 21 | Tinggi | Cache HTML tanpa kebijakan: token form basi, pratinjau admin salah | Kebijakan cache 14.3.1; form/admin/pencarian tidak di-cache | 14.3.1, D10, R19 |
| 22 | Tinggi | Pencarian tanpa batas laju dan tanpa cache dapat membebani 4 koneksi DB | FR-SEARCH-08 | 8.2 |
| 23 | Tinggi | Alur review dapat disiasati (penulis menyetujui sendiri) dan tak ada jalur darurat | Larangan persetujuan sendiri (server-side) + jalur cepat pengumuman yang terlacak | FR-REVIEW-00/10, D13 |
| 24 | Tinggi | CSP memakai `unsafe-inline` untuk script; `i.ytimg.com` melanggar prinsip nol pihak ketiga | Hash SHA-256 untuk skrip tema; facade dengan poster lokal | 15.2, FR-NEWS-08 |
| 25 | Tinggi | Unggahan SVG/GIF dapat membawa skrip; varian gambar terlalu banyak (inode) | SVG ditolak; hanya 2 varian; EXIF dibuang | FR-MEDIA-01–03 |
| 26 | Tinggi | Alur "zip seluruh unggahan" bisa melewati batas waktu/memori hosting | Dump SQL streaming; unggahan via FTP/ZIP per bagian | D11, FR-BACKUP-01–07 |
| 27 | **Kritis** | Seluruh pohon berada di dalam `htdocs` tetapi perlindungan hanya berdasar ekstensi; `storage/cache/*.html` dan backup dapat terunduh publik | `.htaccess` per direktori, nama berkas acak, **uji dari browser di F0 sebelum fitur apa pun** | 14.3, 14.7, R21 |
| 28 | **Kritis** | Tidak ada cara menutup situs saat perbaikan atau restore backup | **Mode maintenance penuh** (FR-MAINT): 503 + `Retry-After`, hanya Super Admin/Admin lolos, dicek paling awal, tahan DB mati, kunci darurat berkas | 8.3.14, D14, R23, TC-M01–M12 |
| 29 | **Kritis** | Estimasi waktu ±8 minggu tidak realistis dan tidak konsisten (tabel menjumlah 9–10 minggu) | **Semua estimasi dihapus**; diganti fase dan gerbang kelulusan objektif | 17, R22 |

### L.1b Putaran verifikasi kedua (baca ulang menyeluruh)

Setelah L.1, seluruh dokumen dibaca ulang dari awal sampai akhir untuk mencari ketidakkonsistenan yang tersisa. Temuan dan perbaikannya:

| # | Tingkat | Temuan | Perbaikan | Lokasi |
|---:|:--:|---|---|---|
| 30 | Rendah | Urutan ID tidak berurutan (FR-CONTENT-13 sebelum 11/12; R23 sebelum R22; penomoran 9.3 mulai dari 0); tabel Referensi K.1 rusak (3 kolom di tabel 2 kolom) | Diurutkan ulang; tabel dirapikan | 8.3.3, 9.3, 16.2, K.1 |
| 31 | Rendah | Angka berat halaman bertentangan (≤400 KB di G4, ≤500 KB di NFR/gerbang/checklist) | Satu aturan: target ≤400 KB, batas keras 500 KB (25 request) di semua tempat | G4, 12.9, 13.1, 17.1, 18.3, Lamp. I, J.5 |
| 32 | Rendah | Fitur F2 (aspirasi, bahasa EN, arsip periode) muncul tanpa label di dashboard, nav admin, wireframe, SEO, notifikasi, UAT, checklist | Diberi label (F2) atau disembunyikan sampai aktif | 4.3, 11.2, 11.3, 8.4, B.3, B.4, F.1, 18.4, J.2 |
| 33 | Rendah | Lampiran B menampilkan NPSN/akreditasi/jumlah siswa yang belum terverifikasi; Lampiran E memuat angka/judul karangan | Diganti placeholder "[terverifikasi]"; peringatan E diperjelas | B.1, E |
| 34 | Sedang | Kebijakan dummy bertentangan (17.4, NFR-USE-05, Lampiran E, OQ-04, J.1) | Satu aturan: hanya ekskul berlabel `[contoh]` boleh tayang; selain itu data terverifikasi atau empty state | 17.4, 13.9, E, J.1 |
| 35 | Sedang | Matriks risiko H.1 tidak cocok dengan 16.2 (R17–R23 hilang, penempatan salah); respons H.2 berhenti di R17 | Matriks dibuat ulang dengan pemetaan eksplisit; H.2 dilengkapi R18–R23 | H.1, H.2, H.3 |
| 36 | Sedang | Kepemilikan konten dan hak edit ambigu (FR-CONTENT-08 salah rumusan; matriks 9.2 tak membedakan edit sebelum/sesudah terbit; status review tak sesuai state machine) | Dirumuskan ulang; baris "edit konten terbit (F1)" ditambah; FR-REVIEW-01/07 diselaraskan | 8.3.3, 8.3.5, 9.2 |
| 37 | Sedang | Penerbitan terjadwal memakai nama kolom yang tidak ada (`publish_at`, `expires_at`) | Memakai `published_at` dan `end_at` | FR-CONTENT-12, D12 |
| 38 | Sedang | Kolom analytics pihak ketiga di pengaturan dan opsi captcha bertentangan dengan prinsip nol pelacak; daftar feature flag memuat "komentar" (NG5) | Kolom dihapus; captcha hanya evaluasi F3; flag disesuaikan | FR-SET-05/06, FR-STATS-05, 15.6, R13 |
| 39 | Sedang | CSP tidak mengizinkan iframe Google Maps yang diwajibkan FR-KONTAK; batas unggahan gambar berbeda (5 MB vs 10 MB); Imagick disebut padahal tidak tersedia | `frame-src` ditambah (hanya setelah klik); batas disatukan; GD saja | 15.2 |
| 40 | Sedang | Gerbang paket 1A/1B/1D/1E merujuk uji untuk fitur yang belum dibangun; tidak ada paket yang membuat halaman publik Berita/Pengumuman/Agenda dan Kesiswaan | Halaman publik berita/pengumuman/agenda dipindah ke 1A; Kesiswaan ke 1B; pemetaan uji→paket ditambah | 17.1, 17.2, 18.2 |
| 41 | Sedang | Lazy job: Lampiran I (hanya admin) vs 14.3 (admin + probabilitas publik); rencana 14.8 yang dirujuk tidak ada barisnya | Diselaraskan; baris "`Require all denied` tidak berfungsi" ditambah | 14.3, 14.8, Lamp. I |
| 42 | Tinggi | Mode maintenance: `robots.txt` ikut 503 (berisiko membuat crawler berhenti merayapi); pencarian disebut non-GET; sesi dan token CSRF publik berpotensi menerbitkan cookie ke pengunjung (tak selaras dengan pembacaan peran tanpa DB); kunci berkas ambigu | `robots.txt` statis tetap 200; sesi berbasis berkas; form publik memakai token HMAC tanpa cookie; perilaku kunci dijelaskan; uji maintenance ditambah di checklist hosting dan J.3 | 8.3.14, 14.3, 14.7, 15.7, TC-M02 |
| 43 | Tinggi | Prompt coding agent (Lampiran I) memuat warna dark lama (`#071A1F`), memerintahkan pembuatan fitur F2 (aspirasi) dan tidak menyebut mode maintenance di daftar deliverable | Warna merujuk token D.1; F2 dikeluarkan; maintenance ditambahkan | Lamp. I |

### L.2 Keputusan baru

D9 Markdown terbatas · D10 kebijakan cache · D11 backup terpecah · D12 visibilitas via query · D13 tanpa persetujuan sendiri · D14 mode maintenance penuh.

### L.3 Hal yang sengaja **tidak** diubah

Stack PHP native + MySQL tanpa framework; hosting InfinityFree; empat peran; identitas visual dari logo; prinsip privasi (tanpa NISN/NIK/alamat/HP siswa); target performa dan aksesibilitas; disclaimer "bukan situs resmi".

### L.4 Hal yang masih memerlukan keputusan pemilik

| Pertanyaan | Dampak | Default v1.1 |
|---|---|---|
| Siapa yang boleh menyalakan mode maintenance: Admin juga, atau hanya Super Admin? | Kontrol vs kecepatan respons | **Super Admin dan Admin** (selaras permintaan akses); dapat dipersempit di Bab 9.2 |
| Perlu tautan pratinjau tamu saat maintenance? | Kemudahan demo ke pembina | Ditunda ke F2 (FR-MAINT-15) |
| Apakah `/uploads/*` perlu ikut tertutup saat maintenance? | Biaya hit vs kerapatan | Tidak (risiko rendah; lihat 8.3.14 butir 4) |

> **Catatan akhir:** PRD ini adalah dokumen hidup. Setiap perubahan lingkup, batas hosting, atau keputusan desain harus dicatat di riwayat dokumen dan disosialisasikan ke pengurus OSIS serta pembina.
