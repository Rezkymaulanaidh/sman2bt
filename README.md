# Portal Digital SMAN 2 Banama Tingang (`SMAN2BT Portal`)

> **Disclaimer:** Ini adalah **proyek independen** yang dirancang dan dibangun oleh siswa sebagai sarana pembelajaran rekayasa perangkat lunak, portofolio teknis, serta purwarupa sistem informasi sekolah & OSIS. **Situs dan repositori ini BUKAN kanal resmi milik SMAN 2 Banama Tingang.** Seluruh data contoh yang digunakan bersifat publik atau dummy terlabel.

[![PHP Version](https://shields.io)](https://php.net)
[![Database](https://shields.io)](https://mariadb.org)
[![License: MIT](https://shields.io)](LICENSE)
[![Accessibility](https://shields.io)](#standar-kualitas--aksesibilitas)

**SMAN2BT Portal** adalah sistem manajemen konten (CMS) ringan, halaman informasi sekolah publik, dan ruang kerja digital OSIS yang dirancang khusus untuk beroperasi optimal pada keterbatasan *shared hosting* gratis (**InfinityFree**) serta jaringan internet seluler (3G/EDGE) dan perangkat *low-end* di wilayah Kecamatan Banama Tingang, Kabupaten Pulang Pisau, Kalimantan Tengah.

---

## Latar Belakang & Masalah yang Diselesaikan

Informasi kegiatan sekolah dan program kerja OSIS sebelumnya tersebar di berbagai linimasa media sosial sehingga sulit diarsipkan, tidak memiliki tautan permanen, dan berat diakses pada jaringan lambat. Proyek ini dibangun untuk menghadirkan satu sumber informasi yang terstruktur, cepat, mudah dikelola oleh pengurus OSIS tanpa menyentuh kode, dan tetap menjaga privasi data siswa.

---

## Arsitektur & Keputusan Rekayasa Utama

Seluruh arsitektur sistem disesuaikan dengan batasan keras lingkungan produksi (*free tier shared hosting*: batas 50.000 *hits*/hari, 59.400 *inode*, batas ukuran file PHP/JS 1 MB, `open_basedir` di `htdocs`, serta ketiadaan SSH, Composer, Redis, *cron job*, dan layanan email keluar):

* **Zero-Framework PHP 8.4 Native:** Menggunakan *front controller* kustom, *router* ringan, dan PDO *prepared statements* (maksimal 1 koneksi per *request*) untuk menjaga penggunaan memori dan CPU tetap minimal.
* **Disiplin Hit & Performance Budget:** Target **≤ 12 HTTP request** dan total berat halaman **≤ 500 KB** dengan *critical CSS inline*, 1 bundel CSS/JS ter-minify, ikon SVG sprite inline (0 *request*), serta *facade* klik-untuk-muat pada embed YouTube dan Google Maps.
* **File-Based HTML Cache:** Halaman publik di-*cache* secara statis di `storage/cache/` dengan invalidasi otomatis saat konten baru diterbitkan.
* **Lazy Job Scheduler (`flock`):** Karena *cron job* dan *webhook* eksternal diblokir oleh WAF *hosting*, tugas terjadwal (publikasi terjadwal, kedaluwarsa pengumuman, pembersihan log 90 hari, dan pembaruan `sitemap.xml`) dijalankan secara *lazy* pada akhir *request* admin dengan penguncian berkas.
* **Client-Side Image Compression + GD:** Gambar dikompresi di *browser* (Canvas API → WebP ≤ 300 KB, maks 1600 px) sebelum diunggah, lalu diproses oleh ekstensi PHP GD untuk mencegah kehabisan *inode* dan melampaui batas waktu eksekusi server.
* **Tanpa Ketergantungan Email:** Form kontak dan kotak aspirasi siswa disimpan langsung ke database dengan pelacakan kode tiket serta notifikasi *in-app*, sementara reset kata sandi dikelola secara aman oleh admin berwenang.

---

## Fitur Utama

### Portal Publik (`Mobile-First`)
* **Informasi Sekolah:** Beranda ringkas (pengumuman *pinned*, berita terbaru, agenda terdekat), Profil Sekolah, Akademik, Ekstrakurikuler, Prestasi Siswa (dengan mode privasi inisial), Fasilitas, dan Pusat Unduhan.
* **Sub-Portal OSIS:** Struktur kepengurusan yang dapat dikonfigurasi per periode ajaran, pelacakan status Program Kerja, arsip kepengurusan lampau, serta **Kotak Aspirasi Anonim** bertiket.
* **Aksesibilitas & Identitas Visual:** Palet warna yang diturunkan langsung dari logo sekolah (*navy–cyan–emas–krem*) dengan aksen motif budaya **Dayak Ngaju** (*Batang Garing* & *Burung Enggang*), dukungan *Dark Mode* tanpa *flash* (no-FOUC), bilingual ID/EN, dan kepatuhan kontras **WCAG 2.2 Level AA**.

### CMS Admin & Tata Kelola Konten
* **Alur Moderasi Konten:** Pemisahan peran (*Super Admin*, *Admin/Pembina*, *Editor*, *Kontributor*) dengan alur kerja review (`Draft → Menunggu Review → Revisi / Disetujui → Terbit`).
* **Keamanan & Kepatuhan UU PDP:** Perlindungan CSRF, sanitasi HTML berbasis *allowlist*, validasi MIME tiga lapis pada unggahan, *rate limiting*, *IP hashing* menggunakan *HMAC-SHA256 + pepper*, serta larangan pengumpulan data pribadi sensitif (NISN, NIK, alamat rumah, nomor HP pribadi).
* **Backup & Pemulihan Mandiri:** Fitur ekspor arsip lengkap (dump SQL + berkas unggahan dalam satu ZIP) beserta verifikasi integritas.

---

## Struktur Direktori

```text
sman2bt/
├── database/
│   └── migrations/        # Skema DDL MariaDB & seeder data awal bernomor
├── docs/                  # Dokumentasi teknis, panduan admin, backup, & handover
├── htdocs/                # Web root produksi (mendukung batasan open_basedir)
│   ├── .htaccess          # Rewrite URL bersih & proteksi direktori non-publik
│   ├── app/               # Core aplikasi (Router, Auth, Cache, Sanitizer, Controllers)
│   ├── config/            # Konfigurasi database & pepper (diabaikan oleh Git)
│   ├── public/            # Entry point publik, aset statis, & folder uploads non-eksekusi
│   └── storage/           # Cache HTML, log aplikasi, sesi, & backup sementara
├── PRD.md                 # Product Requirements Document (v1.0) lengkap
├── CHANGELOG.md           # Catatan riwayat pengembangan per fase
└── README.md              # Dokumentasi utama repositori
```

---

## Cara Menjalankan di Lingkungan Lokal

1. **Prasyarat:** PHP 8.2 / 8.4 (dengan ekstensi `pdo_mysql`, `gd`, `mbstring`, `fileinfo`, `zip`, `openssl`) dan MySQL 8.0 / MariaDB 11.4 (misalnya via Laragon, XAMPP, atau PHP built-in server).
2. **Clone Repositori:**
   ```bash
   git clone https://github.com
   cd sman2bt
   ```
3. **Siapkan Konfigurasi:**
   Salin `htdocs/config/config.example.php` menjadi `htdocs/config/config.php`, lalu sesuaikan kredensial database lokal serta isi kunci acak `app_pepper`.
4. **Impor Database:**
   Buat database baru (misalnya `sman2bt_db` dengan collation `utf8mb4_unicode_ci`) dan jalankan file migrasi di `database/migrations/001_init.sql` serta `002_seed.sql`.
5. **Jalankan Server Lokal:**
   ```bash
   php -S localhost:8000 -t htdocs/public
   ```
   Buka `http://localhost:8000` di peramban.

---

## Dokumentasi Lengkap

* **[Product Requirements Document (`PRD.md`)](PRD.md)** — Spesifikasi lengkap 20 bab beserta lampiran ERD, Design Token, dan Sitemap.
* `docs/setup.md` — Panduan instalasi lokal dan deployment via FTP ke InfinityFree.
* `docs/admin-guide.md` — Panduan penggunaan CMS bagi pengurus OSIS dan pembina.
* `docs/backup-restore.md` — Prosedur pencadangan dan pemulihan darurat.

---

## Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE). Nama dan logo sekolah tetap merupakan hak milik **SMAN 2 Banama Tingang**.
