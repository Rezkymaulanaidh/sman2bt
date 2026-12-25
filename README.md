<div align="center">

<img src="logo.png" alt="Logo SMAN 2 Banama Tingang" width="140">

# Portal SMAN 2 Banama Tingang

**`SMAN2BT Portal`** — Situs informasi sekolah, CMS admin, dan sub-portal OSIS.
Dirancang untuk berjalan pada *shared hosting* gratis dan jaringan seluler lambat.

![PHP](https://img.shields.io/badge/PHP-8.4-777BB4?logo=php&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-11.4-003545?logo=mariadb&logoColor=white)
![No Framework](https://img.shields.io/badge/framework-none-lightgrey)
![Status](https://img.shields.io/badge/status-in%20development-orange)
![WCAG](https://img.shields.io/badge/WCAG-2.2%20AA-1EA08D)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

> ### ⚠️ Disclaimer
>
> Ini adalah **proyek independen** yang dirancang dan dibangun oleh seorang siswa sebagai sarana belajar rekayasa perangkat lunak, portofolio teknis, sekaligus purwarupa sistem informasi sekolah dan OSIS.
>
> **Situs dan repositori ini BUKAN kanal resmi SMAN 2 Banama Tingang.** Nama dan logo sekolah tetap milik sekolah. Seluruh data contoh bersifat publik atau *dummy* berlabel `[contoh]`.

---

## Ringkasan

Informasi kegiatan sekolah dan program kerja OSIS biasanya tersebar di linimasa media sosial: sulit diarsipkan, tidak punya tautan permanen, dan berat dibuka di jaringan lambat. Proyek ini membangun **satu sumber informasi terstruktur** yang bisa dikelola sendiri oleh pengurus OSIS tanpa menyentuh kode, dengan tetap menjaga privasi data siswa.

Yang membuat proyek ini menarik secara rekayasa bukan fiturnya, melainkan **batasannya**: aplikasi ini harus berjalan di *free tier* shared hosting tanpa SSH, tanpa Composer, tanpa cron, tanpa Redis, dan tanpa email keluar — dengan kuota 50.000 *hits*/hari dan batas ukuran berkas PHP sebesar 1 MB.

## English Summary

> An independent, non-official school information portal and OSIS sub-portal for **SMAN 2 Banama Tingang** (Central Kalimantan, Indonesia), built as a student software-engineering portfolio project.
>
> The interesting part is the constraint set: the application is engineered for **free-tier shared hosting** with no SSH, no Composer, no cron, no Redis, and no outgoing email — a 50,000 hits/day quota, a hard 1 MB limit on PHP/HTML/JS files, and 4 concurrent database connections. That constraint drove every architectural decision: zero-framework PHP 8.4, file-based HTML caching, query-predicate content visibility instead of scheduled jobs, and a maintenance mode that still works when the database is down.
>
> Target: ≤ 12 HTTP requests and ≤ 400 KB per page, LCP ≤ 2.5 s on 3G, WCAG 2.2 AA, mobile-first for low-end Android devices. Source code is kept private; this repository documents the product and engineering decisions.

---

## Status Proyek

| Tahap | Lingkup | Status |
|---|---|---|
| **PRD** | Spesifikasi 20 bab + Lampiran A–L (v1.1) | ✅ Selesai |
| **F0 — Foundation** | Onboarding hosting, struktur folder, proteksi direktori, skema DB, token desain, auth admin | ⏳ Belum dimulai |
| **F1 — MVP** | Paket 1A–1E: inti konten + alur review, halaman publik, OSIS, kualitas, rilis | ⬜ Belum dimulai |
| **F2 — Komunitas** | Kotak aspirasi, galeri, unduhan, arsip OSIS, statistik, bilingual ID/EN | ⬜ Belum dimulai |
| **F3 — Pasca-rilis** | 2FA TOTP, laporan bulanan | ⬜ Belum dimulai |

> **Tidak ada estimasi waktu.** Kemajuan diukur lewat *gerbang kelulusan* objektif: sebuah fase selesai hanya jika kriteria keluarnya lulus uji, bukan karena kalender.

Proyek ini **belum memiliki kode**. Repositori ini adalah lapisan dokumentasi dan portofolio; lihat [Tentang Kode Sumber](#tentang-kode-sumber).

---

## Batasan Lingkungan Produksi

Semua keputusan arsitektur berangkat dari tabel ini.

| Batasan | Dampak pada desain |
|---|---|
| 50.000 *hits*/hari | *Performance budget* ketat, cache HTML statis, aset digabung |
| Berkas PHP/HTML/JS maks 1 MB | Tanpa bundler, tanpa dependensi berat, CSS/JS ditulis manual |
| Tanpa SSH / Git / Composer | Deploy via FTP, migrasi SQL bernomor manual |
| Tanpa *cron* | Visibilitas konten lewat predikat query, bukan tugas terjadwal |
| Tanpa email keluar | Reset kata sandi manual oleh admin, form kontak masuk database |
| MariaDB, maks 4 koneksi | Satu koneksi PDO per *request*, tanpa koneksi persisten |
| Tanpa view / trigger / *stored procedure* | Semua logika di lapisan aplikasi |
| WAF memblokir webhook & monitoring eksternal | *Lazy job* berbasis `flock` di akhir *request* |
| `open_basedir` di `htdocs` | Web root dipisah dari `app/`, `config/`, `storage/` |

---

## Keputusan Rekayasa Utama

**Zero-framework PHP 8.4.** *Front controller* kustom, router ringan, dan PDO *prepared statement*. Tidak ada Laravel, tidak ada WordPress — bukan karena ideologis, tapi karena setiap kilobyte dan setiap *request* dihitung.

**Visibilitas konten tanpa cron.** Pengumuman kedaluwarsa dan berita terjadwal tidak menunggu tugas terjadwal. Statusnya adalah predikat query: `status = 'published' AND published_at <= NOW() AND (end_at IS NULL OR end_at > NOW())`. Tidak ada *job* yang bisa gagal, tidak ada konten basi karena *scheduler* mati.

**Mode maintenance yang tahan database mati.** Seluruh situs mengembalikan `503` + `Retry-After`, hanya Super Admin dan Admin yang lolos. Pemeriksaan dilakukan paling awal — sebelum cache dibaca — dan sesi disimpan sebagai berkas (bukan tabel) sehingga peran pengguna tetap terbaca saat database tidak tersedia. Ada kunci darurat berbasis berkas `config/maintenance.lock` untuk kasus terburuk.

**Alur review tanpa persetujuan sendiri.** State machine `draft → submitted → approved → published`, dengan cabang `revision`, `rejected`, `archived`. Penulis tidak dapat menyetujui kontennya sendiri. Satu-satunya jalur cepat adalah pengumuman oleh Admin, dan itu pun ditandai eksplisit "terbit tanpa review" serta memicu notifikasi.

**Cache HTML berbasis berkas dengan kebijakan eksplisit.** Halaman publik di-cache statis dengan invalidasi saat konten diterbitkan. Halaman berformulir, panel admin, dan hasil pencarian **tidak pernah** di-cache — kebijakan ini ditulis sebagai keputusan, bukan dibiarkan pada perilaku bawaan.

**Markdown terbatas, bukan WYSIWYG.** Editor berupa `textarea` + toolbar + pratinjau. Alasan: WYSIWYG berarti HTML liar yang harus disanitasi, dan itu mahal di server murah. Markdown dirender di server dengan *allowlist* sanitasi.

**Privasi sebagai batasan data, bukan kebijakan teks.** Skema database tidak memiliki kolom NISN, NIK, alamat rumah, atau nomor HP pribadi. Prestasi siswa ditampilkan dengan inisial secara bawaan. Alamat IP disimpan sebagai `HMAC-SHA256(ip + pepper)` dan di-*null*-kan setelah 30 hari. Tidak ada pelacak pihak ketiga.

**Backup terpecah, bukan satu ZIP raksasa.** Dump SQL dialirkan per potongan dari aplikasi; berkas unggahan diambil lewat FTP atau ZIP per bulan. Alasannya sederhana: batas waktu eksekusi PHP sekitar 60 detik tidak cukup untuk mengemas seluruh unggahan, dan kegagalan di tengah proses akan meninggalkan berkas sampah di server.

---

## Rencana Fitur

Label menunjukkan fase; belum ada yang berjalan.

### Portal publik — mobile-first
- **Beranda** ringkas: pengumuman *pinned*, berita terbaru, agenda terdekat, sorotan OSIS `[F1]`
- **Profil, Akademik, Kesiswaan, Ekstrakurikuler, Prestasi, Fasilitas** `[F1]`
- **Berita & Pengumuman** dengan kategori, tag, dan publikasi terjadwal `[F1]`
- **Agenda** kegiatan dan **Pencarian** `[F1]`
- **Sub-portal OSIS**: struktur kepengurusan per periode, program kerja per bidang `[F1]`
- **Galeri, Pusat Unduhan, Kotak Aspirasi anonim bertiket** `[F2]`
- **Bilingual ID/EN** `[F2]`

### CMS admin
- Empat peran: Super Admin, Admin (pembina), Editor, Kontributor `[F1]`
- Alur review dengan `review_logs` dan notifikasi *in-app* `[F1]`
- Editor terpadu untuk berita, pengumuman, agenda, halaman, ekskul, prestasi, fasilitas `[F1]`
- Unggah media: kompresi di sisi klien, thumbnail GD, validasi MIME berlapis `[F1]`
- Log aktivitas, pengaturan situs, backup mandiri `[F1]`
- 2FA TOTP `[F3]`

### Kualitas lintas fitur
- Mode gelap tanpa *flash* (`no-FOUC`), menghormati `prefers-color-scheme`
- Navigasi bawah untuk ponsel, header dua baris untuk desktop
- Semua teks antarmuka dari kamus bahasa — tidak ada string tertanam
- Bekerja tanpa JavaScript untuk seluruh konten inti

---

## Stack

| Lapisan | Pilihan | Alasan |
|---|---|---|
| Bahasa | PHP 8.4 native | Versi yang tersedia di hosting; tanpa framework |
| Basis data | MariaDB 11.4 / MySQL 5.7+ | InnoDB, `utf8mb4`, waktu disimpan UTC |
| Akses data | PDO + *prepared statement* | Satu koneksi per *request* |
| CSS | Ditulis manual, satu bundel | Di bawah 40 KB, tanpa build step |
| JavaScript | Vanilla, satu berkas `defer` | Di bawah 20 KB untuk halaman publik |
| Font | Plus Jakarta Sans, *self-hosted* woff2 | Di bawah 60 KB, tanpa CDN pihak ketiga |
| Gambar | WebP, diproses GD | Ekstensi `imagick` tidak tersedia |
| Ikon & motif | Sprite SVG *inline* | Nol *request* tambahan |

---

## Target Kualitas

Angka-angka ini adalah batas keras, bukan aspirasi.

| Metrik | Target |
|---|---|
| HTTP *request* per halaman | ≤ 12 (batas keras 25) |
| Berat halaman | ≤ 400 KB (batas keras 500 KB) |
| CSS / JS publik / font | ≤ 40 KB / ≤ 20 KB / ≤ 60 KB |
| LCP (3G) | ≤ 2,5 detik |
| CLS / INP | ≤ 0,1 / ≤ 200 ms |
| Lighthouse mobile | Performa ≥ 90, Aksesibilitas ≥ 95 |
| Aksesibilitas | WCAG 2.2 AA, nol pelanggaran kritis pada axe |
| Reflow | Tanpa scroll horizontal pada lebar 320 px |
| Kompatibilitas | Chrome/Edge 100+, Safari iOS 15+, Android 8+ |

---

## Struktur Repositori

```text
sman2bt/
├── README.md            # Dokumen ini — ringkasan produk & keputusan teknis
├── PRD.md               # Product Requirements Document v1.1 (20 bab + Lampiran A–L)
├── logo.png             # Logo sekolah — hak milik SMAN 2 Banama Tingang
├── LICENSE              # MIT
├── docs/                # Catatan arsitektur & roadmap
└── screenshot/          # Tangkapan layar (menyusul saat UI tersedia)
```

`.gitignore` menggunakan pola **whitelist**: seluruh isi direktori diabaikan, lalu hanya berkas portofolio di atas yang diizinkan. Konsekuensinya, `git add .` tidak akan pernah bisa memasukkan kode, kredensial, unggahan, atau cache ke dalam repositori ini.

---

## Roadmap

```text
PRD v1.1  ✅
   │
   ▼
F0  Foundation ──── gerbang: admin login berfungsi, direktori sensitif tertutup,
   │                        maintenance.lock terbukti menghasilkan 503
   ▼
F1  MVP ─────────── gerbang: 12 halaman inti live, alur review berjalan,
   │                         backup & restore teruji, UAT disetujui
   ▼
F2  Komunitas ───── aspirasi, galeri, unduhan, arsip OSIS, statistik, ID/EN
   │
   ▼
F3  Pasca-rilis ─── 2FA TOTP, laporan bulanan
```

Rincian kriteria kelulusan tiap fase ada di `PRD.md` Bab 17.

---

## Privasi & Keamanan Data

- Tidak ada NISN, NIK, nomor KK, nilai, alamat rumah, atau nomor HP pribadi di skema database.
- Prestasi siswa memakai inisial secara bawaan; nama lengkap bersifat opt-in.
- Alamat IP di-*hash* dengan HMAC-SHA256 dan *pepper*, lalu di-*null*-kan setelah 30 hari.
- Tanpa cookie pelacak, tanpa analytics pihak ketiga, tanpa captcha pihak ketiga.
- Kata sandi di-*hash* dengan `password_hash()` (bcrypt/Argon2id), cookie `HttpOnly` + `Secure` + `SameSite=Lax`, token CSRF pada semua form.
- Konten disanitasi dengan *allowlist*; unggahan divalidasi MIME tiga lapis dan direktori unggahan dibuat non-eksekusi.
- CSP tanpa `unsafe-inline` pada `script-src`, dilengkapi HSTS dan `frame-ancestors 'none'`.

---

## Tentang Kode Sumber

Repositori ini **tidak memuat kode aplikasi** dan memang tidak akan. Yang dibagikan adalah dokumen produk, keputusan arsitektur, dan hasilnya nanti — bukan implementasinya.

Alasannya dua: kode memuat konfigurasi dan kredensial lingkungan produksi yang tidak layak dipublikasikan, dan proyek ini menyangkut nama serta logo sebuah institusi nyata. Pencadangan kode dilakukan di luar GitHub.

Jika Anda ingin mendiskusikan pendekatan teknisnya, `PRD.md` memuat spesifikasi lengkap: skema database, token desain, matriks izin, kasus uji, dan rencana operasional.

---

## Dokumentasi

| Berkas | Isi |
|---|---|
| [`PRD.md`](PRD.md) | Spesifikasi lengkap: 20 bab, DDL basis data, design token, sitemap, risk register |
| [`docs/architecture.md`](docs/architecture.md) | Catatan keputusan arsitektur dan trade-off |
| [`docs/roadmap.md`](docs/roadmap.md) | Gerbang kelulusan per fase |

---

## Lisensi

Kode dan dokumentasi dilisensikan di bawah [MIT License](LICENSE).

Nama, logo, dan identitas **SMAN 2 Banama Tingang** tetap merupakan hak milik sekolah dan **tidak** tercakup dalam lisensi ini. Proyek ini bukan kanal resmi sekolah.
