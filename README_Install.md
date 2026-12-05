# CAPEX Control — Aplikasi Peluncur (Install di Laptop & HP)

Folder ini adalah **halaman pembuka kecil**. Isinya logo, data aplikasi (manifest), dan service worker. Halaman ini membuka CAPEX Control (Google Apps Script) di dalamnya, sehingga browser menampilkan tombol **Install**. Hasilnya, aplikasi tampil dengan ikon dan jendela sendiri.
Data tetap di Google Sheet, dan login tetap sama. Folder ini tidak menyimpan data apa pun.

## 1. Siapkan Web App (sekali)
1. Di Apps Script, ganti isi **Code.gs**, **Index.html**, dan **appsscript.json** dengan versi v1.6.0.
2. Buka **Deploy → Manage deployments → Edit (ikon pensil)**:
   - **Who has access: Anyone** (siapa saja, tanpa login Google).
   - **Version: New version → Deploy**.
3. Salin **Web app URL** (akhirannya `/exec`).

> Mengapa "Anyone"? Halaman login Google tidak bisa tampil di dalam aplikasi ter-install. Data tetap terlindungi oleh **login CAPEX Control** (username, password, dan role). Pastikan password admin bawaan sudah diganti.

## 2. Upload folder ini ke GitHub Pages (gratis, ±5 menit)
1. Login di https://github.com, lalu klik **New repository**. Isi nama: `capex`, pilih **Public**, lalu **Create**.
2. Klik **Add file → Upload files**, seret **semua isi folder CAPEX_Launcher**, lalu **Commit changes**.
3. Buka file **index.html** di GitHub, klik ikon pensil (Edit), lalu ganti baris ini:
   `var APP_URL = 'PASTE_WEB_APP_URL_HERE';`
   dengan URL `/exec` dari langkah 1, lalu **Commit changes**.
4. Buka **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**.
   - Branch: **main / (root)**, lalu **Save**.
5. Tunggu ±1 menit. Alamat aplikasi Anda: `https://<nama-akun>.github.io/capex/`

## 3. Isi Settings di CAPEX Control (Admin)
Buka **Settings → Logo & Install Aplikasi**, isi dua kolom berikut, lalu **Simpan Settings**:
- **Link aplikasi peluncur:** `https://<nama-akun>.github.io/capex/`. Setelah diisi, tombol **Install aplikasi** muncul di sidebar.
- **URL ikon tab browser:** `https://<nama-akun>.github.io/capex/favicon-32.png`

## 4. Install
| Perangkat | Cara |
|---|---|
| **Laptop – Chrome / Edge** | Buka link peluncur, lalu klik ikon **Install** (⊕) di ujung kanan address bar. Bisa juga lewat menu ⋮ → *Cast, save and share → Install page as app*. Ikon muncul di Desktop, Start Menu, dan Taskbar. |
| **Android – Chrome** | Buka link, lalu menu ⋮ → **Install app** (atau *Add to Home screen*). |
| **iPhone / iPad – Safari** | Buka link, lalu tombol **Share** → **Add to Home Screen** → **Add**. |

Setelah ter-install, aplikasi terbuka di jendela sendiri tanpa address bar, dengan ikon CAPEX (logo 3D Growth Bars).

## Isi folder
| File | Fungsi |
|---|---|
| index.html | Halaman pembuka, membuka Web App di dalamnya (isi `APP_URL`). |
| manifest.webmanifest | Nama, warna, dan ikon aplikasi untuk tombol Install. |
| sw.js | Menyimpan halaman pembuka dan ikon supaya cepat terbuka. Data tidak di-cache. |
| icon-192.png, icon-512.png | Ikon aplikasi (Android/laptop). |
| icon-maskable-512.png | Ikon Android untuk bentuk bulat/tetes. |
| apple-touch-icon.png | Ikon iPhone/iPad. |
| favicon.ico, favicon-32.png | Ikon tab browser. |
| logo.svg, logo-1024.png | File logo asli (untuk dokumen/presentasi). |
