# Weather Clock Studio V5

## Isi
- Jam digital WIB dan cuaca Surabaya dari Open-Meteo.
- Prakiraan 24 jam dan 7 hari, radar hujan, serta tautan pencarian CCTV publik.
- Redup otomatis saat data cuaca menunjukkan hujan.
- Buku catatan cuaca tersimpan lokal di perangkat.
- PWA dengan service worker dan ikon.
- Komunitas: nama panggilan dan negara hanya ditampilkan setelah pengguna menyetujui checkbox.

## Aktifkan website (GitHub Pages)
1. Buka tab **Settings** repository.
2. Pilih **Pages** pada menu kiri.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch **main** dan folder **/(root)**, lalu tekan **Save**.
5. Tunggu proses selesai. Alamat situs: https://devafangky.github.io/weather-clock-studio-v5/

## Aktifkan komunitas online (Firebase)
1. Buat project di https://console.firebase.google.com/
2. Tambahkan aplikasi Web, lalu salin konfigurasi ke file `firebase-config.js`.
3. Authentication → Sign-in method → aktifkan **Anonymous**.
4. Firestore Database → Create database.
5. Buka Rules, salin isi file `firestore.rules`, lalu **Publish**.
6. Commit file `firebase-config.js` yang sudah diisi ke GitHub. Jangan pernah memasukkan private service-account key.

Hitungan anggota dan sesi online baru aktif setelah Firebase dikonfigurasi. Sesi online merupakan perkiraan berdasarkan aktivitas 2 menit terakhir. Nama panggilan dan negara hanya ditampilkan jika pengguna mencentang persetujuan.

## Catatan
- PWA harus dibuka lewat HTTPS, bukan file://.
- Cuaca, radar, dan tautan CCTV memerlukan internet dan layanan pihak ketiga. Tautan CCTV bukan jaminan siaran langsung.
- Redup otomatis adalah perkiraan berdasarkan data API, bukan sensor hujan fisik.
- Buku catatan tersimpan di browser/perangkat masing-masing.
- Jangan memasukkan service-account key atau rahasia server ke repository publik.
