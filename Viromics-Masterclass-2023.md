# Viromics Masterclass for MMBDTP 2023

The goal of this masterclass is to give an introduction to viromics analyses using a command-line environment. We will be using QIB Cloud VMs for this workshop. 

## Setting up the VM
Prerequisites:
Install conda and mamba which are needed for the installation of the programmes we will use in this session. 

The programmes we will use in this session are:
- [Phanta](https://github.com/bhattlab/phanta) 
- [genomad](https://portal.nersc.gov/genomad/index.html)
- [MetaPhage](https://mattiapandolfovr.github.io/MetaPhage/)

You can install one of them on your own VM to give it a try. 

## geNomad
First, check if geNomad installation was successful and check out the help text.

```{bash}
conda activate genomad
genomad --help
```

The geNomad database and the contigs we will use are available from the Informatics transfer staging area:
```{bash}
/qib/platforms/Informatics/transfer/incoming/evelien_stuff/MMBDTP/genomad/genomad_db/
/qib/platforms/Informatics/transfer/incoming/evelien_stuff/MMBDTP/scaffolds.fasta
```
We'll run the `end-to-end` pipeline of geNomad on the `scaffolds.fasta` file. 
```{bash}
genomad end-to-end --cleanup --splits 8 ~/transfer/incoming/evelien_stuff/MMBDTP/scaffolds.fasta genomad_output ~/transfer/incoming/evelien_stuff/MMBDTP/genomad/genomad_db/
```




