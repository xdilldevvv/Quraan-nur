# QURAN NUR — Website

Website Al-Qur'an dan pendamping ibadah harian. Versi ini ditujukan untuk dijalankan di browser terlebih dahulu (HP, tablet, dan komputer). Belum perlu membuat APK atau memasang Android Studio.

## Cara melihat website di HP
1. Ekstrak ZIP ini.
2. Untuk uji cepat, buka `index.html` dari browser/file manager. Beberapa fitur API memerlukan koneksi internet dan mungkin perlu dijalankan melalui hosting HTTPS.
3. Untuk mendapatkan link publik, unggah folder `quran-nur` ke GitHub lalu import repository ke Vercel.

## Deploy ke Vercel dari HP
1. Buat repository baru di GitHub.
2. Unggah semua isi folder `quran-nur` ke repository (pastikan `index.html`, `app.js`, `style.css`, `manifest.webmanifest`, `sw.js`, dan `icon.svg` berada di root repository).
3. Buka Vercel dan pilih **Add New → Project**, lalu import repository tadi.
4. Pilih Framework Preset **Other**. Biarkan Build Command kosong dan Output Directory isi `.` (titik).
5. Tekan **Deploy**. Setelah selesai, Vercel memberikan alamat website `*.vercel.app`.

## Fitur yang tersedia
- Daftar 114 surah dari Al-Qur'an Cloud API.
- Teks Arab dan terjemahan Indonesia untuk ayat.
- Pencarian surah, navigasi surah sebelumnya/berikutnya, dan bookmark ayat.
- Simpan posisi bacaan terakhir di perangkat.
- Jadwal salat berdasarkan lokasi setelah pengguna memberi izin.
- Perhitungan arah kiblat dan dukungan sensor kompas perangkat.
- Tasbih digital dengan hitungan yang tersimpan di perangkat.
- Doa harian dan daftar awal Asmaul Husna.
- Tema gelap, layout responsif, dan PWA/service worker dasar.

## Catatan penting sebelum dipublikasikan
- Data surah/ayat menggunakan `https://api.alquran.cloud/v1/`.
- Jadwal salat menggunakan `https://api.aladhan.com/v1/`.
- Lokasi hanya diminta setelah pengguna menekan tombol lokasi.
- Bookmark, posisi bacaan, tema, dan hitungan tasbih tersimpan lokal di browser/perangkat; belum tersinkron antarperangkat.
- Tombol login masih placeholder dan belum terhubung ke Supabase.
- Audio murottal lengkap, daftar 30 juz, katalog 99 Asmaul Husna yang tervalidasi, notifikasi azan, dan mode offline penuh belum selesai. Verifikasi teks Arab, terjemahan, doa, sumber, dan metode jadwal salat sebelum rilis publik.
- Untuk fitur arah kiblat, hasil kompas dapat dipengaruhi sensor dan kalibrasi perangkat. Cocokkan dengan penanda kiblat setempat.

## Keamanan
Tidak ada API key rahasia yang perlu dimasukkan untuk fitur dasar versi ini. Jangan pernah menaruh secret key Supabase atau API berbayar di file JavaScript yang dikirim ke browser.
