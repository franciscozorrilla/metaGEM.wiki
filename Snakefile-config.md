The `config.yaml` [file](https://github.com/franciscozorrilla/metaGEM/blob/master/config.yaml) contains a list of parameters that are read in by the Snakefile. Instead of editing the Snakefile whenever you want to try to change some parameter, just create a new copy of the `config.yaml` file. Now thats what I call reproducibility.

The `config.yaml` file looks something like this:

```
path:
    root: /path/to/your/project/folder/on/the/cluster
    scratch: $SCRATCH_FOLDER_VARIABLE_SPECIFIC_TO_YOUR_CLUSTER
folder:
    data: dataset
    logs: logs
    assemblies: assemblies
    ...
scripts:
    kallisto2concoct: kallisto2concoct.py
    prepRoary: prepareRoaryInput.R
    binFilter: binFilter.py
    ...
cores:
    fastp: 4
    megahit: 48
    crossMap: 24
    ...
params:
    cutfasta: 10000
    assemblyPreset: meta-sensitive
    assemblyMin: 1000
    ...
envs:
    metagem: metagem
    metawrap: metawrap
    prokkaroary: prokkaroary
```

## `path`

### `root`

The `root` path will be automatically set by the `metaGEM.sh` parser to be the current folder you are submitting jobs from. 
This is where folders will be created to store the generated files:

```
~/cluster_login_home/
|-project_X/
|--root/
|---logs
|---dataset
|---qfiltered
|---assemblies
...
```

### `scratch`

The `scratch` path is cluster specific, and you will likely need to consult your the wiki for your institutions cluster to determine how it should be set. Generally there should be some directory for high I/O jobs, usually called something like `$SCRATCHDIR` or `$TMPDIR` or `$TMP`. The `Snakefile` assumes that this variable has a unique location for each job submission. You should *not* set the `scratch` path to be a specific directory if you are submitting jobs in parallel, as this may result in multiple jobs copying and reading files from the same temporary directory and result in errors.

## `folder`

This is simply a list of all the subfolders that are used/created throughout the `metaGEM` workflow. You can generate these folders by running:

```
metaGEM.sh -t createFolders
```

## `scripts`

This contains a list of all the [scripts](https://github.com/franciscozorrilla/metaGEM/tree/master/scripts) or important files present in the `scripts` folder that are used throughout the `metaGEM` workflow.