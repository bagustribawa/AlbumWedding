# Kamera Tamu Pernikahan: Panduan Setup

## 1. Firebase (gratis, tanpa kartu)
1. Buka console.firebase.google.com, buat project baru (Spark/gratis).
2. **Build > Authentication > Sign-in method**: aktifkan **Anonymous** dan **Google**.
3. **Authentication > Settings > Authorized domains**: tambahkan `USERNAME.github.io`.
4. **Build > Firestore Database > Create database** (production mode, lokasi `asia-southeast2` Jakarta).
5. Tab **Rules**: tempel isi `firestore.rules`, ganti `emailanda@gmail.com` dengan email Google Anda, lalu **Publish**.
6. **Project settings > Your apps > Web (</>)**: daftarkan app, salin config ke `firebase-config.js`. Isi juga `ADMIN_EMAIL`, `EVENT_TITLE`, dan `SALT`.

## 2. GitHub Pages
1. Buat repo baru, upload semua file (`index.html`, `admin.html`, `firebase-config.js`).
2. **Settings > Pages > Deploy from branch > main / root**.
3. Link tamu: `https://USERNAME.github.io/NAMA-REPO/`. Link admin: tambahkan `admin.html`.

## 3. QR
Buat QR dari link tamu (misalnya di qr-code-generator.com atau canva.com), cetak, lalu taruh di meja tamu.

## 4. Tes sebelum hari-H (wajib)
- Foto 20 kali, pastikan counter berhenti di 0 dan tombol mati.
- Refresh dan masuk lagi dengan nama + PIN yang sama: sisa jatah harus tetap 0.
- Coba nama lain di HP yang sama: harus tetap terblokir (batas per perangkat).
- Buka `admin.html`, masuk dengan Google, pastikan foto muncul dan ZIP bisa diunduh.

## Catatan
- Foto disimpan terkompresi (maks. 1280 px) langsung di Firestore. Kuota gratis: 1 GiB data, 50 ribu baca dan 20 ribu tulis per hari. Perkiraan acara 150 tamu cukup.
- Unduh ZIP sekali saja setelah acara (membaca semua foto sekali). Unduhan dibagi per 120 foto agar tidak berat.
- Batasan: tanpa server, jatah bisa diakali oleh orang yang menghapus data browser lalu memakai nama baru. Untuk tamu pernikahan, risikonya kecil.
