# Data sources and how to obtain them

Nothing in `data/` is committed. Each file below is fetched at run time or downloaded by hand.

| Source | Access | Committed? |
|---|---|---|
| ClinVar *PAH* missense variants | NCBI E-utilities at run time (`esearch`/`esummary`, `db=clinvar`, term `PAH[gene] AND "missense variant"[molecular consequence]`) | no, fetched |
| UniProt P00439 sequence + features | `https://rest.uniprot.org/uniprotkb/P00439.json` | no, fetched |
| *PAH* orthologues (7 species) | NCBI Protein RefSeq via E-utilities | no, fetched |
| AlphaFold model + pLDDT | `https://alphafold.ebi.ac.uk/api/prediction/P00439` | no, fetched |
| PDB 1J8U (BH4 + Fe) | `https://files.rcsb.org/download/1J8U.cif` | no, fetched |
| AlphaMissense, REVEL | UCSC hg38 tracks `alphaMissense_{A,C,G,T}`, `revel{A,C,G,T}` | no, fetched |
| LOVD *PAH* full download | **manual** | **no — see below** |

## LOVD

Go to https://databases.lovd.nl/shared/genes/PAH and use **Download all this gene's data**.
Save the file into `data/`. Do not commit it: LOVD's terms state that the database contents are
the intellectual property of the individual submitters and curators, and that redistribution
without written permission is copyright infringement. Scripted scraping of LOVD is prohibited;
the download link is the sanctioned route.

## Environments

BLAST (`blast.ncbi.nlm.nih.gov`) was unreachable from the environment this analysis ran in, so
orthology is verified by global pairwise identity to human rather than by BLAST. In Google Colab
BLAST and the ClinVar bulk FTP file are both reachable, and either route gives the same variant set.
