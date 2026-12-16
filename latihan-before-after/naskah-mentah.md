# Naskah Mentah untuk Latihan Layout (sengaja dibuat berantakan)

Tugas: ubah naskah ini menjadi `hasil.tex` dengan template IEEE yang rapi.
Catat setiap kesalahan yang kamu perbaiki di `catatan-perbaikan.md`.
Kesalahan yang sengaja ditanam: kapitalisasi judul tidak konsisten, satuan
tanpa spasi, nomor tabel dan gambar ditulis manual, sitasi campur gaya APA
dan IEEE, referensi tidak lengkap, dan persamaan ditulis sebagai teks biasa.

---

judul: sistem MONITORING tekanan darah berbasis web untuk puskesmas

Penulis: [nama fiktif 1], [nama fiktif 2]

ABSTRAK - Penelitian ini membangun sistem monitoring tekanan darah. Data diambil dari tensimeter digital lalu dikirim ke server.Hasil pengujian menunjukkan sistem berjalan baik dengan waktu respon rata rata 230ms.

1. pendahuluan
Hipertensi masih menjadi masalah kesehatan (Kemenkes, 2019). Menurut [2] pemantauan rutin penting dilakukan. Sistem informasi kesehatan dapat membantu pencatatan data pasien (Hevner et al 2004).

2. METODE
Penelitian menggunakan metode design science research [1]. Tahapan dapat dilihat pada Gambar 1 dibawah ini.
(Gambar 1 : alur penelitian - tempatkan diagram 4 kotak: Identifikasi Masalah -> Desain -> Implementasi -> Evaluasi)

Rumus MAP yang digunakan adalah MAP = DBP + 1/3 x (SBP - DBP)

3. hasil
Tabel 1. hasil pengujian
Skenario | jumlah request | waktu respon | status
login | 100 | 120ms | berhasil
kirim data | 100 | 230 ms | berhasil
lihat grafik | 100 | 310ms | Berhasil

4. Kesimpulan
sistem berhasil dibangun dan dapat digunakan

Daftar Pustaka
[1] Hevner, design science in information systems research, MIS quarterly 2004
[2] Peffers K. et al (2007). A Design Science Research Methodology for Information Systems Research. Journal of Management Information Systems
Kemenkes 2019, hasil riskesdas
