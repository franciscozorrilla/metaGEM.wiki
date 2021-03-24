## Automated installation

Clone this repository to your HPC or local computer and run the `env_setup.sh` script:

```
git clone https://github.com/franciscozorrilla/metaGEM.git # Download metaGEM repo
cd metaGEM # Move into metaGEM directory
rm -r .git # Remove ~250 Mb of uneeded git history files
bash env_setup.sh # Run automated setup script
```

This script will set up 3 conda environments, `metagem`, `metawrap`, and `prokkaroary`, which will be activated as required by Snakemake jobs.

## Tools requiring additional configuration

Please note that you will need to set up the following tools/databases to run the complete core metaGEM workflow:

### 1. CheckM

`CheckM` is used extensively within the `metaWRAP` modules to evaluate the output of various intermediate steps. Although the `CheckM` package is installed in the `metawrap` environment, the user is required to download the `CheckM` database and run `checkm data setRoot <db_dir>` as outlined in the [`CheckM` installation guide](https://github.com/Ecogenomics/CheckM/wiki/Installation#how-to-install-checkm).

### 2. GTDB-Tk

`GTDB-Tk` is used for taxonomic assignment of MAGs, and requires a database to be downloaded and configured. Please refer to the [installation documentation](https://ecogenomics.github.io/GTDBTk/installing/index.html) for detailed instructions.

### 3. CPLEX

Unfortunately `CPLEX` cannot be automatically installed in the `env_setup.sh` script, you must install this dependency manually within the metagem conda environment. GEM reconstruction and GEM community simulations require the `IBM CPLEX solver`, which is [free to download with an academic license](https://www.ibm.com/academic/home). Refer to the [`CarveMe`](https://carveme.readthedocs.io/en/latest/installation.html) and [`SMETANA`](https://smetana.readthedocs.io/en/latest/installation.html) installation instructions for further information or troubleshooting. Note: `CPLEX v.12.8` is recommended.

## Testing your installation

To make sure that the basics have been properly configured, you can try running some simple Snakefile rules using the `metaGEM.sh` parser.

For example, if you want to create subfolders for intermediate/result files, one can use:

```
bash metaGEM.sh -t createFolders
```

Next, assuming you have downloaded a number of paired end reads into the `dataset` folder, one can organize the folder into sample-specific subfolders using the following:

```
bash metaGEM.sh -t organizeData
```

## Config files

Make sure to properly configure the following files 

### Snakemake config file `config.yaml`
`[This file](https://github.com/franciscozorrilla/metaGEM/wiki/Snakefile-config)` handles all the tunable parameters, subfolder names, paths, and more. 

### Cluster config file `cluster_config.json`
 `[This file](https://github.com/franciscozorrilla/metaGEM/wiki/Cluster-config)` handles parameters for submitting jobs to the cluster workload manager.