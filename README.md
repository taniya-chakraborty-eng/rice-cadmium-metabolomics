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
- **Groups compared:** Control (`CK`, n = 3) vs Cadmium (`Cd`, n = 3) in the main analysis. The study also has selenium-nanoparticle
  groups (`SeNP` and `CdSeNP` = Cd + SeNP, n = 3 each), used in the [extension](#does-selenium-rescue-cadmium-stress-extension) below.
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

Interactive version (hover a point to see its name, ion mode, fold change and *q*): [`docs/interactive_volcano.html`](docs/interactive_volcano.html).
GitHub shows `.html` files as source code; after enabling **GitHub Pages** (Settings → Pages → branch `main`, folder `/ (root)`) it opens at
<https://taniya-chakraborty-eng.github.io/rice-cadmium-metabolomics/docs/interactive_volcano.html>.

## Does selenium rescue cadmium stress? (extension)
Notebook: [`notebooks/ST005095_selenium_rescue_analysis.ipynb`](notebooks/ST005095_selenium_rescue_analysis.ipynb).
Same preprocessing on **all 12 samples** (4 groups × 3 leaves; 2,383 features, because the one feature dropped above is detected in the SeNP groups).

- **Check:** Cd vs CK recomputed in this notebook gives the **same 369 features** (258 up, 111 down) as the main analysis.
- **Four-group PCA:** PC1 (**35.1%**) separates the cadmium-treated groups (Cd, Cd + SeNP) from the cadmium-free ones (CK, SeNP);
  PC2 (**20.6%**) separates the selenium-treated groups. Cd + SeNP leaves sit about **one third (34%)** of the way back from Cd towards CK on PC1.
- **Pairwise tests** (Welch + BH-FDR, same thresholds): Cd + SeNP vs Cd **83** features, Cd + SeNP vs CK **262**, SeNP vs CK only **29**.
- **Rescue rule (one definition):** for each of the 369 Cd-responsive features,
  recovery % = (Cd + SeNP − Cd) / (CK − Cd) on the log2 scale, i.e. how much of the way back to the control level the feature moved.

  | Category | Recovery % | Features |
  |---|---|---|
  | Fully rescued | ≥ 80% | **59** (16%) |
  | Partially rescued | 50–80% | **96** (26%) |
  | Not rescued | −50 to 50% | **186** (50%) |
  | Worsened | < −50% | **28** (8%) |

- **Markers:** ureidosuccinic acid (~72× lower in Cd) and anthranilic acid return to control levels, 3,4-dimethoxycinnamic acid is
  partially rescued, but the strongest cadmium markers (indole-3-glycerol phosphate, adenylosuccinic acid, GDP-glucose) stay near their Cd levels.
- **Reading:** this suggests SeNP **partly softens** the cadmium-induced metabolic shift rather than fully reversing it, and adds changes of its own.
  With 3 plants per group, only 23 of the 155 rescued features also pass the direct Cd + SeNP vs Cd test, so these are **candidate patterns**.

![Four-group PCA](results/figures/phase5_pca_four_groups.png)
![Rescue summary](results/figures/phase5_rescue_summary.png)

Interactive rescue scatter: [`docs/interactive_rescue.html`](docs/interactive_rescue.html)
(after enabling GitHub Pages: <https://taniya-chakraborty-eng.github.io/rice-cadmium-metabolomics/docs/interactive_rescue.html>).
Full per-feature table: [`results/tables/ST005095_selenium_rescue.csv`](results/tables/ST005095_selenium_rescue.csv).

## Limitations (read before trusting the numbers)
- Only **3 vs 3 plants**: low statistical power; the Mann–Whitney *U* check cannot reach significance at this size (smallest possible *p* = 0.1), so all hits are **candidates**, not confirmed markers.
- Many metabolite names are automatic matches without MS/MS confirmation or pathway IDs.
- No QC / blank samples or run-order data were deposited, so drift and batch effects cannot be checked.
- Peak areas are relative abundances, not absolute concentrations; one tissue and one time point only.
- Selenium extension: recovery % is noisy when the cadmium change is small, and no leaf Cd / Se content was deposited, so the data cannot say
  whether SeNP works by lowering cadmium uptake or by changing the plant's response.

## Repository structure
```text
├── docs/                                          # README diagrams + interactive Plotly figures (volcano, rescue scatter)
├── notebooks/
│   ├── ST005095_rice_cadmium_analysis.ipynb        # main analysis: CK vs Cd, with explanations and figures
│   └── ST005095_selenium_rescue_analysis.ipynb     # extension: 4-group PCA and SeNP rescue of Cd changes
├── scripts/download_data.py                       # downloads the ST005095 mwTab file from Metabolomics Workbench
├── results/
│   ├── figures/                                   # phase1–4: main analysis; phase5_*: selenium extension
│   └── tables/                                    # full statistics for 2,382 features, rescue table, summaries
├── requirements.txt
└── summary.md                                     # one-page summary
```

## How to reproduce
```bash
python3 -m venv .venv && source .venv/bin/activate      # Windows Git Bash: source .venv/Scripts/activate
pip install -r requirements.txt
python scripts/download_data.py                         # downloads data/ST005095_mwtab.txt (~0.5 MB)
jupyter nbconvert --to notebook --execute --inplace notebooks/ST005095_rice_cadmium_analysis.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/ST005095_selenium_rescue_analysis.ipynb   # run after the main notebook
```

## Next steps
- Pathway enrichment (KEGG, *Oryza sativa*) with MetaboAnalyst on the annotated hits, including the SeNP-rescued features.
- Confirm key rescued / non-rescued features with MS/MS or standards, and measure leaf Cd content in a larger experiment.

## Credits
- Workflow adapted from [anushka2000s-cloud/lcms-metabolomics-t2dm-ST003390](https://github.com/anushka2000s-cloud/lcms-metabolomics-t2dm-ST003390) (MIT licence); re-written for plant LC-MS data (zero handling, two-group subset, PCA limits, rice-specific interpretation).
- Data: Metabolomics Workbench study ST005095, cited under CC BY-NC-ND.
