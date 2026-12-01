# WagyuOmics: computational pipeline for the GSE205347 reanalysis

This repository contains the complete computational pipeline for the manuscript:

> Cabrera, H.; Caparanga, A.R.; Tayo, L.L. *From Atlas to Blueprint: A Modular, Evidence-Graded Computational Framework for Prioritizing Progenitor-State Targets, Applied to Intramuscular Fat in Wagyu Cattle.*

The pipeline is a single Google Colab notebook, `WagyuOmics_GSE205347_Complete_Pipeline.ipynb`. If GitHub does not display it, open it in [nbviewer](https://nbviewer.org/) or [Colab](https://colab.research.google.com/) by pasting the notebook URL.

## Structure

| Part | Cells | Content | Status |
|---|---|---|---|
| Header | E0 | README, revision log, manuscript-to-cell map, pinned environment | — |
| Part I | Modules 0–12 | Original framework: atlas, program scores, cell-level DE, FAP pseudotime, marker-contrast score, ligand–receptor scoring, co-expression network, in silico perturbation, XGBoost/SHAP, Marbling Engineering Score, medium prioritization | Executed; outputs preserved |
| Part II | A1–A18 | Validation addendum: count reconstruction, animal-level pseudobulk DESeq2, per-animal consistency, dissociation-stress sensitivity, Hallmark adipogenesis scoring, MES weight sensitivity | Executed; outputs preserved unless noted |
| Part III | R0–R12 | Revision analyses: count-reconstruction check, six-animal normalization, FAP composition, edgeR-QL and limma-voom (InMoose), six-animal DESeq2 models, independent exact test, perturbation decomposition, ligand–receptor detection filter, non-seed marker-contrast genes, XGBoost/SHAP exports, GSE302935 check | Each cell lists the expected manuscript values |
| Appendix X | X1–X2 | GSE166206 bulk check (examined, not reported) | Grouping corrected |

The notebook header includes a table that maps each manuscript section, figure and table to the cell that generates it.

## Data

No data are stored in this repository. The notebook downloads all inputs at run time:

- [GSE205347](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE205347): normalized counts and metadata (GEO)
- [GSE302935](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE302935): 10x filtered matrices (GEO)
- [MSigDB Hallmark v7.5.1](https://www.gsea-msigdb.org/gsea/msigdb/): gene sets, downloaded under MSigDB's terms and not redistributed here
- [GSE166206](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE166206): appendix only

## Running

1. Open the notebook in Google Colab and select a High-RAM runtime.
2. Run the environment cell (E0) and restart the runtime if prompted.
3. Run all cells from top to bottom. Part II rebuilds every object it needs, so Parts II and III can also be run on their own starting from cell A1.

A full run takes roughly 45–75 minutes. Outputs are written to `wagyu_outputs/` and `wagyu_validation_outputs/`, and the final cell zips them.

Pinned versions are listed in `requirements.txt` (Scanpy 1.10.3, PyDESeq2 0.6.0, InMoose 0.9.1).

## Notes

- Counts are reconstructed from the author-normalized matrix by inverting Seurat LogNormalize. The reconstruction is checked in R1.
- With two animals per breed, adjusted P values in animal-level tests depend strongly on dispersion estimates. Effect direction and size are the more informative quantities.
- InMoose 0.9.1 does not provide TMM normalization or voom, so cell R5 implements both following the published edgeR and limma algorithms.

## License

Code is released under the MIT License (see `LICENSE`).
