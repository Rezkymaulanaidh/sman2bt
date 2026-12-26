# Aturan Repositori — SMAN2BT Portal

> Aturan ini WAJIB diikuti di setiap sesi. Dibuat atas permintaan pemilik proyek.

## 1. Repo publik: `sman2bt`

- URL: https://github.com/Rezkymaulanaidh/sman2bt (public, branch `master`)
- **HANYA** berisi dokumentasi + file publik:
  - `README.md`, `LICENSE`, `logo.png`, `.gitignore`
  - `PRD(public).md` (versi ringkas untuk publik)
  - `docs/` (arsitektur, roadmap)
  - `screenshot/`
- **TIDAK BOLEH ada kode program** — kode sumber dianggap **RAHASIA**.
- Folder `htdocs/` (atau kode aplikasi apa pun) **tidak boleh** di-commit / push ke repo ini.
- `.gitignore` memakai whitelist (`/*` lalu `!/berkas`) sebagai pengaman — jangan diubah agar membuka kode.

## 2. Repo private: `sman2bt-source`

- **Belum dibuat.** Akan dibuat **hanya atas permintaan pemilik proyek**.
- Nanti berisi **kode program lengkap** (folder `htdocs/`), di-push ke repo terpisah yang **private**.
- Nama repo: `sman2bt-source`.

## Ringkasan

| Repo | Visibilitas | Isi | Status |
|---|---|---|---|
| `sman2bt` | public | dokumentasi + file publik saja | sudah ada |
| `sman2bt-source` | private | kode program lengkap | menunggu permintaan |
