## Manual installation

You can manually set up the environments with the following chunks of code.

### `metaGEM`

```
conda create -n metagem mamba
source activate metagem
mamba install python snakemake fastp megahit bwa samtools=1.9 kallisto concoct=1.1 metabat2 maxbin2 gtdbtk eukrep eukcc smeg motus
pip install --user memote carveme smetana
```

### `metaWRAP`

```
conda create -n metawrap
source activate metawrap
conda install -c ursky metawrap-mg=1.3.2
```

### `prokka-roary`

```
conda create -n prokkaroary
source activate prokkaroary
conda install prokka roary
```

### Note that you will still have to install the three dependencies described in the [automatic metaGEM setup page](https://github.com/franciscozorrilla/metaGEM/wiki/metaGEM-setup-automatic/).
