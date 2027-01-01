# Wide-separation Gravitationally Lensed Quasar Candidates (CatSouth & Merged LQC)

Public data release for Cui et al. (2027), *"Wide-separation Gravitationally Lensed Quasar Candidates in the CatSouth Catalogue"*.

## Catalogue

- `candidates/Merged_lensed_quasar_candidates.csv`: Complete member-level catalogue containing all statistical, astrometric, photometric, grading, and cluster cross-match information for the **402 unique WSLQ candidates** (806 member rows: 46 Grade-A, 120 Grade-B, and 236 Grade-C).

## Multi-band Imaging Cutouts

Multi-band colour-composite cutouts (north is up, east is to the left) for all 402 candidates are stored under `candidates/` by quality grade:

- `candidates/grade_A/` (46 systems)
- `candidates/grade_B/` (120 systems)
- `candidates/grade_C/` (236 systems)

### File Naming Convention

- **CatSouth-only (78) and Overlap (42):** `catsouth_<groupid>.webp` (including subgroup suffixes for decomposed child groups). Each card displays three panels from left to right—DESI Legacy Imaging Surveys DR11, Pan-STARRS1, and SkyMapper DR4—with red circles marking the candidate quasar images.
- **CatNorth-only (282):**
  - **281 systems:** `groupid<groupid>.png`, downloaded from the CatNorth release of Wu et al. (2026, A&A, 710, A180) at <https://github.com/sdwudi/Catalog-of-wide-sep-lensed-QSO-candidates-dual-QSO-from-CatNorth>. Each card displays DESI Legacy Imaging Surveys DR9 and Pan-STARRS1 panels with white circles marking the candidate quasar images.
  - **1 spectroscopic system (`J110121.67+060931.3`, Grade-C):** `catnorth_359463625.webp`, evaluated by our six-inspector panel and provided in the three-panel format above.
