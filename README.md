# GBBRPM Publication — Elsevier Paper 1

Source files and compiled PDF for **Paper 1**, prepared for *Reliability Engineering & System Safety* (Elsevier):

> **Receiving-State Risk Brackets and Two-Stage Deterministic Certified Top-$k$ Screening on Directed Acyclic Graphs: Theory and a Protocol-Frozen Empirical Benchmark**  
> John Cyril G. Espina\*, Glenn Mark R. Anino, Den Jester B. Antonio, John Jaybird L. Casia, Sophia Marie M. Flores, Junar A. Landicho, and Junrie Matias  
> Department of Computer Science, College of Information Technology and Computing, University of Science and Technology of Southern Philippines (USTP), Cagayan de Oro City, Philippines  
> Department of Computer Science, Caraga State University, Butuan City, Philippines

- **Document class:** `elsarticle` (`5p,times,twocolumn,authoryear`), 20 pages, `elsarticle-harv` bibliography style
- **Compiled manuscript:** [`paper1_elsevier.pdf`](paper1_elsevier.pdf)

## Repository Structure

```text
gbbrpm-publication/
├── paper1_elsevier.tex       # Main Elsevier elsarticle manuscript source (Propositions 1-2, Theorems 1-3, Remark 1)
├── paper1_elsevier.pdf       # Compiled 20-page manuscript PDF (elsarticle 5p twocolumn)
├── references.bib            # BibTeX bibliography (50 verified entries, elsarticle-harv)
├── highlights.txt            # Elsevier submission highlights (5 bullets, <= 85 chars each)
├── cover_letter.md           # Editorial submission cover letter
├── figures/                  # 8 publication-ready vector PDF figures (fig_v2_*.pdf)
└── tables/                   # 7 LaTeX result tables (table_v2_*.tex) + 3 inline tables (positioning, assumptions, regime map)
```

## Reproducibility & Frozen Benchmark Links

All numerical tables, figures, and benchmark claims in this manuscript trace directly to the protocol-frozen experiment repository [`gbbrpm-lab/gbbrpm-experiments`](https://github.com/gbbrpm-lab/gbbrpm-experiments):

- **Protocol freeze:** [`v2.0.0-protocol-freeze`](https://github.com/gbbrpm-lab/gbbrpm-experiments/releases/tag/v2.0.0-protocol-freeze) (commit `0b986e4`) — frozen core engine, benchmark harness, seeds, comparators, and metrics prior to held-out execution (`35/35` SHA-256 checks verified).
- **Held-out evaluation:** [`v2.0.0-heldout-eval`](https://github.com/gbbrpm-lab/gbbrpm-experiments/releases/tag/v2.0.0-heldout-eval) (commit `76ae58c`) — executed 4,316 primary scenarios ($78.78\times 10^9$ primary stochastic edge-trials + 560 exact controls), 48 independent $10^6$-trial precision audits ($10.08\times 10^9$ edge-trials; $88.86\times 10^9$ combined), 115 non-pooled domain runs, and SHA-256 artifact manifest (`results/paper_v2/paper_v2_manifest.json`).
- **Reproducibility hygiene (`v2.0.1`):** Adds cross-platform EOL-aware manifest tests, `REPRODUCIBILITY.md`, and `CITATION.cff` archival metadata while preserving all 35 frozen `v2.0.0` manifest files untouched.

Related repositories in the [`gbbrpm-lab`](https://github.com/gbbrpm-lab) organization:
- [`gbbrpm-experiments`](https://github.com/gbbrpm-lab/gbbrpm-experiments) — core CSR propagation engine, bit-packed Monte Carlo kernel, and frozen benchmark pipelines
- [`gbbrpm-manuscript`](https://github.com/gbbrpm-lab/gbbrpm-manuscript) — full undergraduate thesis manuscript (Chapters I–VI)
- [`gbbrpm-prototype`](https://github.com/gbbrpm-lab/gbbrpm-prototype) — interactive GBBRPM visualization and exploration prototype

## Build Instructions

Requires a standard TeX distribution (TeX Live or MiKTeX) with `elsarticle`, `amsmath`, `amssymb`, `amsthm`, `booktabs`, `graphicx`, `microtype`, `algorithm`, `algorithmic`, `tabularx`, `hyperref`, and `bibtex`.

From the repository root:

```bash
pdflatex -interaction=nonstopmode paper1_elsevier.tex
bibtex paper1_elsevier
pdflatex -interaction=nonstopmode paper1_elsevier.tex
pdflatex -interaction=nonstopmode paper1_elsevier.tex
```

Clean LaTeX build intermediates (`.aux`, `.bbl`, `.blg`, `.log`, `.out`, `.spl`, `.fls`, `.fdb_latexmk`, `.synctex.gz`) after verifying the build; all intermediate extensions are listed in `.gitignore`.

## Gate A / Gate B Evidence Boundaries & Non-Redistribution Notice

Cross-domain instantiations in Section 6 enforce strict two-gate evidence separation without cross-domain score pooling:

- **Gate A (Structural Readiness — PASS across all three domains):** validated DAG topology, traceable bounded inputs, and verified hashes.
- **Gate B (Independent Outcome Validation — none passed):**
  - *Urban Drainage (DPWH CDO Bitan-ag–Kolambog):* **FAIL** (exploratory positive-only inspection hotspots; no confirmatory field-flooding validation claimed).
  - *Software Dependency (`npm express@4.18.2`):* **FAIL (N/A)** (OSV severities define local disturbance inputs $B_i$, not independent exploit outcomes).
  - *Electrical Distribution (Caltech SoCal 28-Bus Component 2):* **FAIL** (normal-operation post-switching telemetry; no fault or outage validation claimed).

**Non-Redistribution Notice:** No raw or derived DPWH Regional Office X Freedom of Information conduit records (`FOI-REQ-2026-7383`), no private Caltech SoCal 28-Bus phasor measurements, and no credentials or personally identifiable information are included in this repository. Only non-identifying aggregate metrics, manuscript text, and publication figures/tables are distributed here; qualified researchers may request restricted source datasets directly from DPWH RO-X and the Caltech SoCal 28-Bus authors.
