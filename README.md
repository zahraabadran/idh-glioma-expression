# Differential gene expression between IDH-mutant and IDH-wildtype gliomas

Analysis of TCGA glioma RNA-seq data, comparing tumors with and without
mutations in IDH1 or IDH2.

## Background

Gliomas are tumors arising from the brain's glial cells. A recurrent
mutation in the metabolic enzyme IDH1, and less often IDH2, causes the
enzyme to produce D-2-hydroxyglutarate instead of its normal product.
D-2HG blocks the enzymes that strip methyl marks off DNA and histones,
so the genome stays hypermethylated and the cells cannot finish
differentiating.

Since methylation controls which genes get transcribed, IDH-mutant
tumors should carry a distinct expression signature. IDH status also
separates gliomas into two groups with very different survival.

## Question

Which genes are expressed differently between IDH-mutant and
IDH-wildtype gliomas?

## Data

All data comes from UCSC Xena, TCGA Hub, cohort "TCGA Lower Grade Glioma
and Glioblastoma (GBMLGG)". Downloaded 23 December 2026.

Three files are used:

- Gene expression RNAseq, IlluminaHiSeq (702 samples, 20,530 genes)
- Phenotypes (1,148 samples)
- MC3 gene-level non-silent mutation calls (825 samples)

IDH status is not provided as a clinical variable in this cohort, so it
is derived from the mutation matrix. Any sample with a non-silent
mutation in IDH1 or IDH2 is labelled Mutant, everything else Wildtype.
Including IDH2 matters; 22 samples are mutant through IDH2 alone and
would otherwise be misclassified.

661 samples have both expression and mutation data: 426 Mutant and 235
Wildtype.

The data files are not tracked in this repository. Download them from
Xena and put them in data/raw.

## Repository layout

Raw downloads live in data/raw. Analysis notebooks are in notebooks.
Generated plots are written to results/figures.

## Setup

    pip install -r requirements.txt

## Status

- [ ] Load and inspect data
- [ ] Match expression and phenotype tables by sample ID
- [ ] Differential expression analysis
- [ ] Volcano plot

## References

Ceccarelli M et al. Molecular profiling reveals biologically discrete
subsets and pathways of progression in diffuse glioma. Cell 164:550-563
(2016).
