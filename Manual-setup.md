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
It is best to set up `metaWRAP` in its own isolated environment to prevent version conflicts with `metaGEM`. Note that `metaWRAP v1.3.2` has not migrated from python 2 to python 3 yet.
```
conda create -n metawrap
source activate metawrap
conda install -c ursky metawrap-mg=1.3.2
```

### `prokka-roary`
These *bonus* pangenome analysis tools caused version conflicts with the core tools in the `metagem` environment
```
conda create -n prokkaroary
source activate prokkaroary
conda install prokka roary
```

### Note that you will still have to install the three dependencies described in the [quickstart guide](https://github.com/franciscozorrilla/metaGEM/wiki/Quickstart).
