# Catatan Perbaikan Naskah (Before-After)

Naskah sumber: `naskah-mentah.md`. Hasil: `hasil.tex` dan `hasil.pdf`.
Total ada 14 perbaikan yang dikelompokkan dalam 5 kategori.

## A. Struktur dan Template

| No | Sebelum | Sesudah | Alasan |
| --- | --- | --- | --- |
| 1 | `judul: sistem MONITORING tekanan darah ...` | `Sistem Monitoring Tekanan Darah Berbasis Web untuk Puskesmas` | Kapitalisasi judul harus seragam (Title Case) |
| 2 | Judul bagian campur huruf: `1. pendahuluan`, `2. METODE`, `3. hasil` | `\section{Pendahuluan}`, `\section{Metode}`, dan seterusnya | Penomoran dan gaya judul bagian dibuat otomatis oleh template |
| 9 | Label bawaan template berbahasa Inggris (Fig., TABLE, References) | Gambar, Tabel, Abstrak, Kata Kunci, Daftar Pustaka | Naskah berbahasa Indonesia |
| 10 | Tidak ada kata kunci | Tiga kata kunci ditambahkan | Wajib ada di template IEEE |

## B. Gambar, Tabel, dan Persamaan

| No | Sebelum | Sesudah | Alasan |
| --- | --- | --- | --- |
| 3 | `Gambar 1 dibawah ini` dan gambar berupa catatan teks | Diagram TikZ dengan `\label{fig:alur}` dan rujukan `Gambar~\ref{fig:alur}` | Nomor gambar otomatis, posisi gambar bisa berpindah sehingga frasa "di bawah ini" tidak boleh dipakai |
| 4 | `Tabel 1. hasil pengujian` diketik manual dengan pemisah `\|` | Lingkungan `table` dengan `booktabs`, caption di atas tabel | Nomor otomatis dan gaya tabel sesuai IEEE |
| 5 | Isi tabel `berhasil` dan `Berhasil` campur | `Berhasil` seragam | Konsistensi kapitalisasi |
| 6 | `MAP = DBP + 1/3 x (SBP - DBP)` sebagai teks biasa | Lingkungan `equation` bernomor dan dirujuk dengan `\eqref` | Rumus harus ditulis sebagai persamaan matematis |

## C. Satuan dan Tata Tulis

| No | Sebelum | Sesudah | Alasan |
| --- | --- | --- | --- |
| 7 | `230ms`, `120ms`, `310ms`, tetapi `230 ms` di baris lain | `\SI{230}{\milli\second}` untuk semua nilai | Spasi antara angka dan satuan harus konsisten |
| 8 | `server.Hasil` | `server. Hasil` | Spasi setelah titik hilang |
| 11 | `rata rata`, `waktu respon`, `dibawah` | `rata-rata`, `waktu respons`, `di bawah` | Ejaan sesuai KBBI dan PUEBI |

## D. Sitasi dan Daftar Pustaka

| No | Sebelum | Sesudah | Alasan |
| --- | --- | --- | --- |
| 12 | Sitasi campur: `(Kemenkes, 2019)`, `(Hevner et al 2004)`, dan `[2]` | Semua memakai `\cite{}` gaya IEEE bernomor | Satu naskah hanya boleh memakai satu gaya sitasi |
| 13 | `[1] Hevner, design science ..., MIS quarterly 2004` | Entri BibTeX lengkap: empat penulis, volume 28, nomor 1, halaman 75 sampai 105, DOI | Referensi tidak lengkap dan nama penulis kurang |
| 14 | `Kemenkes 2019, hasil riskesdas` tanpa nomor | Entri `@techreport`: Laporan Nasional Riskesdas 2018, Kementerian Kesehatan RI, 2019 | Referensi tanpa judul resmi, penerbit, dan nomor urut |

## E. Catatan untuk Penulis (tidak diubah oleh layout editor)

- Rujukan [2] Peffers dipakai untuk kalimat "pemantauan rutin penting dilakukan", padahal isinya tentang metodologi DSR. Penulis perlu mengganti dengan sumber klinis yang sesuai.
- Kesimpulan hanya satu kalimat dan tidak menjawab tujuan penelitian. Ini masalah substansi, jadi cukup diberi catatan ke editor dan tidak diubah sendiri.
- Penulis dan afiliasi masih fiktif. Data asli diambil dari metadata submission di OJS.
