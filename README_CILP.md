# Beyond language coverage: production architectures and local agency in multilingual emergency communication in China

Replication materials for the revised manuscript submitted to *Current Issues in Language Planning* (manuscript version V10.2; repository preparation: 27 December 2026).

## Overview

The study distinguishes linguistic coverage from the publicly documented organisation of message production. The repository contains derived source registers, historical coding, parallel screening records, R scripts, archived analytical outputs and publication graphics. The national archive and expanded candidate search are separate analytical frames; neither is a representative census of emergency language services in China.

## Quick start

1. Download and extract the repository. Keep its directory structure intact.
2. Open `RUN_V9.R` in RStudio and select **Source**. If prompted, select `paired_323.csv` in the repository root. Alternatively, from the repository root run `Rscript RUN_V9.R`.
3. The script reads both coder extracts automatically and regenerates `recomputed/`, `parallel/` and `figures/`. Base R is sufficient; a PNG-capable graphics device is required. The archived main analysis records R 4.5.0. Use a working copy to avoid overwriting archived outputs.
4. Run `source("AUDIT_S4.R")` from the repository root to verify the S4 screening scope.
5. Optional: run `REDRAW_FIGURES.R` for an alternative graphics style (requires ggplot2; the script may install it). These alternative plots are not the definitive manuscript graphics.

## Data inventory

| File | Contents |
|---|---|
| `inventory_66.csv` | 66 national inventory entries; one contextual record excluded from the earlier inventory |
| `official_index.csv` | 74 listing links across 15 national platform pages |
| `historical_32.csv` | Historical coding including unresolved OUT008 |
| `S1_matrix_31.csv` | 31 historically role-classified records |
| `A1_credits_23.csv` | 23 fire-safety releases, source links and institutional review credits |
| `A1_checks_230.csv` | Ten Mandarin prompt checks for each of 23 versions |
| `province_94.csv` | 94 provincial search leads |
| `paired_323.csv` | 323 paired candidate records, including eligibility and task attribution |
| `coder_A.csv`, `coder_B.csv` | Separate 323-row analytical extracts |
| `A1_rules.csv` | Shared template and review-proxy rules used by the parallel analysis |
| `S2_local_5.csv` | Five documentary local accounts, actions and limits |
| `S3_video.csv` | Two news-video source references, checksums and sampled-frame observations |
| `S4_local.csv` | 14 candidate-level attribution discrepancies |
| `source_registers/` | Earlier source, product, project and provincial lead metadata; not additional independent observations |
| `Codebook.txt` | Coding definitions, linkage and grouping rules |
| `Citation_Audit.csv` | Reference and claim audit from V9 |

Join historical records using `Output_ID`; join paired candidates using `unit_id`. Source IDs and project IDs have different meanings. Y/N/U denote eligible/excluded/undetermined; P/F/E/X/U denote product/series or practice/event/excluded/undetermined. Unknown values are not evidence of absence. Retain both sets of coding decisions without adjudication. The files do not establish that the surviving coding assessments were independently prepared.

## Analysis and interpretation

The common product sample contains 63 records; 90 records are jointly eligible. The broad (family) rule links A1 by common instructions; the strict rule additionally compares documented responsibilities. Unknown attributes do not establish a shared production arrangement. The reported group ranges are conditional outer bounds, not confidence intervals or estimates of the actual number of workflows. Reviewer affiliation is a proxy for documentary variation, not decision authority. The historical role analysis and expanded candidate analysis are not pooled.

The 230 prompt checks distinguish machine-readable string matching from author-reported expert semantic checks for three versions. A failed string match does not imply missing speech. The original expert working papers and source screenshots are not redistributed here.

### S4 scope audit

S4 is drawn from all 323 candidates, not solely from the 90 jointly eligible records. Across the full frame, authorship differs in 9 records and decision-making in 9, with 4 overlaps (14 unique records). Among the 90 jointly eligible records, the corresponding counts are 4, 5 and 2 (7 unique records). All these discrepancies are positive attribution in A versus unknown in B. `audit/S4_scope_counts.csv` and `audit/S4_scope_records.csv` document the recomputation; `AUDIT_S4.R` independently specifies the check. This audit does not alter the original coding or Table 4.

## Outputs and provenance

- `recomputed/`: archived main R results, historical role sensitivity, selection, credits, concordance and session information.
- `parallel/`: archived common-block comparisons, conditional bounds, pairwise evidence, block omissions and fixed-sample scenarios. `V8_scenarios.csv` retains its historical filename.
- `figures/`: four PNGs extracted from the V10.2 manuscript and one from its supplement (`Supplement_1.png` = Figure S1). `vector_reference/` contains the earlier V9 PDF graphics; Figure 5 corresponds to Figure S1. Running the main script creates its own numbered graphics in `figures/`.
- `workflow_history/V7/` and `workflow_history/V71/`: earlier R scripts, analytical fields, mapping inputs and selected archived outputs. These are provenance records, not competing final results. Select the corresponding `coder_A.csv` when prompted. Free-text evidence and personal credit fields have been removed from these public copies; regenerated ancillary tables will therefore differ in columns from the original private working files. The main V9 analysis is the authoritative numerical workflow for V10.2.
- `README_original_V9.txt`: historical documentation retained for provenance; its references to manuscript PDFs and other omitted private files are not instructions for this release.
- `MANIFEST.csv`: file sizes and SHA-256 checksums for the distributed files.

## Source access and reuse

Public-source links, derived metadata, coding decisions and limited research excerpts are provided for verification. Complete third-party articles, WeChat captures, audiovisual recordings, personal actor registers, internal approval records, reviewer correspondence and manuscript drafts are not redistributed. Public accessibility does not establish a redistribution licence. Third-party material remains subject to its original rights and terms. No blanket licence for third-party material is asserted. The authors should confirm the licence for their own code and derived data before public release.

## Citation and contact

Please cite the associated article when using these materials. Add the final bibliographic citation and DOI after publication. Until then, cite the repository title, release version and access date. Use the corresponding author's contact details in the article for questions.

## AI assistance

OpenAI ChatGPT assisted with public-source searches, matching, code preparation, statistical checks, graphics design and manuscript preparation. No model output is counted as an independent human assessment.

## Verification status

The repository was assembled from the available V9 replication archive, V7/V7.1 working files and V10.2 embedded figures. The S4 scope was recalculated directly from the supplied CSV files during packaging. Archived R outputs and session records are retained; R was not available in the packaging environment, so a fresh end-to-end R run was not performed. Source URLs and third-party permissions were not revalidated during packaging.
