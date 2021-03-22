# Welcome to the metaGEM wiki

## What is metaGEM?

metaGEM is a Snakemake-based workflow to generate high quality metagenome assembled genomes from short read paired-end data, reconstruct genome scale metabolic models, and perform community metabolic interaction simulations on high performance computing clusters.

## Workflow
![](https://user-images.githubusercontent.com/35606471/103545679-ceb71580-4e99-11eb-9862-084115121980.jpeg)

Core:

0. metaGEM setup
1. Quality filter reads with fastp
2. Assembly with megahit
3. Draft bin sets with CONCOCT, MaxBin2, and MetaBAT2
4. Refine & reassemble bins with metaWRAP
5. Taxonomic assignment with GTDB-tk
6. Relative abundances with bwa
7. Reconstruct & evaluate genome-scale metabolic models with CarveMe and memote
8. Species metabolic coupling analysis with SMETANA

Bonus:

9. Growth rate estimation with GRiD, SMEG, or CoPTR
10. Pangenome analysis with prokka and roary
11. Eukaryotic draft bins with EukRep and EukCC

## Frequently asked questions

You can find answers to FAQs [here](https://github.com/franciscozorrilla/metaGEM/wiki/FAQs).