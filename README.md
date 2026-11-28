# SiPoktan - Aplikasi Manajemen Kelompok Tani & Distribusi Pupuk

## Akun Login Default
- **Username**: `kaisimuhammad`
- **Password**: `hokagepertama`
- **Role**: Admin Utama

Tersedia juga akun Agen Lapangan (`agen1` / `agen123`) untuk simulasi peran agen.

## Memasang di HP

Aplikasi ini adalah PWA (Progressive Web App). Agar bisa dipasang dan fitur offline aktif, aplikasi harus dibuka melalui alamat **HTTPS**. Membuka `index.html` langsung dari file ZIP atau `file://` tidak mendukung pemasangan PWA.

### Publikasikan gratis dengan Netlify
1. Ekstrak seluruh isi ZIP. Pastikan `index.html`, `manifest.webmanifest`, `sw.js`, dan folder `icons` tetap berada bersama.
2. Buka **https://app.netlify.com/drop** lalu unggah folder hasil ekstrak.
3. Buka alamat HTTPS Netlify yang diberikan dari browser HP.
4. **Android (Chrome):** ketuk menu ⋮ lalu pilih **Instal aplikasi** atau **Tambahkan ke layar utama**.
5. **iPhone/iPad (Safari):** ketuk tombol Bagikan lalu pilih **Tambahkan ke Layar Utama**.

Setelah halaman dibuka sekali saat online, berkas aplikasi dan sumber daya CDN yang berhasil dimuat akan disimpan untuk penggunaan offline. Pemindaian KTP Gemini AI tetap memerlukan internet dan API key.

## Impor Excel dengan pemetaan AI

Di menu **Master Data**, pilih file `.xlsx`, `.xls`, atau `.csv`. Jika API key Gemini sudah diisi di Pengaturan, AI akan mencocokkan judul kolom yang tidak baku (misalnya "Nama Anggota" atau "Urea Tahap I") dengan field Master Data. AI menerima judul kolom saja; nilai baris, NIK, dan data anggota tidak dikirim. Tanpa API key, aplikasi tetap mencoba mengenali judul umum secara otomatis. Simpan kolom NIK sebagai teks di Excel agar seluruh 16 digit tetap utuh.
