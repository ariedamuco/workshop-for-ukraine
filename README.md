# Workshop for Ukraine — Puerto Rico Comptroller Audit Analysis

A data science project that extracts, cleans, and analyzes Puerto Rico Office of the Comptroller audit reports from the 2000–2001 and 2003–2004 fiscal years. The project demonstrates best practices in data wrangling: handling OCR artifacts, messy file naming, duplicate detection, and metadata extraction from real-world scanned government documents.

---

## Project Overview

The raw data consists of 58 PDF audit reports (in Spanish) covering municipalities across Puerto Rico. The pipeline converts these PDFs into clean text, extracts structured metadata, counts audit-relevant keywords, and surfaces patterns in findings across municipalities and time periods.

**Key questions explored:**
- Which municipalities have the most audit findings (illegal acts, irregularities)?
- Does the length of the audited period correlate with more findings?
- Do reports with photographic evidence have more irregularities?
- How does vocabulary differ between high- and low-finding reports?

---

## Repository Structure

```
workshop-for-ukraine/
├── data/
│   ├── raw/
│   │   ├── 2000-2001/          # 53 original PDF audit reports
│   │   └── 2003-2004/          # 5 original PDF audit reports
│   └── derived/
│       ├── pdf-to-text/
│       │   ├── 2000-2001/      # Extracted and cleaned text files
│       │   └── 2003-2004/
│       ├── keywords/
│       │   └── keyword_counts.csv
│       └── output/
│           ├── name_mapping.csv     # Original PDF → normalized filename + status
│           └── keyword_counts.csv  # Full metadata + keyword counts per document
└── notebooks/
    ├── 01_extract.ipynb        # PDF extraction and filename normalization
    ├── 02_describe.ipynb       # Metadata parsing and keyword counting
    ├── 03_text_analysis.ipynb  # Word frequency and vocabulary analysis
    └── 04_findings.ipynb       # Municipality-level findings and correlations
```

---

## Notebooks

### `01_extract.ipynb` — PDF Extraction & Normalization
Extracts text from all 58 PDFs using PyPDF2 and normalizes everything into a consistent, analysis-ready format.

**What it does:**
- Renames files to canonical form `X-YY-NN` (e.g., `m-01-02.txt`), stripping spaces, double extensions, and OCR-introduced noise
- Strips accents and converts text to ASCII for consistent downstream processing
- Detects and deduplicates identical PDFs (58 source files → 56 unique documents)
- Records all transformations in `name_mapping.csv` for full reproducibility

### `02_describe.ipynb` — Metadata Extraction & Keyword Counting
Parses structured metadata from the OCR-noisy document headers and counts audit-relevant terms.

**Metadata extracted per document:**
- Report date
- Municipality name
- Audited unit and sub-unit
- Audited period (start and end dates)

**Keywords counted:**
| Keyword | Documents with at least 1 mention |
|---|---|
| `foto` / `fotograf` (photographic evidence) | 22 of 56 |
| `ilegal` (illegal acts) | 55 of 56 |
| `irregularidad` (irregularities) | 55 of 56 |
| `error` | 54 of 56 |

Output: `data/derived/output/keyword_counts.csv` — one row per document with all metadata and keyword counts.

### `03_text_analysis.ipynb` — Vocabulary Analysis
Analyzes word frequency patterns across the full corpus and between subgroups.

**Highlights:**
- 281,699 total tokens across 56 documents; 30,265 unique words
- Top terms: `municipio`, `hallazgo` (finding), `municipal`, `informe` (report)
- Vocabulary comparison between the 2000–2001 and 2003–2004 periods
- Words most associated with high vs. low counts of `ilegal` (e.g., high: `constituira`, `parcial`, `estatutarias`; low: `vicepresidente`, `inversiones`, `seguros`)

### `04_findings.ipynb` — Municipality-Level Analysis
Ranks municipalities by audit findings and tests hypotheses about what predicts more findings.

**Key results:**
- **Highest findings:** Río Grande (37 `ilegal` mentions), Mayagüez, Salinas, Peñuelas, Maricao
- **Lowest findings:** Orocovis, Sabana Grande, Hormigueros (1 mention each)
- Weak positive correlation (r ≈ 0.3) between length of audited period and number of findings
- Reports with photographic evidence show slightly higher irregularity counts (median 10.4 vs. 8.4)

---

## Data

| File | Rows | Description |
|---|---|---|
| `data/derived/output/name_mapping.csv` | 58 | Maps original PDF filenames to normalized names and processing status |
| `data/derived/output/keyword_counts.csv` | 56 | One row per unique document: metadata + keyword occurrence counts |

**Corpus summary:**
- 2000–2001: 51 documents, median ~8,861 words per document
- 2003–2004: 5 documents, median ~12,817 words per document

---

## Data Challenges Addressed

These documents present several real-world data quality problems that the notebooks handle explicitly:

- **OCR artifacts:** Character substitutions (`I` ↔ `1`), space-inserted codes (`M-0 1-02` → `M-01-02`), collapsed words (`PARAELDESARROLLO` → `PARA EL DESARROLLO`)
- **Inconsistent file naming:** Spaces in names, double extensions, copy markers, descriptive suffixes, inconsistent capitalization
- **Duplicate files:** Same document appearing under multiple filenames — detected by content comparison and merged
- **Encoding:** All text normalized to ASCII (accents stripped) for consistent tokenization

---

## Requirements

- Python 3
- `PyPDF2`
- `pandas`
- `matplotlib`
- Jupyter Notebook or JupyterLab

Install dependencies:

```bash
pip install PyPDF2 pandas matplotlib notebook
```

---

## Running the Analysis

Run the notebooks in order:

```bash
jupyter notebook notebooks/01_extract.ipynb
jupyter notebook notebooks/02_describe.ipynb
jupyter notebook notebooks/03_text_analysis.ipynb
jupyter notebook notebooks/04_findings.ipynb
```

Each notebook is self-contained and includes markdown explanations alongside the code. Notebooks 03 and 04 read from the CSV produced by notebook 02, so run them in sequence.
