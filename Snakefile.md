The [Snakefile](https://snakemake.readthedocs.io/en/stable/) is the backbone of the `metaGEM` workflow. This [file](https://github.com/franciscozorrilla/metaGEM/blob/master/Snakefile) is the recipe book that contains all the instructions necessary to take inputs from one bioinformatic tool, process them, and pass them on to the next set of analyses. When experiencing errors, you should always look at what the Snakefile rule is trying to do in order to troubleshoot.

Snakefiles are split into rules, which are structured like this:

```
rule nameOfRule:  
    input:
        youCanHave = rules.previousRule.output,
        multipleInputs = f'{config["path"]["root"]}/{config["folder"]["qfiltered"]}'
    output:
        same = directory(f'{config["path"]["root"]}/{config["folder"]["concoct"]}/{{IDs}}/cov'),
        with = directory(f'{config["path"]["root"]}/{config["folder"]["metabat"]}/{{IDs}}/cov'),
        outputs = directory(f'{config["path"]["root"]}/{config["folder"]["maxbin"]}/{{IDs}}/cov')
    benchmark:
        f'{config["path"]["root"]}/benchmarks/{{IDs}}.ruleName.benchmark.txt'
    message:
        """
        Explanation of what the rule is trying to do goes here, usually with some warnings or word of caution.
        """
    shell:
        """
        # some bash code goes here that probably runs some super fancy algos
        """
```