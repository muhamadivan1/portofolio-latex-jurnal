# Panduan GitHub: portofolio-latex-jurnal

## Langkah 0: Buat repositori kosong
Buka https://github.com/new, isi nama `portofolio-latex-jurnal`, pilih Public,
JANGAN centang "Add a README". Klik Create repository.

## Langkah 1: Semua commit sampai push (copas sekali)
Ekstrak ZIP, buka terminal di dalam folder `portofolio-latex-jurnal`, lalu jalankan:

```bash
git init
git config user.name "muhamadivan1"
git config user.email "muhammadivan174@gmail.com"
git branch -M main

git add .gitignore
git commit -m "chore: tambah .gitignore untuk file sementara LaTeX"

git add references.bib
git commit -m "feat(bib): tambah 6 referensi BibTeX ber-DOI"

git add main.tex
git commit -m "feat(paper): tambah artikel contoh template IEEE conference"

git add main.pdf
git commit -m "build: tambah hasil compile main.pdf"

git add latihan-before-after/naskah-mentah.md
git commit -m "docs(latihan): tambah naskah mentah untuk latihan before-after"

git add latihan-before-after/latihan.bib
git commit -m "feat(latihan): tambah referensi BibTeX latihan"

git add latihan-before-after/hasil.tex
git commit -m "feat(latihan): layout naskah mentah ke template IEEE"

git add latihan-before-after/hasil.pdf
git commit -m "build(latihan): tambah PDF hasil layout"

git add latihan-before-after/catatan-perbaikan.md
git commit -m "docs(latihan): catat 14 perbaikan naskah"

git add docs/PRD.md
git commit -m "docs: tambah PRD portofolio"

git add docs/ALUR_KERJA.md
git commit -m "docs: tambah alur kerja layout naskah dan arsitektur proyek"

git add docs/CHECKLIST_QC.md
git commit -m "docs: tambah checklist quality control naskah"

git add PANDUAN_GITHUB.md
git commit -m "docs: tambah panduan GitHub"

git add README.md
git commit -m "docs: tambah README portofolio"

git remote add origin https://github.com/muhamadivan1/portofolio-latex-jurnal.git
git push -u origin main
```

Saat diminta password, pakai Personal Access Token (Settings, Developer settings,
Personal access tokens), bukan password akun.

## Langkah 2: Tambahkan dokumen portofolio PDF (copas sekali)

```bash
git add portofolio-pdf/portofolio.tex
git commit -m "feat(portofolio): tambah sumber LaTeX dokumen portofolio"

git add portofolio-pdf/portofolio.pdf
git commit -m "build(portofolio): tambah PDF dokumen portofolio"

git add PANDUAN_GITHUB.md
git commit -m "docs: tambah langkah commit dokumen portofolio"

git push
```
