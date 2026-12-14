# Untargeted LC-MS Metabolomics of Cadmium Stress in Rice (*Oryza sativa*) — ST005095

**Author:** Taniya Chakraborty · B.Tech Biotechnology, Amity University Kolkata

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white) ![LC-MS](https://img.shields.io/badge/LC--MS-untargeted%20metabolomics-2F855A) ![Data](https://img.shields.io/badge/data-Metabolomics%20Workbench%20ST005095-1F3864) ![License](https://img.shields.io/badge/code-MIT-lightgrey)

Re-analysis of public untargeted LC-MS data to find which **rice leaf metabolites change under cadmium (Cd) stress**,
using Metabolomics Workbench study **ST005095** (Project `PR003281`). Reproducible Python workflow: data audit →
zero handling and log2 transform → PCA → Welch's *t*-test with Benjamini–Hochberg FDR → volcano plot, heatmap, box plots → biological interpretation.

![Analysis workflow](docs/workflow.png)

## Why this project
I work on **arsenic stress in rice** in a plant biotechnology lab (G.E.N.O.M.E Lab, Amity Kolkata). Cadmium is another
toxic heavy metal that rice takes up, so this dataset lets me study the metabolic side of heavy-metal stress with real LC-MS data.

## Dataset & design
- **Source:** NIH Metabolomics Workbench [`ST005095`](https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?StudyID=ST005095)
  (Chinese Academy of Agricultural Sciences; licence CC BY-NC-ND – the data file is downloaded by the script, not stored here).
- **Tissue:** rice leaves (~0.5 g fresh tissue) collected after a 3-week treatment.
- **Groups compared:** Control (`CK`, n = 3) vs Cadmium (`Cd`, n = 3). The study also has SeNP and Cd + SeNP groups (not analysed here).
- **Platform:** untargeted reversed-phase LC-MS, values are **peak areas**:
  - `AN008669` positive ion mode: 1,289 features
  - `AN008670` negative ion mode: 1,094 features
  - 1 feature not detected in any CK/Cd sample was dropped → **2,382 features analysed**

## Key results (Cd vs CK)
- **PCA:** PC1 explains **57.3%** of variance and completely separates Cd from control leaves (Welch *t* = 35.1, *p* = 7.3 × 10⁻⁶).
- **Differential features** (Welch's *t*-test, BH-FDR *q* < 0.05, |log2FC| > 0.263): **369 of 2,382 (15.5%)** – **258 up**, **111 down** in Cd
  (210 in negative mode, 159 in positive mode).
- **Biology suggested by the hits:**
  - **Tryptophan / indole pathway:** indole-3-glycerol phosphate **14.2× up** (*q* = 0.006); its precursor anthranilic acid slightly down.
  - **Phenylpropanoid / flavonoid metabolism:** many caffeic / cinnamic acid derivatives and flavonoid-type compounds re-arranged (antioxidant and metal-binding defence).
  - **Nucleotide metabolism:** adenylosuccinic acid **11.5× up**, inosine 1.7× up, ureidosuccinic acid ~**72× down**.

### Pathway view
![What changed in rice leaves under cadmium](docs/biology_map.png)

### Volcano plot
![Volcano plot](results/figures/phase4_volcano_plot.png)

## Limitations (read before trusting the numbers)
- Only **3 vs 3 plants**: low statistical power; the Mann–Whitney *U* check cannot reach significance at this size (smallest possible *p* = 0.1), so all hits are **candidates**, not confirmed markers.
- Many metabolite names are automatic matches without MS/MS confirmation or pathway IDs.
- No QC / blank samples or run-order data were deposited, so drift and batch effects cannot be checked.
- Peak areas are relative abundances, not absolute concentrations; one tissue and one time point only.

## Repository structure
```text
├── docs/                                          # README diagrams (workflow, pathway map)
├── notebooks/ST005095_rice_cadmium_analysis.ipynb  # full analysis with explanations and figures
├── scripts/download_data.py                       # downloads the ST005095 mwTab file from Metabolomics Workbench
├── results/
│   ├── figures/                                   # PCA, correlation heatmap, volcano, top-40 heatmap, box plots
│   └── tables/                                    # full statistics for 2,382 features, summaries
├── requirements.txt
└── summary.md                                     # one-page summary
```

## How to reproduce
```bash
python3 -m venv .venv && source .venv/bin/activate      # Windows Git Bash: source .venv/Scripts/activate
pip install -r requirements.txt
python scripts/download_data.py                         # downloads data/ST005095_mwtab.txt (~0.5 MB)
jupyter nbconvert --to notebook --execute --inplace notebooks/ST005095_rice_cadmium_analysis.ipynb
```

## Next steps
- Compare **Cd + SeNP vs Cd** to test whether selenium nanoparticles reverse the cadmium changes.
- Pathway enrichment (KEGG, *Oryza sativa*) with MetaboAnalyst on the annotated hits.

## Credits
- Workflow adapted from [anushka2000s-cloud/lcms-metabolomics-t2dm-ST003390](https://github.com/anushka2000s-cloud/lcms-metabolomics-t2dm-ST003390) (MIT licence); re-written for plant LC-MS data (zero handling, two-group subset, PCA limits, rice-specific interpretation).
- Data: Metabolomics Workbench study ST005095, cited under CC BY-NC-ND.
