# Tunas360 · Taska Little Kids Iman

Sistem pemantauan perkembangan dan kesihatan awal kanak-kanak (2 bulan hingga 5 tahun) dengan tiga akaun: pengusaha, guru dan ibu bapa.

Dibangunkan oleh **Ir. Ts. Dr. Muhammad Hafiz HASSAN**, Universiti Sains Malaysia.

## Kandungan folder

| Fail | Kegunaan |
|---|---|
| `index.html` | Aplikasi penuh |
| `config.js` | Tetapan Firebase (kosong = data dalam peranti sahaja) |
| `manifest.webmanifest`, `sw.js` | Supaya app boleh dipasang di skrin utama telefon dan dibuka walaupun talian lemah |
| `usm-apex.png` | Logo USM APEX |
| `icons/` | Ikon app untuk Android dan iPhone |
| `firestore.rules` | Peraturan pangkalan data Firebase (jika guna Firebase) |

## 1. Muat naik ke GitHub

1. Log masuk ke GitHub (akaun `mhh-ppkm`) dan tekan **New repository**. Namakan `tunas360`, pilih **Public**, tekan **Create repository**.
2. Tekan **uploading an existing file**. Seret **semua** fail dan folder `icons` dari folder ini ke halaman itu. Tekan **Commit changes**.
3. Pergi ke **Settings → Pages**. Di bawah **Branch**, pilih `main` dan folder `/ (root)`, kemudian tekan **Save**.
4. Tunggu 1 hingga 2 minit. App boleh dibuka di `https://mhh-ppkm.github.io/tunas360/`.

Untuk kemas kini kemudian, muat naik semula fail yang berubah sahaja. Telefon yang sudah memasang app akan menerima versi baharu apabila app dibuka semula dengan talian internet.

## 2. Dua mod data

**Mod "Peranti ini" (lalai, tanpa tetapan).** Data disimpan dalam pelayar telefon masing-masing. Sesuai untuk demo dan latihan. Catatan guru di telefon guru **tidak** sampai ke telefon ibu bapa dalam mod ini.

**Mod "Langsung" (Firebase).** Data dikongsi serta-merta antara pengusaha, guru dan ibu bapa. Ini mod yang diperlukan untuk penggunaan sebenar di taska.

## 3. Sambungkan Firebase (percuma, pelan Spark)

1. Buka <https://console.firebase.google.com>, tekan **Add project**, namakan `tunas360` dan siapkan.
2. Di halaman projek, tekan ikon **Web (`</>`)**, namakan app `Tunas360`, tekan **Register app**. Salin nilai `firebaseConfig` yang dipaparkan.
3. Buka `config.js` dan tampal nilai itu ke dalam `window.TUNAS_FIREBASE`, contohnya:
   ```js
   window.TUNAS_FIREBASE = {
     apiKey: "AIza...",
     authDomain: "tunas360.firebaseapp.com",
     projectId: "tunas360",
     storageBucket: "tunas360.appspot.com",
     messagingSenderId: "123456789",
     appId: "1:123456789:web:abc123"
   };
   ```
4. Dalam Firebase Console, pergi ke **Build → Firestore Database → Create database**. Pilih lokasi `asia-southeast1 (Singapore)` dan **Start in production mode**.
5. Buka tab **Rules**, padam semua, tampal kandungan `firestore.rules`, tekan **Publish**.
6. Muat naik `config.js` yang baharu ke GitHub.
7. Buka app, log masuk sebagai pengusaha, pergi ke **Tetapan** dan tekan **Muatkan data contoh** jika mahu data Little Kids Iman untuk latihan.

> **Amaran keselamatan.** Peraturan dalam `firestore.rules` membenarkan sesiapa yang ada pautan app membaca dan menulis data. Ia sesuai untuk percubaan. Sebelum menyimpan data sebenar kanak-kanak, tambah Firebase Authentication dan ketatkan peraturan. Jangan simpan nombor MyKid atau kad pengenalan.

## 4. Akaun contoh

Tekan **Guna** pada kotak **Akaun contoh** di skrin log masuk untuk mengisi tanpa menaip.

| Akaun | Nama pengguna | Kata laluan |
|---|---|---|
| Pengusaha | pengusaha | TUNAS-2026 |
| Ustazah Nur Aina (Prasekolah) | aina | 1111 |
| Cikgu Siti Mariam (Prasekolah) | mariam | 2222 |
| Cikgu Farhana (Todler) | farhana | 3333 |
| Cikgu Nabilah (Todler) | nabilah | 4444 |
| Cikgu Rosmah (Bayi) | rosmah | 5555 |
| Ibu bapa | kod anak, contoh `IMAN01` | 4 digit akhir telefon, contoh `1122` |

Selepas latihan: log masuk sebagai pengusaha → **Tetapan** → tukar kata laluan pengusaha dan tekan **Sembunyikan senarai akaun demo**.

## 5. Pasang di telefon

- **Android (Chrome):** buka pautan, tekan menu ⋮ → **Install app** atau **Tambah ke skrin utama**.
- **iPhone (Safari):** buka pautan, tekan butang Kongsi → **Tambah ke Skrin Utama**.

## 6. Salinan data

Pengusaha → **Tetapan → Data**:
- **Muat turun salinan** menyimpan semua data sebagai fail `.json`.
- **Pulihkan salinan** memasukkan semula fail itu (contohnya ke telefon lain, atau dari mod Peranti ke Firebase).
- **Set semula ke data contoh** (mod Peranti sahaja) memadam data peranti dan memuatkan semula 20 anak contoh.
