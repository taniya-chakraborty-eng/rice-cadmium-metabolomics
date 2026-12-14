# Summary – Cadmium stress in rice leaves (ST005095)

**Author:** Taniya Chakraborty

**Question:** Which rice leaf metabolites change when plants are grown under cadmium stress?

**Data:** Metabolomics Workbench ST005095 – untargeted LC-MS (positive + negative mode) of rice leaves after 3 weeks;
3 control (CK) vs 3 cadmium-treated (Cd) plants; 2,382 features (peak areas).

**Method:** half-minimum zero imputation → log2 → autoscaling → PCA → Welch's *t*-test per feature →
Benjamini–Hochberg FDR (*q* < 0.05, |log2FC| > 0.263) → volcano plot, heatmap, box plots.

**Results:**
| Measure | Value |
|---|---|
| PC1 variance (separates Cd from CK) | 57.3% |
| Significant features | 369 of 2,382 (15.5%) |
| Up in Cd / down in Cd | 258 / 111 |
| Strongest increase (named) | Indole-3-glycerol phosphate, 14.2× |
| Strongest decrease (named) | Ureidosuccinic acid, ~72× lower |

**Interpretation:** cadmium appears to shift tryptophan / indole, phenylpropanoid / flavonoid and nucleotide metabolism –
consistent with oxidative-stress defence. With only 3 plants per group these are candidate metabolites, not confirmed markers.

**Next:** Cd + SeNP vs Cd comparison; KEGG pathway enrichment.
