# Checklist Quality Control Naskah Sebelum Terbit

Dipakai setiap kali selesai melakukan layout satu naskah.

## 1. Kesesuaian Template
- [ ] Template dan class sesuai jurnal tujuan, tidak ada paket yang mengubah margin atau font
- [ ] Judul memakai kapitalisasi sesuai gaya jurnal
- [ ] Nama, afiliasi, dan email semua penulis lengkap dan sama dengan data submission di OJS
- [ ] Abstrak dalam batas kata yang ditentukan, kata kunci 3 sampai 6

## 2. Struktur dan Isi
- [ ] Urutan bagian sesuai pedoman (Pendahuluan, Metode, Hasil, Pembahasan, Kesimpulan)
- [ ] Nomor bagian, gambar, tabel, dan persamaan dibuat otomatis, bukan diketik manual
- [ ] Semua gambar dan tabel dirujuk di teks dan muncul setelah rujukan pertamanya
- [ ] Judul tabel di atas tabel, judul gambar di bawah gambar
- [ ] Gambar tajam (vektor atau minimal 300 dpi) dan teks di dalamnya terbaca

## 3. Sitasi dan Referensi
- [ ] Gaya sitasi seragam (hanya IEEE atau hanya APA, tidak campur)
- [ ] Setiap sitasi di teks ada di daftar pustaka, dan sebaliknya
- [ ] Setiap referensi lengkap: penulis, judul, nama jurnal, volume, nomor, halaman, tahun
- [ ] DOI dicek aktif lewat doi.org atau Crossref
- [ ] Tidak ada warning "Citation undefined" di log compile

## 4. Tata Tulis
- [ ] Spasi antara angka dan satuan (230 ms, bukan 230ms)
- [ ] Istilah asing dicetak miring sesuai pedoman jurnal
- [ ] Ejaan dan tanda baca dicek, termasuk spasi setelah titik

## 5. Hasil Akhir
- [ ] Compile bersih tanpa error, warning overfull box diperiksa
- [ ] Jumlah halaman sesuai batas jurnal
- [ ] PDF final dicek font ter-embed (`pdffonts main.pdf`)
- [ ] Metadata artikel di OJS (judul, abstrak, kata kunci, referensi) sama dengan PDF
