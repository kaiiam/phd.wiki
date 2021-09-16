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


### Debugging the snakemake pipeline steps should be:
1) Check the slurm output file and see which rule crashed
2) Check the error file and see if there's useful information about the crash
3) Check the log file (found at e.g. results/SRR4831664/step_01_trimming/log) for specific information about the running of that step's executable.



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

### snakemake conda env

`conda install -n base -c conda-forge mamba` install mamba to install snakemake

`mamba create -c conda-forge -c bioconda -n snakemake snakemake` install snakemake this made a new conda environment called snakemake

`conda install -c conda-forge biopython` added bioptyon

`conda install -c anaconda java-1.7.0-openjdk-cos6-x86_64 ` also added java from [here](https://stackoverflow.com/questions/60755086/how-to-get-java-executable-via-conda#60755422) and [here](https://anaconda.org/anaconda/java-1.7.0-openjdk-cos6-x86_64).  this didn't stay after loging back in didn't get added to PATH? Try `conda install -c conda-forge openjdk`

### other

interpro docs https://interproscan-docs.readthedocs.io/en/latest/UserDocs.html [bash script](https://github.com/ebi-pf-team/interproscan/blob/ff63535bfdaba64f9b48fc0c505f2ade85bd9d64/core/jms-implementation/support-mini-x86-32/interproscan.sh#L31)

`scp kblumberg@sftp.hpc.arizona.edu:/xdisk/bhurwitz/mig2020/rsgrps/bhurwitz/kai/planet-microbe-functional-annotation/bash/check_qc.sh .`