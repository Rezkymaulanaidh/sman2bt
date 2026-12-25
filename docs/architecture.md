# Catatan Keputusan Arsitektur

Dokumen ini mencatat **mengapa** sistem dibangun seperti ini, termasuk alternatif yang ditolak. Spesifikasi lengkap ada di [`../PRD.md`](../PRD.md); berkas ini hanya merekam penalarannya.

Konteks yang berlaku untuk semua keputusan di bawah: *shared hosting* gratis (InfinityFree), tanpa SSH, Composer, cron, Redis, atau email keluar; kuota 50.000 *hits*/hari; berkas PHP/HTML/JS maksimum 1 MB; MariaDB dengan maksimal 4 koneksi bersamaan.

---

## ADR-01 — PHP native tanpa framework

**Keputusan.** PHP 8.4 dengan *front controller* dan router buatan sendiri. Tanpa Laravel, tanpa WordPress, tanpa Composer.

**Alasan.** Batas 1 MB per berkas PHP membuat `vendor/` tidak realistis. `open_basedir` dan `OPcache` agresif juga berarti setiap berkas tambahan punya biaya nyata. Yang dibutuhkan hanya router, PDO, dan template — semuanya bisa ditulis dalam beberapa ratus baris.

**Konsekuensi.** Tidak ada ORM, tidak ada *migration runner*, tidak ada DI container. Migrasi SQL dijalankan manual lewat phpMyAdmin. Disiplin penamaan dan struktur folder harus dijaga manusia, bukan *framework*.

**Ditolak.** WordPress (terlalu berat, permukaan serangan besar, dan tidak cocok untuk alur review kustom) dan Laravel (tidak mungkin di bawah batas ukuran berkas).

---

## ADR-02 — Visibilitas konten lewat predikat query, bukan cron

**Keputusan.** Berita terjadwal dan pengumuman kedaluwarsa ditentukan oleh klausa `WHERE`:

```sql
status = 'published'
AND published_at <= UTC_TIMESTAMP()
AND (end_at IS NULL OR end_at > UTC_TIMESTAMP())
```

**Alasan.** Tanpa cron, satu-satunya alternatif adalah *lazy job* yang bergantung pada adanya *request*. Itu berarti konten bisa terlambat tampil saat situs sepi — persis saat tidak ada yang bisa memicunya.

**Konsekuensi.** Logika visibilitas terduplikasi di setiap query terkait. Duplikasi itu dikurung dalam satu *scope* helper agar tidak tersebar.

---

## ADR-03 — Mode maintenance yang tidak bergantung pada database

**Keputusan.** Pemeriksaan maintenance dijalankan paling awal, sebelum cache dibaca dan sebelum koneksi database dibuka. Sesi disimpan sebagai berkas di `storage/sessions/`, bukan tabel. Ada kunci darurat `config/maintenance.lock` yang memaksa mode ON meski database mati total.

**Alasan.** Kasus penggunaan utama mode maintenance justru **saat memulihkan database**. Sistem yang butuh database untuk memberi tahu bahwa database sedang bermasalah tidak berguna.

**Konsekuensi.** Peran pengguna harus terbaca dari berkas sesi, bukan hasil *join*. `robots.txt` dan aset statis tetap `200` agar perayap tidak menganggap situs hilang; sisanya `503` + `Retry-After`.

---

## ADR-04 — Cache HTML berbasis berkas dengan kebijakan eksplisit

**Keputusan.** Halaman publik di-cache sebagai berkas HTML di `storage/cache/`. Yang **tidak pernah** di-cache: halaman berformulir, panel admin, hasil pencarian, dan halaman 404.

**Alasan.** Kuota *hits* dan batas eksekusi 60 detik membuat *render* ulang setiap kunjungan terlalu mahal. Cache berkas lebih murah daripada tabel cache di database yang sudah dibatasi 4 koneksi.

**Konsekuensi.** Invalidasi harus eksplisit saat konten diterbitkan. Cache yang salah tidak boleh menyajikan form dengan token CSRF kedaluwarsa — karena itu form dikecualikan sepenuhnya, bukan diberi TTL pendek.

---

## ADR-05 — Markdown terbatas, bukan WYSIWYG

**Keputusan.** Editor berupa `textarea` + toolbar + pratinjau. Markdown dirender di server dengan sanitasi *allowlist*.

**Alasan.** WYSIWYG menghasilkan HTML arbitrer yang tetap harus disanitasi di server. Membayar dua kali — ukuran JS editor di klien dan sanitasi di server — untuk kenyamanan yang bisa digantikan toolbar sederhana.

**Konsekuensi.** Penyunting non-teknis perlu panduan singkat. Gambar dirujuk lewat sintaks `![alt](media:ID)`, bukan URL langsung, agar berkas yang masih dipakai tidak bisa dihapus.

---

## ADR-06 — Alur review tanpa persetujuan sendiri

**Keputusan.** State machine `draft → submitted → approved → published` dengan cabang `revision`, `rejected`, `archived`. Penulis tidak dapat menyetujui kontennya sendiri. Admin boleh menerbitkan **pengumuman** langsung, ditandai "terbit tanpa review" dan memicu notifikasi — tidak berlaku untuk berita.

**Alasan.** Situs mewakili institusi nyata. Empat mata adalah kontrol termurah yang tersedia, dan riwayat `review_logs` membuat setiap penerbitan dapat ditelusuri.

**Konsekuensi.** Selalu butuh minimal dua orang aktif. Ini juga alasan PRD mewajibkan **≥ 2 Super Admin** sebelum rilis: satu orang saja berarti *bus factor* 1.

---

## ADR-07 — Backup terpecah

**Keputusan.** Dump SQL dialirkan per potongan dari aplikasi. Berkas unggahan diambil lewat FTP atau ZIP per bulan. Tidak ada berkas backup yang ditinggal di server.

**Alasan.** Batas eksekusi ±60 detik tidak cukup untuk mengemas seluruh unggahan, dan proses yang mati di tengah jalan meninggalkan arsip setengah jadi di ruang disk yang terbatas.

**Konsekuensi.** Pemulihan adalah prosedur dua langkah, bukan satu tombol. Karena itu prosedurnya wajib ditulis dan **diuji setiap bulan** — backup yang belum pernah di-*restore* hanya asumsi.

---

## ADR-08 — Privasi sebagai batasan skema

**Keputusan.** Tidak ada kolom NISN, NIK, nomor KK, nilai, alamat rumah, atau nomor HP pribadi. Prestasi memakai inisial secara bawaan. IP disimpan sebagai `HMAC-SHA256(ip + pepper)` dan di-*null*-kan setelah 30 hari.

**Alasan.** Data yang tidak dikumpulkan tidak bisa bocor. Ini lebih murah dan lebih kuat daripada kebijakan retensi yang bergantung pada disiplin operator.

**Konsekuensi.** Beberapa fitur yang tampak wajar — misalnya kontak langsung guru — memang tidak bisa dibuat. Itu disengaja.

---

## ADR-09 — Beban di klien, bukan di server

**Keputusan.** Gambar dikompresi di *browser* (Canvas API → WebP ≤ 300 KB, maks 1600 px) sebelum diunggah, lalu diproses ulang dengan GD untuk thumbnail.

**Alasan.** Server murah punya batas waktu dan memori ketat; memproses gambar 10 MB di sana berisiko *timeout*. Ponsel modern sanggup melakukannya dalam hitungan detik.

**Konsekuensi.** Kompresi klien tidak bisa dipercaya sepenuhnya, jadi validasi dan pemrosesan server tetap wajib. Ekstensi `imagick` tidak tersedia — semua operasi memakai GD.

---

## ADR-10 — Desain diturunkan dari logo, bukan dari tren

**Keputusan.** Palet (navy, cyan, emas, krem), tipografi, dan motif diambil dari logo sekolah. Motif Dayak Ngaju (Batang Garing, Burung Enggang) dipakai sebagai SVG *inline* dekoratif dengan opasitas rendah, `aria-hidden`, dan tidak pernah di belakang teks isi.

**Alasan.** Identitas visual yang berakar pada logo membuat situs terasa milik sekolah, bukan templat generik. Sekaligus menghindari unduhan gambar dekoratif yang memakan kuota.

**Konsekuensi.** Cyan dan emas gagal kontras sebagai warna teks (2,0:1 dan 2,4:1), sehingga keduanya dikunci sebagai warna dekoratif saja. Semua pasangan teks/latar diuji ulang di kedua tema.

---

## Prinsip yang tidak dikompromikan

Bila lingkup harus dipangkas, urutan pemangkasannya adalah: kalender akademik → filter prestasi → pencarian lanjutan → mode gelap.

Yang **tidak pernah** dipotong: keamanan, alur review, backup, disclaimer, dan aksesibilitas dasar.
