PsychReport V4 — prototipe offline

ISI
- index.html: aplikasi web
- manifest.webmanifest: metadata instalasi PWA
- sw.js: cache shell aplikasi untuk penggunaan offline setelah kunjungan pertama

FITUR SAAT INI
- Database lokal IndexedDB; isi database disimpan sebagai ciphertext AES-256-GCM.
- Kunci diturunkan dari kata sandi dengan PBKDF2-HMAC-SHA-256 (310.000 iterasi).
- Modul peserta, dokumentasi konseling, dan dokumentasi internal MHCU.
- Ekspor dan pemulihan file .prbackup terenkripsi.
- Kunci otomatis setelah 5 menit tanpa aktivitas.
- Pratinjau cetak browser / Save as PDF.

PENTING
Ini prototipe, bukan aplikasi yang sudah diaudit keamanannya. Jangan gunakan data klien asli sebelum pengujian keamanan, privasi, retensi, pemulihan, dan kepatuhan profesi/hukum dilakukan. Tidak ada sinkronisasi otomatis antarperangkat. Setiap perangkat memiliki database lokal sendiri.

CARA MENJALANKAN DI WINDOWS
1. Ekstrak ZIP.
2. Untuk uji coba saja, buka index.html di browser. Web Crypto/IndexedDB dapat dibatasi jika dibuka sebagai file://.
3. Untuk pemakaian PWA dan offline yang lebih konsisten, host folder ini melalui HTTPS (misalnya hosting statis privat/terkontrol), buka URL di Edge/Chrome, lalu instal sebagai aplikasi. HTTPS hanya menyajikan kode; data tetap lokal di browser jika tidak ditambahkan layanan backend/telemetri.
4. Jangan mengaktifkan analytics atau skrip pihak ketiga.

CARA MENJALANKAN DI IPHONE
1. Publikasikan folder melalui HTTPS.
2. Buka URL menggunakan Safari, tunggu aplikasi selesai dimuat saat online.
3. Share > Add to Home Screen.
4. Buka dari ikon layar utama; lakukan uji offline dan uji backup/restore.

PINDAH DATA ANTARPERANGKAT
1. Pada perangkat sumber, buka PsychReport > Backup > Ekspor .prbackup.
2. Pindahkan file melalui media lokal/terenkripsi yang aman.
3. Pada perangkat tujuan, buka aplikasi, buat brankas baru bila belum ada.
4. Masuk ke Backup > pilih file > masukkan kata sandi backup > Pulihkan.
5. Pemulihan mengganti isi brankas perangkat tujuan. Buat backup dulu sebelum restore.

BATASAN VERSI INI
- Tidak ada sinkronisasi otomatis atau merge data.
- Belum ada penghapusan selektif/retensi otomatis, audit log, role management, atau prosedur insiden.
- Penguncian otomatis adalah perlindungan antarmuka; belum merupakan jaminan menghapus seluruh data dari memori perangkat.
- Hasil MHCU yang dihasilkan adalah catatan internal sederhana, bukan laporan peserta final tervalidasi.
- Pengamanan file PDF hasil cetak/unduhan bergantung pada pengaturan perangkat dan lokasi penyimpanan.
- Performa KDF dan persistensi IndexedDB iOS harus diuji di perangkat aktual.
