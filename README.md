# Portofolio LaTeX: Typesetting Naskah Ilmiah

Portofolio ini menunjukkan kemampuan typesetting dan formatting naskah ilmiah
dengan LaTeX, manajemen referensi dengan BibTeX, dan ketelitian dalam
pemeriksaan naskah. Disiapkan oleh **Muhamad Ivan Fadilah** untuk posisi
Tenaga Lepas Harian (TLH) Unit Jurnal, Direktorat PPM Telkom University.

## Isi Repositori

| File | Isi |
| --- | --- |
| `main.tex` | Artikel 2 halaman template IEEE Conference, diringkas dari tesis S2 Flowbeat dengan hasil uji asli: diagram TikZ, tiga tabel booktabs, persamaan bernomor, siunitx, rujukan silang |
| `references.bib` | Enam referensi BibTeX (artikel jurnal, prosiding, disertasi, buku), DOI sudah dicek |
| `main.pdf` | Hasil compile |
| `latihan-before-after/` | Naskah mentah berantakan, hasil layout ke template IEEE (`hasil.tex`, `hasil.pdf`), `latihan.bib`, dan catatan 14 perbaikan |
| `docs/` | PRD portofolio, alur kerja layout naskah, dan checklist QC |

## Cara Compile

**Overleaf:** New Project, Upload Project, pilih file ZIP ini. Compiler pdfLaTeX. Untuk melihat hasil latihan, buka Menu lalu ubah Main document ke `latihan-before-after/hasil.tex`.

**Lokal:**

```bash
latexmk -pdf main.tex
```

## Status Portofolio

| Bagian | Status |
| --- | --- |
| Artikel contoh `main.tex` dengan data asli tesis | Selesai |
| Daftar pustaka `references.bib` | Selesai |
| Latihan before-after dan catatan perbaikan | Selesai |
| Checklist QC, PRD, alur kerja | Selesai |
| Upload ke Overleaf dan link view-only | Dikerjakan pemilik |
| Push ke GitHub | Dikerjakan pemilik |

## Kemampuan yang Ditunjukkan

- Struktur naskah sesuai template penerbit (IEEEtran)
- Sitasi otomatis gaya IEEE dan daftar pustaka dari BibTeX
- Gambar vektor dengan TikZ tanpa file gambar eksternal
- Tabel profesional (booktabs, multirow)
- Persamaan bernomor dan rujukan silang otomatis (`\label`, `\ref`, `\eqref`)
- Pemeriksaan kualitas naskah (lihat `docs/CHECKLIST_QC.md`)

Kontak: muhammadivan174@gmail.com | github.com/muhamadivan1
