The `cluster_config.json` [file](https://github.com/franciscozorrilla/metaGEM/blob/master/cluster_config.json) is designed to interact with the [SLURM workload manager](https://slurm.schedmd.com/overview.html) and contains parameters relevant to job submissions such as the number of core `n` per job, the memory `mem` of RAM per job, you cluster account name, etc.

The `cluster_config.json` file looks something like this:

```
{
"__default__" : {
        "account" : "your_account_name_on_the_cluster",
        "time" : "0-06:00:00",
        "n" : 48,
        "tasks" : 1,
        "mem" : 180G,
        "name"      : "DL.{rule}",
        "output"    : "logs/{wildcards}.%N.{rule}.out.log",
},
}
```