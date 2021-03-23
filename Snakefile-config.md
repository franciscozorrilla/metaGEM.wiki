The `config.yaml` [file](https://github.com/franciscozorrilla/metaGEM/blob/master/config.yaml) contains a list of parameters that are read in by the Snakefile. Instead of editing the Snakefile whenever you want to try to change some parameter, just create a new copy of the `config.yaml` file. Now thats what I call reproducibility.

The `config.yaml` file looks something like this:

```
path:
    root: /path/to/your/project/folder/on/the/cluster
    scratch: /path/to/temporary/or/scratch/directory/for/intermediate/files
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