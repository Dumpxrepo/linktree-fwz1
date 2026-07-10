# Linktree-FWZ 🌳

Sebuah aplikasi halaman profil pribadi responsif (*link-in-bio*, seperti Linktree) yang dibuat menggunakan **React**, **Vite**, dan **Tailwind CSS**. Aplikasi ini terintegrasi penuh dengan ekosistem serverless **Cloudflare (Pages, Pages Functions, D1 Database, dan KV Namespace)** untuk menghasilkan website yang super cepat, aman, berkinerja tinggi, dan mudah dikelola tanpa server tradisional.

Proyek ini telah di-deploy dan berjalan secara langsung di Cloudflare Pages:
👉 **[https://linktree-fwz.pages.dev/](https://linktree-fwz.pages.dev/)**

---

## 🖼️ Preview Halaman (Screenshots)

Berikut adalah beberapa tampilan antarmuka dari aplikasi `linktree-fwz`:

### Halaman Utama
![Halaman Utama](https://i.ibb.co.com/45nT2sJ/linktree-utama-ss.png)

### Dashboard - Bagian Advance
![Dashboard Advance](https://i.ibb.co.com/Ng5RXmRD/linktree-dash-advance-ss.png)

### Dashboard - Bagian Tampilan (Design)
![Dashboard Design](https://i.ibb.co.com/qYHc9G6L/linktree-dash-design-ss.png)

### Dashboard - Bagian Link
![Dashboard Links](https://i.ibb.co.com/hSvg50k/linktree-dash-links-ss.png)

### Dashboard - Bagian Info Utama (Basic Info)
![Dashboard Basic Info](https://i.ibb.co.com/Ps7rvJhQ/linktree-dash-profil-ss.png)

### Dashboard - Bagian Penyimpanan (Storage)
![Dashboard Storage](https://i.ibb.co.com/Ps7rvJhQ/linktree-dash-profil-ss.png)

### Halaman Login
![Halaman Login](https://i.ibb.co.com/KzSXS9YQ/linktree-login-ss.jpg)

---

## 📋 Daftar Isi
1. [Tentang Proyek](#-tentang-proyek)
2. [Fitur Utama](#-fitur-utama)
3. [Tech Stack](#%EF%B8%8F-tech-stack)
4. [Cara Menjalankan di Localhost](#-cara-menjalankan-di-localhost)
5. [Konfigurasi Environment Variable (.env & wrangler.toml)](#%EF%B8%8F-konfigurasi-environment-variable--wranglertoml)
6. [Integrasi & Konfigurasi Ranti Storage](#-integrasi--konfigurasi-ranti-storage)
7. [Panduan Deploy ke Cloudflare Pages](#-panduan-deploy--push-ke-cloudflare-pages)
8. [Praktik Terbaik (Best Practices)](#-praktik-terbaik-best-practices)

---

## 📖 Tentang Proyek
`linktree-fwz` adalah solusi *self-hosted link-in-bio* modern yang memanfaatkan arsitektur modern Jamstack dan infrastruktur *Edge Computing* dari Cloudflare. Tidak seperti platform standar yang memiliki batasan fitur, proyek ini memberi Anda kendali penuh atas data, URL, kustomisasi tampilan, dan integrasi penyimpanan eksternal tanpa biaya bulanan server.

---

## ✨ Fitur Utama
- **Desain Premium & Responsif:** Tampilan modern dan dinamis yang dioptimalkan untuk perangkat mobile dan desktop. Didukung oleh transisi halus dari **Framer Motion** dan **GSAP**.
- **Dashboard Kustom Terintegrasi:** Kelola link, tema, profil, dan pantau riwayat penyimpanan langsung dari dashboard admin.
- **Sistem Keamanan Tingkat Lanjut (Security Block):**
  - Autentikasi aman berbasis JWT (menggunakan library `jose`) dan enkripsi sandi menggunakan **Bcrypt**.
  - Proteksi masuk dengan batasan percobaan (Rate Limiting) dan pemblokiran IP sementara (`ip_blocks`).
  - Integrasi **Google reCAPTCHA v3** untuk memfilter bot pada halaman login secara senyap (tanpa teka-teki gambar yang mengganggu).
  - Keamanan sesi menggunakan cookie `HttpOnly` untuk mencegah pencurian token sesi (mitigasi XSS).
- **Optimasi SEO & Indeksasi Mesin Pencari (v2.4):**
  - **Sitemap & Robots Terintegrasi:** Menambahkan [robots.txt](public/robots.txt) dan [sitemap.xml](public/sitemap.xml) dinamis untuk mempercepat perayapan mesin pencari.
  - **Google Site Verification:** Dilengkapi dengan tag meta verifikasi kepemilikan Google Search Console.
  - **Dynamic Noindex Security:** Melindungi rute login dan dashboard agar tidak diindeks oleh bot secara dinamis melalui modifikasi tag meta `robots` di React (`noindex, nofollow` saat admin diakses).
  - **SEO Fallback HTML:** Menambahkan konten fallback statis ramah SEO di dalam `<div id="root">` agar crawler non-JS dapat mengindeks konten profil Fawzi tanpa hambatan.
- **Dukungan Containerization (Docker Support):**
  - Dilengkapi dengan Dockerfile multi-stage dan `docker-compose.yml` untuk mensimulasikan seluruh ekosistem Cloudflare (Vite + Wrangler dev emulator) dalam satu container terisolasi secara lokal.
- **Pengaturan URL Dinamis (Slug Customizer):** Ubah slug halaman login (default: `/lusiapa69`) dan dashboard (default: `/trashxless69`) secara dinamis langsung dari antarmuka admin demi menyembunyikan pintu masuk dashboard Anda.
- **Manajer Penyimpanan Terintegrasi (Drive Ranti Storage):**
  - Hubungkan dashboard Anda ke **Ranti Storage** (`https://ranti-storage.pages.dev/`) untuk menyimpan dokumen atau file penting.
  - Mendukung struktur folder bertingkat (Folder Induk & Sub-folder) dengan opsi proteksi kata sandi folder independen.
  - Enkripsi client-side (PBKDF2/SHA-256) untuk token hapus/restore sebelum disimpan ke server.
  - Clean cleanup: Menghapus folder/sub-folder secara rekursif hingga ke seluruh file di bawahnya dan memperbarui daftar secara real-time.
- **Upload Gambar Fleksibel:** Ganti foto profil atau ikon link menggunakan pengunggah gambar terintegrasi ke ImgBB (melalui CORS proxy backend) atau tautkan langsung URL gambar dari domain mana saja (mendukung format JPEG, PNG, WebP, dan GIF).

---

## 🛠️ Tech Stack
- **Frontend (Client):**
  - **React 19** & **Vite** (bundler super cepat).
  - **Tailwind CSS v4** (styling responsif dan modern).
  - **Framer Motion** & **GSAP** (animasi dan micro-interactions).
  - **Zod** (validasi skema data formulir).
  - **SweetAlert2** (pop-up dialog interaktif).
- **Backend (Serverless):**
  - **Cloudflare Pages Functions** (API endpoints berbasis Javascript di Edge Network).
  - **Cloudflare D1** (Database SQL relasional berbasis SQLite).
  - **Cloudflare KV Namespace** (Penyimpanan Key-Value berkecepatan tinggi untuk Session Management & Rate Limiter).
- **Keamanan (Security):**
  - **bcryptjs** (hashing password).
  - **jose** (generasi dan verifikasi JWT secara native di Cloudflare Workers).
  - **DOMPurify** (sanitasi input HTML dari serangan XSS).

---

## 🚀 Cara Menjalankan di Localhost

Anda dapat menjalankan proyek ini menggunakan dua metode: metode tradisional (Node.js) atau metode modern (Docker).

### Metode A: Menggunakan Node.js Tradisional

#### 1. Clone Repository
```bash
git clone https://github.com/Dumpxrepo/linktree-fwz.git
cd linktree-fwz
```

#### 2. Install Dependensi
```bash
npm install
```

#### 3. Inisialisasi Database & KV Lokal
Terapkan migrasi skema database SQLite lokal Anda dengan perintah berikut:
```bash
npm run db:migrate -- --local
```
*(Opsional)* Jalankan perintah seed untuk memasukkan data awal profil:
```bash
npm run db:seed
```

#### 4. Jalankan Server Pengembangan (Localhost)
```bash
npm run dev
```
Aplikasi Anda akan berjalan di **`http://localhost:8788/`**. Wrangler secara otomatis mensimulasikan D1 Database, KV, dan API endpoints secara lokal.

---

### Metode B: Menggunakan Docker (Recommended)

Pastikan Anda telah menginstal **Docker** dan **Docker Compose** di komputer Anda.

#### 1. Bangun dan Jalankan Container
Cukup jalankan satu perintah berikut di terminal root proyek Anda:
```bash
docker compose up -d --build
```
Perintah ini akan secara otomatis:
1. Menginstal dependensi dan membangun aset produksi frontend (Vite).
2. Memuat environment variables dari file `.env`.
3. Menjalankan emulator Wrangler Pages dev di dalam container.
4. Melakukan bind port lokal `8788`.
5. Melakukan mount volume direktori `.wrangler/` agar database SQLite lokal Anda tetap persisten (data tidak hilang saat container mati).

#### 2. Matikan Container
Untuk mematikan container, jalankan:
```bash
docker compose down
```

---

## ⚙️ Konfigurasi Environment Variable (.env & wrangler.toml)

Aplikasi ini membutuhkan variabel lingkungan tertentu agar dapat berfungsi secara penuh baik di lingkungan lokal maupun produksi.

### A. Konfigurasi File `.env` (Lokal)
Buat salinan file `.env.example` dengan nama `.env` di folder root dan isi nilai-nilainya:

| Variabel | Deskripsi | Cara Mendapatkan / Mengisi |
| :--- | :--- | :--- |
| `JWT_SECRET` | Kunci rahasia untuk enkripsi token sesi JWT. | Isi dengan string acak panjang (minimal 64 karakter). |
| `SESSION_DURATION` | Durasi masa aktif sesi admin dalam detik. | Contoh: `3600` (1 jam). |
| `MAX_LOGIN_ATTEMPTS` | Batas maksimal kegagalan login sebelum diblokir. | Contoh: `5`. |
| `LOCKOUT_DURATION` | Durasi pemblokiran IP dalam detik. | Contoh: `900` (15 menit). |
| `VITE_RECAPTCHA_SITE_KEY` | Kunci publik reCAPTCHA v3 untuk frontend. | Daftar di [Google reCAPTCHA](https://www.google.com/recaptcha/admin/create) > Pilih **v3 Score Based** > Tambahkan domain `localhost` dan `linktree-fwz.pages.dev`. |
| `RECAPTCHA_SECRET_KEY` | Kunci rahasia reCAPTCHA v3 untuk backend. | Didapatkan bersamaan dengan Site Key dari admin reCAPTCHA Google (Sifatnya rahasia, tanpa awalan `VITE_`). |
| `STORAGE_API_URL` | Endpoint API Ranti Storage Anda. | Arahkan ke `https://ranti-storage.pages.dev`. |
| `API_SECRET` | Kunci otentikasi sinkronisasi Ranti Storage. | Dapatkan token sinkronisasi dari dashboard Ranti Storage Anda. |

### B. Konfigurasi `wrangler.toml` (Bindings Produksi)
File [wrangler.toml](wrangler.toml) mendefinisikan sumber daya Cloudflare Pages yang diikat ke aplikasi saat proses deployment:
- **`[vars]`**: Berisi variabel lingkungan global publik (seperti `ENVIRONMENT`, `STORAGE_API_URL`, dll).
- **`[[d1_databases]]`**: Binding database D1 `linktree-me-db`.
- **`[[kv_namespaces]]`**: Binding KV namespace untuk `SESSIONS` dan `RATE_LIMIT`.

> [!WARNING]
> Jangan pernah menulis kunci rahasia seperti `RECAPTCHA_SECRET_KEY` atau `API_SECRET` langsung di file `wrangler.toml` karena file tersebut akan terdorong ke GitHub publik. Masukkan variabel rahasia ini melalui **Cloudflare Pages Dashboard > Settings > Environment Variables**.

---

## 🔗 Integrasi & Konfigurasi Ranti Storage

Aplikasi ini terhubung langsung ke **Ranti Storage** (`https://ranti-storage.pages.dev/`) sebagai manajer penyimpanan eksternal.

### 1. Endpoint Upload (v2.3)
Pengunggahan berkas bertingkat ke Ranti Storage dilakukan melalui tiga alur endpoint:
1. **Inisialisasi (`/api/upload/file/init`):** Mendaftarkan informasi awal file (nama, ukuran, kata sandi folder) dan hash token hapus.
2. **Chunk Upload (`/api/upload/file/:id/chunk`):** Mengunggah file dalam potongan berukuran **4MB** secara berkala (stabil untuk file besar).
3. **Finalisasi (`/api/upload/file/:id/finalize`):** Server menyatukan potongan file menjadi file utuh.

### 2. Format Token & Tanda Tangan HMAC (Proxy Keamanan)
Agar kredensial `API_SECRET` tidak bocor ke browser pengguna, frontend tidak melakukan request ke Ranti Storage secara langsung.
1. Frontend mengirim request ke backend lokal Pages Functions (`/api/storage-proxy/*`).
2. Backend menandatangani request tersebut secara dinamis menggunakan kunci rahasia HMAC-SHA256:
   `Authorization: Ranti-v1 <timestamp>.<signature>`
3. Cloudflare Pages meneruskan request terenkripsi tersebut ke API Ranti Storage.

### 3. Konfigurasi Domain yang Diizinkan (ALLOWED_DOMAINS)
Agar proses upload dari domain Anda disetujui oleh Ranti Storage:
- Anda **wajib** mendaftarkan domain Anda (`https://linktree-fwz.pages.dev`) ke dalam variabel `ALLOWED_DOMAINS` di dashboard environment variable proyek Ranti Storage Anda. Jika tidak, request akan diblokir dengan kode status **403 Forbidden**.

---

## ☁️ Panduan Deploy ke Cloudflare Pages

### Metode A: Melalui Integrasi Git (Otomatis & Direkomendasikan)
Hubungkan repository GitHub Anda ke Cloudflare Pages. Setiap kali Anda melakukan push ke branch `main`, Cloudflare akan otomatis membangun dan merilis situs Anda:
```bash
git add .
git commit -m "feat: add Docker and update SEO metadata"
git push origin main
```

### Metode B: Melalui Wrangler CLI (Deploy Manual)
Untuk mendeploy hasil kompilasi lokal secara langsung menggunakan terminal:
1. **Build Aplikasi:**
   ```bash
   npm run build
   ```
2. **Deploy via Wrangler:**
   ```bash
   npx wrangler pages deploy dist --project-name=linktree-fwz --branch=main
   ```
3. **Terapkan Migrasi Database Produksi:**
   ```bash
   npm run db:migrate
   ```

---

## 🛡️ Praktik Terbaik (Best Practices)
- **Rotasi Kredensial:** Bedakan Site Key reCAPTCHA, JWT Secret, dan password salt antara lingkungan lokal (development) dan produksi (production).
- **Masa Tenggang Sinkronisasi (Grace Period):**
  Database Cloudflare D1 & R2 menggunakan sistem replikasi terdistribusi yang memiliki jeda waktu propagasi (propagation delay). Riwayat lokal (`storageHistory`) diatur untuk mengabaikan pemeriksaan keberadaan file server selama **3 menit pertama** setelah unggah untuk menghindari terhapusnya data riwayat lokal secara tidak sengaja akibat proses sinkronisasi reaktif yang terlalu cepat.
- **Pembersihan Bersih (Clean Cleanup):**
  Saat menghapus subfolder di Drive Ranti Storage melalui panel System Control, sistem secara rekursif akan menghapus semua file di bawahnya dari database dan storage. Pastikan untuk selalu mencadangkan `deleteToken` dan `restoreToken` penting Anda.
- **Optimasi Gambar:**
  Sebelum mengunggah gambar profil, gunakan format **WebP** dengan dimensi maksimal 1200x1200px untuk menjaga ukuran file tetap kecil (< 1MB) demi kecepatan akses halaman profil yang maksimal bagi pengunjung Anda.

---

*Dibuat dengan 💚 untuk performa web terbaik menggunakan Cloudflare Serverless Ecosystem.*
