# Paste-ready slide text

Target deck: `1y5flsrwiLYfy5xbRFecHXl_zz-Bb038BRyPJFqPcr7w`

**Unchanged:** Title, TOC, Research Question & Hypothesis, Background, Complication,
Purpose of the Enzyme, Why this gene, **RESULTS 1 – The Control Problem** (counts left as submitted).

> ⚠️ **One inconsistency to decide about.** RESULTS 1 states 793 missense / 565 pathogenic /
> 5 benign / 243 VUS, from the original filter. The blind-control slides below report 490
> pathogenic and 7 benign, from the corrected filter (ClinVar's own missense annotation;
> nonsense and start-loss excluded). If you want them to agree without touching the counts,
> add one footnote to RESULTS 1:
> *"Counts from the initial filter. A later pass using ClinVar's molecular-consequence
> annotation excludes nonsense and start-loss changes, giving 765 / 490 / 7 / 238; the
> blind-control analysis uses that corrected set."*

---

## REPLACE: "Method/Workflow" → **Workflow: each result feeds the next**

Title: **One pipeline, four stages — each stage narrows the next**

```
Week 3 · ClinVar + UniProt
   809 missense records → validated against P00439 → 765 substitutions
   → defines WHICH residues the next three stages score
            ↓
Week 1 · Orthologues + alignment
   7 orthologues verified by identity to human → conservation per residue
   → supplies signal 1, and flags that 343/452 residues are 100% conserved
            ↓
Week 4 · AlphaFold + PDB 1J8U
   pLDDT per residue; distance to BH4 and Fe
   → supplies signal 2, and defines the "cofactor region" the hypothesis names
            ↓
Week 8 · AlphaMissense + REVEL (UCSC hg38)
   per-allele scores for 757/765 variants
   → supplies signal 3
            ↓
   BLIND CONTROLS: labels sealed → rules applied → unblinded → scored
            ↓
   238 VUS receive a call
```

Caption: *ClinVar's genomic coordinates (`canonical_spdi`) carry straight into the UCSC
track lookup, so stage 1 determines stage 4 with no manual coordinate mapping.*

---

## REPLACE: "METHODOLOGY" table → add the missing column and row

| Course concept | What we did | What we studied | How it connects |
|---|---|---|---|
| Week 3 · ClinVar | Filtered *PAH* variants by molecular consequence and clinical significance | Which variants are pathogenic, benign, uncertain | Defined the control set and the VUS set everything downstream is scored on |
| Week 3 · UniProt | Pulled P00439 sequence, ACT domain, Fe-binding residues | Where the functional sites are | Gave the reference residue for validation and the domain labels for Figure 4 |
| Week 3 · LOVD | Matched LOVD classifications to protein changes | Benign calls ClinVar lacks | Supplied 7 of the 8 benign controls — without it specificity is unmeasurable |
| Week 1 · Biopython, alignment | Retrieved 7 orthologues, verified orthology by identity, scored per-residue conservation | How constrained each residue is | Signal 1 of 3 |
| Week 4 · AlphaFold + PDB | Read per-residue pLDDT; measured distance to BH4 and Fe in 1J8U | Whether a structural argument holds at each position | Signal 2 of 3; defines the cofactor region in the hypothesis |
| Week 8 · AlphaMissense, REVEL | Scored every substitution from UCSC hg38 per-allele tracks | What a pretrained model predicts | Signal 3 of 3 — the one the project title asks about |

---

## REPLACE: "RESULTS 2 – Conservation" (drop the template percentages)

Title: **Conservation is sensitive but cannot discriminate**

- 7 orthologues, human excluded from its own denominator
- **343 of 452 residues (76%) are identical in all 7 species**
- Conservation flags **90% of pathogenic** variants — and **76% of VUS**, and 3 of 7 benign
- Blind-control balanced accuracy: **0.74**

> A signal that fires at three quarters of all positions cannot separate much.

Figure: `fig3_signal_ceiling.png` (panel a)
Source: NCBI Protein RefSeq; alignment by Biopython global pairwise, BLOSUM62

---

## REPLACE: "COLUMN CHART" → **RESULTS 3 – Structure**

Title: **pLDDT measures confidence, not consequence**

- AlphaFold pLDDT across P00439: mean **88.7**, with **282 of 452** residues above 90
- Blind-control balanced accuracy for pLDDT ≥ 90: **0.53 — chance**
- Validation that the structural mapping is right: UniProt's Fe-binding residues
  **H285, H290, E330 sit 2.06–2.13 Å from the Fe ion** in PDB 1J8U
- Only **39 residues** lie within 8 Å of BH4; **20** within 8 Å of Fe

> pLDDT says how sure AlphaFold is about its own model. It does not say whether a
> substitution is tolerated.

Figure: `fig3_signal_ceiling.png` (panel b)
Source: AlphaFold DB P00439; RCSB PDB 1J8U

---

## REPLACE: "MILESTONES" → **RESULTS 4 – Blind controls**

Title: **Run blind, the pretrained model beats the convergence rule**

Protocol: labels sealed → table shuffled → rules applied unlabelled → unblinded → scored.
Thresholds fixed from publication *before* unblinding.

| Rule | Sensitivity | Specificity | Balanced accuracy |
|---|---|---|---|
| **REVEL ≥ 0.75** | 0.841 | 0.857 | **0.849** |
| Conservation = 100% | 0.904 | 0.571 | 0.738 |
| AlphaMissense ≥ 0.564 | 0.606 | 0.857 | 0.732 |
| Any 2 of 3 signals | 0.590 | 0.857 | 0.723 |
| Within 8 Å of BH4/Fe | 0.131 | 1.000 | 0.565 |
| **Hypothesis (all 3)** | **0.114** | 1.000 | **0.557** |
| pLDDT ≥ 90 | 0.778 | 0.286 | 0.532 |

n = 490 pathogenic, 7 benign

Figure: `fig1_blind_controls.png`
Source: ClinVar; LOVD Global Variome; UCSC hg38 AlphaMissense and REVEL tracks

---

## REPLACE: "TREATMENT OPTIONS" table → **RESULTS 5 – Why the hypothesis fails**

Title: **The cofactor-region requirement is what breaks it**

- The hypothesis requires conserved **and** cofactor-site **and** model-disruptive
- That recovers **56 of 490** known pathogenic variants — it discards 434 true positives
  to gain specificity it cannot measure at n = 7
- Only **49 of 490** pathogenic variants lie within 8 Å of BH4 or Fe
- Pathogenic variants span the entire 452-residue protein, including the ACT regulatory
  domain and the C-terminal tetramerisation region

> *PAH* deficiency acts mainly by destabilising the fold, not by disrupting the active site.
> A hypothesis scoped to the cofactor pocket was always going to miss most of the disease.

Figure: `fig4_protein_map.png`
Source: UniProt P00439; PDB 1J8U; ClinVar

---

## REPLACE: "CLINICAL TRIAL PHASES" → **RESULTS 6 – VUS calls**

Title: **238 VUS, sorted by how much evidence converges**

| Call | n |
|---|---|
| Convergent — all 3 signals | 22 |
| Partial support — 2 of 3 | 63 |
| Weak / conflicting — 1 of 3 | 105 |
| No support — 0 of 3 | 48 |

Highest-confidence convergent VUS: **G344V, G344R, G247D, H290R, H290L, H285Q, L248P**
(all 100% conserved, AlphaMissense > 0.98, REVEL > 0.96)

Note that **H290R, H290L and H285Q alter the Fe-coordinating histidines themselves.**

Figure: `fig2_signal_separation.png`
Source: ClinVar; UCSC hg38 tracks. Full table: `vus_classifications.csv`

---

## REPLACE: "DATA AND STATISTICS" → **INTERPRETATION**

Title: **What the evidence supports — and what it cannot**

**Supports**
- A pretrained model alone separates known pathogenic from known benign *PAH* variants
  well (REVEL balanced accuracy 0.849)
- Convergence across three signals buys specificity at a severe cost in sensitivity
- Structural "confidence" is not structural evidence

**Cannot show**
- Whether any individual VUS is actually pathogenic — no functional data here
- Whether the three signals genuinely agree, since conservation and the model scores
  both read evolutionary constraint and are not independent
- True specificity, at n = 7 benign controls

---

## REPLACE: "IMPLICATIONS" (Dr. Jane Doe quotes) → **LIMITATIONS**

Title: **Limitations**

1. **Benign controls n = 7.** Each one moves specificity by 14 points. *PAH* is recessive;
   labs submit the variants that cause disease, so ClinVar holds just **one** benign missense call.
2. **The signals are not independent.** Conservation and AlphaMissense/REVEL both derive from
   alignments. ACMG/ClinGen guidance counts correlated predictors **once** — so "three lines
   of evidence" overstates what we have.
3. **Label leakage.** REVEL is trained on clinically labelled variants, so its score on ClinVar
   controls is optimistic. Its 0.849 is an upper bound.
4. **Conflicting evidence.** **P292H** is likely benign in LOVD yet 100% conserved, AlphaMissense
   0.957, REVEL 0.986 — the one false positive for both models. We cannot resolve it.
5. **Conservation depth.** 7 orthologues is far too few to rank constrained positions.
6. **ClinGen's *PAH* VCEP** caps computational evidence at supporting strength. **Nothing here
   reclassifies a VUS.**

Source: Zastrow et al. (2018) *Hum Mutat* 39:1569–1580, doi:10.1002/humu.23649

---

## REPLACE: "KEY MEMBERS" → **NEXT STEP**

Title: **Next step: test the 22 convergent VUS against measured enzyme activity**

- BIOPKU / PAHvdb records **in vitro residual *PAH* activity** for hundreds of variants
- Residual activity is the quantity that determines clinical severity — classic PKU,
  mild PKU, or mild hyperphenylalaninaemia
- Our pipeline predicts loss of function; residual activity measures it. That is an
  orthogonal, non-computational test of exactly these predictions
- Concretely: look up each of the 22 convergent VUS in PAHvdb; any with substantial residual
  activity is a false positive we can count

Sources: biopku.org/pah; Blau et al. (2016) *Hum Mutat* 37:508–515

---

## REPLACE: "RESULTS AND CONCLUSIONS" → **CONCLUSION**

Title: **How far can a pretrained model be trusted?**

- **Further than the convergence rule we proposed.** REVEL alone: 0.849. All three signals
  required together: 0.557, barely above chance.
- **The hypothesis is not supported as written.** Requiring the BH4-cofactor region discards
  89% of known pathogenic variants, because *PAH* disease is mostly destabilisation.
- **Two of our three signals cannot discriminate.** 76% of residues are fully conserved;
  pLDDT averages 89 across the protein.
- **But "trust it" is too strong.** The model's apparent accuracy is inflated by training on
  these same clinical labels, and we could only test specificity on 7 benign variants.

---

## REPLACE: "REFERENCES"

- Landrum MJ et al. ClinVar. *Nucleic Acids Res* (2018). https://www.ncbi.nlm.nih.gov/clinvar/
- Fokkema IFAC et al. LOVD v.3.0. *Hum Mutat* (2011). https://databases.lovd.nl/shared/genes/PAH
- UniProt Consortium. P00439 (PH4H_HUMAN). https://www.uniprot.org/uniprotkb/P00439
- Jumper J et al. AlphaFold. *Nature* 596:583–589 (2021). https://alphafold.ebi.ac.uk/entry/P00439
- Andersen OA et al. PDB 1J8U, *PAH* catalytic domain with BH4. https://www.rcsb.org/structure/1J8U
- Cheng J et al. AlphaMissense. *Science* 381:eadg7492 (2023).
- Ioannidis NM et al. REVEL. *Am J Hum Genet* 99:877–885 (2016).
- Zastrow DB et al. ClinGen IEM Working Group and the *PAH* gene. *Hum Mutat* 39:1569–1580 (2018).
- Blau N et al. Genetics of phenylketonuria. *Hum Mutat* 37:508–515 (2016).
- Nassar LR et al. UCSC Genome Browser. *Nucleic Acids Res* (2023). https://genome.ucsc.edu

---

## REPLACE: "THANKS" / contact slide → **APPENDIX: links to our work**

Title: **Reproduce this**

- **GitHub:** `<paste repo URL here>`
- **Colab notebook:** `<paste notebook URL here>`
- **Outputs in the repo:** `results/tables/blind_control_results.csv`,
  `results/tables/vus_classifications.csv` (all 238 calls),
  `results/tables/pah_integrated_table.csv` (765 variants × 34 fields)
- **Figures:** `results/figures/`
- **Data provenance:** `docs/DATA_SOURCES.md` — every input, and how to obtain it
- LOVD data is not redistributed; download instructions are in that file

*(Keep the Slidesgo attribution slide if you are on a free account.)*
