You can manually set up the environments with the following chunks of code.

### `metaGEM`
Conda can take *ages* to solve environment dependencies when installing many tools at once, we can use [mamba](https://github.com/mamba-org/mamba) instead for faster installation:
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

### Note that you will still have to install the three dependencies described in the [quickstart guide](https://github.com/franciscozorrilla/metaGEM/wiki/Quickstart).
