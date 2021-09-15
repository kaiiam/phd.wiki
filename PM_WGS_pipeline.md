`cd /xdisk/bhurwitz/mig2020/rsgrps/bhurwitz/kai/planet-microbe-functional-annotation/`


modify the cluster.yml and config.yml files

add `out` and `err` directories

Change `run_snakemake.sh` pm_env to `snakemake` and path for cd to my version.

copied matt's verison's `bowtie.simg` to my `singlarity` dir

bowtie index folder is in:
/xdisk/bhurwitz/mig2020/rsgrps/bhurwitz/planet-microbe-functional-annotation/data copy that into my version of the git repo so that the whole thing is portable

**submit the main snakemake job which will submit other jobs** need to make sure this isnt' submitting too many 

`sbatch run_snakemake.sh` //make sure to update the path in this to the repo

`squeue -u kblumberg`

`scancel job_ID_number`




# older
```
interactive

source ~/.bashrc

conda env create -f kraken2.yml

conda env create -f bracken.yml

conda env create -f pm_env.yml   // this failed make a new pm_env.yml with snakemake

# steps to create pm_env again do this in interactive
conda create -n pm_env

conda activate pm_env

conda install -n base -c conda-forge mamba

mamba create -c conda-forge -c bioconda -n snakemake snakemake
```

