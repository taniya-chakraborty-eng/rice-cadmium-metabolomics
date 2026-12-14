# Untargeted LC-MS Metabolomics of Cadmium Stress in Rice (*Oryza sativa*) — ST005095

End-to-end computational metabolomics workflow investigating metabolic reprogramming in *Oryza sativa* (rice) leaf tissue after 3 weeks of Cadmium (Cd) exposure using Metabolomics Workbench study **ST005095** (Project `PR003281`).

## Dataset & Experimental Design
- **Source:** NIH Metabolomics Workbench (`ST005095`, `mwTab` format)
- **Biological Matrix:** *Oryza sativa* fresh leaf tissue (~0.5 g harvested at 3 weeks)
- **Experimental Groups:** Control (`CK`, n=3) vs. Cadmium Stress (`Cd`, n=3) (subset from 12 total study samples including SeNP and CdSeNP treatments)
- **Analytical Platforms (2,383 total features):**
  - `AN008669` (RP-POS): 1,289 untargeted positive-ion LC-MS features
  - `AN008670` (RP-NEG): 1,094 untargeted negative-ion LC-MS features

## Key Results (`Cd` vs. `CK`)
- **Multivariate Separation (PCA):** `PC1` captures **57.30%** of total metabolic variance (`Welch t = 35.09, p = 7.28e-06`), cleanly separating Cd-stressed leaves from untreated controls.
- **Differential Abundance (Welch's *t*-test + Benjamini-Hochberg FDR, `q < 0.05` & `|log2FC| > 0.263`):**
  - **369 significant metabolites** (15.5% of total features): **258 upregulated** and **111 downregulated** under Cd stress.
  - **By Ionization Mode:** 210 significant features in RP-NEG (`AN008670`, 19.2%) and 159 in RP-POS (`AN008669`, 12.3%).
- **Top Cadmium-Responsive Metabolites:**
  - **Indole-3-glycerol phosphate** (`AN008669`): `+3.82 log2FC` (`14.15x` fold change, `q = 0.00595`) — tryptophan/auxin pathway reprogramming under heavy-metal stress.
  - **Stress-Responsive Oligopeptides:** `Val-His-Phe-Glu` (`q = 0.00205`), `Asp-Gly-Asp-Lys-Asn` (`4.96x`, `q = 0.00713`), and `His-Tyr-Gln-Asp` (`2.49x`, `q = 0.0121`).
  - **Secondary & Purine Metabolites:** `Canaliculatol` (`2.35x`, `q = 0.0121`) and `Inosine` (`1.68x`, `q = 0.0121`).

## Repository Structure
```text
├── notebooks/ST005095_rice_cadmium_analysis.ipynb  # Full reproducible analysis & figures
├── results/
│   ├── figures/                                  # 300-DPI publication plots (PCA, volcano, heatmaps)
│   └── tables/                                   # Differential statistics & class summaries
├── requirements.txt
└── summary.md
```

## Reproducibility
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace notebooks/ST005095_rice_cadmium_analysis.ipynb
```
