# Alur Kerja Layout Naskah (BPMN Sederhana)

Diagram berikut memakai Mermaid dan tampil otomatis di GitHub.
Lajurnya mengikuti peran umum di jurnal yang memakai Open Journal Systems (OJS).

```mermaid
flowchart LR
  subgraph Editor
    A([Naskah diterima]) --> B[Copyediting selesai]
  end
  subgraph Layout_Editor[Layout Editor / TLH]
    B --> C[Unduh naskah final dari OJS]
    C --> D[Pindahkan ke template LaTeX jurnal]
    D --> E[Rapikan referensi ke BibTeX dan cek DOI]
    E --> F[Compile dan jalankan checklist QC]
    F --> G{Lolos QC?}
    G -- Tidak --> D
    G -- Ya --> H[Unggah galley PDF ke OJS]
  end
  subgraph Penulis
    H --> I[Proofreading oleh penulis]
    I --> J{Ada koreksi?}
  end
  J -- Ya --> D
  J -- Tidak --> K([Naskah diterbitkan])
```

## Arsitektur Proyek LaTeX

```mermaid
flowchart TD
  main[main.tex] -->|\bibliography| bib[references.bib]
  main -->|\bibliographystyle| bst[IEEEtran.bst]
  main -->|\documentclass| cls[IEEEtran.cls]
  main -->|TikZ| fig[Gambar vektor di dalam file]
  bib --> bibtex((BibTeX))
  main --> pdflatex((pdfLaTeX))
  bibtex --> pdflatex
  pdflatex --> pdf[main.pdf]
```
