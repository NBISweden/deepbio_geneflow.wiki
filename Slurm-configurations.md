The workflow uses the `slurm` snakemake profile to submit and monitor jobs on HPC clusters using the Slurm workload manager. 

The easiest way to run this workflow on such a cluster is to edit the `account` id in the `config/cluster.yaml` file to your project id. Then execute snakemake with `--profile slurm` on the command line, as such:

```bash
snakemake --configfile myconfig.yaml --profile slurm -j 10
```