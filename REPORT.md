# How far can a pretrained model be trusted on *PAH* variants?

Computational replication and blind-control evaluation of a three-signal variant
interpretation pipeline for phenylalanine hydroxylase (*PAH*, UniProt P00439).

## Question

Do conservation, protein structure and a pretrained variant-effect model agree on which
*PAH* variants of uncertain significance disrupt the enzyme, and does that pipeline
correctly separate known pathogenic from known benign variants when run blind?

## Data

| Source | What was taken | n |
|---|---|---|
| ClinVar (NCBI E-utilities, `esearch`/`esummary`, db=clinvar) | *PAH* variants annotated missense by ClinVar's own molecular-consequence field | 809 records |
| | validated against P00439, deduplicated by protein change | 765 substitutions |
| LOVD Global Variome *PAH* (full download, 2026-12-03) | benign / likely-benign missense calls | 8 unique (7 with hg38 coordinates) |
| UniProt P00439 | reference sequence, ACT domain, Fe-binding residues | 452 aa |
| NCBI Protein (RefSeq) | *PAH* orthologues, 7 non-human species | 7 |
| AlphaFold DB (P00439) | per-residue pLDDT | 452 |
| PDB 1J8U | BH4 and Fe ion coordinates | 307 residues modelled |
| UCSC hg38 `alphaMissense_*`, `revel*` tracks | per-allele AlphaMissense and REVEL scores | 757 / 765 matched |

Set sizes after validation: **490** pathogenic/likely-pathogenic, **238** VUS, **1** benign
in ClinVar alone, **17** conflicting, **19** unclassified.

## Signals

1. **Conservation** — percentage of the 7 non-human orthologues keeping the human residue.
   The human sequence is excluded from its own denominator.
2. **Structure** — AlphaFold pLDDT, plus minimum heavy-atom distance to the BH4 cofactor
   and to the Fe ion in 1J8U. Residues within 8 A are the cofactor site.
3. **Pretrained model** — AlphaMissense (threshold 0.564) and REVEL (threshold 0.75).

## Blind control protocol

Labels on the 490 pathogenic and 7 benign controls were sealed, the table shuffled, and
every rule applied to the unlabelled data. Thresholds were fixed from publication before
unblinding. Only then were labels restored to score.

![blind control results](fig1_blind_controls.png)

**Figure 1.** Rule performance on blinded controls (n=490 pathogenic, n=7 benign).
Balanced accuracy is the mean of sensitivity and specificity. The three-signal hypothesis
is in red; the best rule in blue.

| rule                       |   TP |   FN |   FP |   TN |   sensitivity |   specificity |   balanced_acc |
|:---------------------------|-----:|-----:|-----:|-----:|--------------:|--------------:|---------------:|
| REVEL >= 0.75              |  412 |   78 |    1 |    6 |         0.841 |         0.857 |          0.849 |
| Conservation = 100%        |  443 |   47 |    3 |    4 |         0.904 |         0.571 |          0.738 |
| AlphaMissense >= 0.564     |  297 |  193 |    1 |    6 |         0.606 |         0.857 |          0.732 |
| Any 2 of 3 signals         |  289 |  201 |    1 |    6 |         0.59  |         0.857 |          0.723 |
| Within 8A of BH4 or Fe     |   64 |  426 |    0 |    7 |         0.131 |         1     |          0.565 |
| HYPOTHESIS (all 3 signals) |   56 |  434 |    0 |    7 |         0.114 |         1     |          0.557 |
| pLDDT >= 90                |  381 |  109 |    5 |    2 |         0.778 |         0.286 |          0.532 |

![signal separation](fig2_signal_separation.png)

**Figure 2.** AlphaMissense (a) and REVEL (b) scores by class. Bold tick is the group
median; dashed line is each score's published pathogenic threshold. Benign n=7.

![signal ceiling](fig3_signal_ceiling.png)

**Figure 3.** Why two of the three signals cannot discriminate. (a) 343 of 452 residues are
identical across all 7 orthologues. (b) pLDDT averages 89 with 282
residues above 90. Both signals are near-constant across the protein.

![protein map](fig4_protein_map.png)

**Figure 4.** Validated missense variants on the *PAH* sequence against AlphaMissense score.
Shaded band is the UniProt ACT domain; ticks mark residues within 8 A of BH4 or Fe in 1J8U.

## Findings

1. **The three-signal convergence hypothesis is not supported as stated.** Requiring
   conservation *and* cofactor-site location *and* an AlphaMissense call recovers only
   **56 of 490** known pathogenic variants (sensitivity 0.114). It is perfectly specific on
   these 7 benign controls, but balanced accuracy 0.557 is barely above chance.
2. **The restriction to the BH4-cofactor region is what breaks it.** Only 49 of 490
   pathogenic variants lie within 8 A of BH4 or Fe. Pathogenic variants are distributed
   across the whole fold (Figure 4), consistent with *PAH* deficiency acting largely through
   destabilisation rather than active-site disruption.
3. **The pretrained model alone outperforms the convergence rule.** REVEL >= 0.75 reaches
   balanced accuracy **0.849** (sensitivity 0.841, specificity 0.857); AlphaMissense >= 0.564
   reaches 0.732. Adding conservation and structure as required conjuncts makes it worse.
4. **pLDDT is not a variant-effect signal.** pLDDT >= 90 scores balanced accuracy 0.532,
   essentially chance. It measures AlphaFold's confidence in its own model, not whether a
   substitution is tolerated.
5. **Conservation is sensitive but not specific** (0.904 / 0.571), because 76% of *PAH*
   residues are fully conserved across these 8 species.
6. **22 of 238 VUS** are called disruptive by all three signals.

## Conflicting evidence

**P292H** is likely benign in LOVD, yet is 100% conserved, AlphaMissense 0.957 and
REVEL 0.986 — the single false positive for both predictors. Either the LOVD call or both
models are wrong here; the pipeline cannot settle it.

## Limitations

- **Benign controls are n=7.** Each one carries 14 percentage points of specificity, so every
  specificity figure here is coarse. *PAH* is recessive and laboratories rarely submit benign
  calls, which is why ClinVar holds only one.
- **The three signals are not independent.** Conservation and AlphaMissense/REVEL both read
  evolutionary constraint from alignments, so their agreement is partly built in. ACMG/ClinGen
  guidance counts correlated predictors once.
- **AlphaMissense and REVEL may have seen these labels.** REVEL is trained on clinically
  labelled variants, so performance on ClinVar controls is optimistic.
- **Conservation uses 7 orthologues**, far too few to rank constrained positions.
- **ClinGen's *PAH* Variant Curation Expert Panel** caps computational evidence as supporting
  strength; nothing here reclassifies a VUS on its own.

## Next step

Compare the 22 convergent VUS against measured residual *PAH* enzyme activity in
BIOPKU/PAHvdb, which records in vitro activity for hundreds of *PAH* variants. That is an
orthogonal, non-computational test of exactly the predictions this pipeline makes.

## Sources

- ClinVar, NCBI. https://www.ncbi.nlm.nih.gov/clinvar/
- LOVD Global Variome shared *PAH* database. https://databases.lovd.nl/shared/genes/PAH
- UniProt P00439. https://www.uniprot.org/uniprotkb/P00439
- AlphaFold Protein Structure Database, P00439. https://alphafold.ebi.ac.uk/entry/P00439
- PDB 1J8U (human PAH catalytic domain with BH4 and Fe). https://www.rcsb.org/structure/1J8U
- UCSC Genome Browser hg38 AlphaMissense and REVEL tracks. https://genome.ucsc.edu
- Zastrow et al. (2018) *Hum Mutat* 39:1569-1580, ClinGen *PAH* VCEP. doi:10.1002/humu.23649
