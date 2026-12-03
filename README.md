# How far can a pretrained model be trusted on *PAH* variants?

## Question

Do conservation, protein structure and a pretrained variant-effect model agree on which *PAH*
variants of uncertain significance disrupt the enzyme, and does that pipeline correctly separate
known pathogenic from known benign variants when run blind?

## Headline result

The three-signal convergence rule recovers **56 of 490** known pathogenic variants
(balanced accuracy **0.557**, barely above chance). **REVEL alone reaches 0.849.**

## Layout

```
notebooks/
  PAH_pipeline_analysis.ipynb              finished pipeline with outputs
  CBB_Bootcamp_Final_Project_original.ipynb  group's original notebook
results/
  figures/   fig1 blind controls, fig2 signal separation,
             fig3 signal ceiling, fig4 protein map
  tables/    blind_control_results.csv, pah_integrated_table.csv,
             vus_classifications.csv
docs/DATA_SOURCES.md   where every input comes from
REPORT.md              methods, findings, limitations, next step
```

## Reproducing

Everything except the LOVD export is fetched at run time; see
[docs/DATA_SOURCES.md](docs/DATA_SOURCES.md). Needs Python 3.9+, `pandas`, `numpy`,
`matplotlib`, `biopython`.

## Limitations in one line

Benign controls are n=7; conservation and the model scores are not independent evidence.
REVEL is trained on clinical labels, so its performance here is optimistic.
