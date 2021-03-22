# Welcome to the metaGEM wiki

## What is metaGEM?

metaGEM is a Snakemake-based workflow to generate high quality metagenome assembled genomes from short read paired-end data, reconstruct genome scale metabolic models, and perform community metabolic interaction simulations on high performance computing clusters. In the metaGEM publication we apply the workflow to lab culture, human gut, plant associated, bulk soil, and TARA oceans metagenomic samples.

## Tutorial

A detailed tutorial of the metaGEM core workflow is demonstrated [here](https://github.com/franciscozorrilla/unseenbio_metaGEM).

## Workflow
![](https://user-images.githubusercontent.com/35606471/103545679-ceb71580-4e99-11eb-9862-084115121980.jpeg)

Core:

0. [metaGEM setup](https://github.com/franciscozorrilla/metaGEM/wiki/0.-metaGEM-setup)
1. [Quality filter reads with fastp](https://github.com/franciscozorrilla/metaGEM/wiki/1.-Quality-filter-reads-with-fastp)
2. [Assembly with megahit](https://github.com/franciscozorrilla/metaGEM/wiki/2.-Assembly-with-megahit)
3. [Draft bin sets with CONCOCT, MaxBin2, and MetaBAT2](https://github.com/franciscozorrilla/metaGEM/wiki/3.-Draft-bin-sets-with-CONCOCT,MaxBin2,-and-MetaBAT2)
4. [Refine & reassemble bins with metaWRAP](https://github.com/franciscozorrilla/metaGEM/wiki/4.-Refine-&-reassemble-bins-with-metaWRAP)
5. [Taxonomic assignment with GTDB-tk](https://github.com/franciscozorrilla/metaGEM/wiki/5.-Taxonomic-assignment-with-GTDBtk)
6. [Relative abundances with bwa](https://github.com/franciscozorrilla/metaGEM/wiki/6.-Relative-abundances-with-bwa-and-samtools)
7. [Reconstruct & evaluate genome-scale metabolic models with CarveMe and memote](https://github.com/franciscozorrilla/metaGEM/wiki/7.-Reconstruct-&-evaluate-genome-scale-metabolic-models-with-CarveMe-and-memote)
8. [Species metabolic coupling analysis with SMETANA](https://github.com/franciscozorrilla/metaGEM/wiki/8.-Species-metabolic-coupling-analysis-with-SMETANA)

Bonus:

9. [Growth rate estimation with GRiD, SMEG, or CoPTR](https://github.com/franciscozorrilla/metaGEM/wiki/9.-Growth-rate-estimation)
10. [Pangenome analysis with prokka and roary](https://github.com/franciscozorrilla/metaGEM/wiki/10.-Pangenome-analysis-based-on-MAGs)
11. [Eukaryotic draft bins with EukRep and EukCC](https://github.com/franciscozorrilla/metaGEM/wiki/11.-Eukaryotic-draft-bins-with-EukRep-and-EukCC)

## Frequently asked questions

You can find answers to FAQs [here](https://github.com/franciscozorrilla/metaGEM/wiki/FAQs).


## Please cite

While the metaGEM publication is currently in the second round of revision please cite the pre-print if you use our pipeline in your research:

```
metaGEM: reconstruction of genome scale metabolic models directly from metagenomes
Francisco Zorrilla, Kiran R. Patil, Aleksej Zelezniak
bioRxiv 2020.12.31.424982; doi: https://doi.org/10.1101/2020.12.31.424982 
```