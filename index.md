# Kebijakan Privasi Gauta AI

**Kebijakan Privasi Gauta AI** — diperbarui 28 November 2026.

Gauta AI ("aplikasi") membantu siswa memahami soal pelajaran. Kami tidak mewajibkan pembuatan akun dan saat ini tidak menampilkan iklan. Untuk mengukur jumlah instalasi dan performa aplikasi pada rilis Android, aplikasi menggunakan Google Firebase Analytics dan penghitung instalasi unik di Firebase Realtime Database.

**Data yang diproses**
- **Foto soal / halaman PDF** yang kamu ambil atau pilih, **teks soal** yang kamu ketik, **pesan chat**, dan **suara dari mikrofon** saat memakai Guru Live dikirim langsung dari HP ke **Google Gemini API** (Google LLC) untuk diproses, melalui koneksi terenkripsi (TLS). Pemrosesan oleh Google tunduk pada ketentuan dan kebijakan privasi Google (policies.google.com/privacy).
- **Analitik & penghitung instalasi (Android)**: Pada build rilis Android, Gauta AI menggunakan **Google Firebase Analytics** (yang dapat mengakses Android Advertising ID dan sinyal penggunaan aplikasi sesuai pengaturan perangkat) serta mencatat instalasi unik satu kali menggunakan hash satu arah SHA-256 dari Android ID, versi aplikasi, dan stempel waktu ke **Firebase Realtime Database** melalui HTTPS. Data ini hanya digunakan untuk analitik dan penghitung total unduhan, dan tidak pernah menyertakan foto soal, suara, transkrip, atau API key kamu.
- Pembacaan teks offline (ML Kit OCR) dan pengecekan jawaban lokal berjalan di HP.
- **Riwayat belajar** (soal, jawaban, chat, skor skenario, laporan jawaban) dan foto soal yang dikompres disimpan **hanya di HP** (penyimpanan privat aplikasi). API key tidak ikut dicadangkan ke cloud.
- **API key Gemini** yang kamu masukkan disimpan terenkripsi (Android Keystore) hanya di HP dan hanya dikirim ke Google.
- **Laporan jawaban** disimpan di HP. Hanya jika kamu memilih "Kirim lewat email", isinya dikirim lewat aplikasi email-mu ke alamat dukungan kami.

**Izin**: Kamera (foto soal), Mikrofon (Guru Live, hanya saat kamu menyalakan mic), Internet.

**Penghapusan**: hapus riwayat di aplikasi, atau hapus data/uninstall aplikasi untuk menghapus semua data lokal. Kami tidak menyimpan riwayat belajarmu di server kami.

**Anak-anak**: aplikasi ditujukan untuk pelajar berusia 13 tahun ke atas; kami tidak meminta nama, email, atau akun.

**Kontak**: rhemaaisupport@gmail.com. Perubahan kebijakan akan diumumkan di halaman ini.
