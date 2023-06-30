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
/qib/platforms/Informatics/transfer/incoming/evelien_stuff/MMBDTP/contigs_5k.fasta
```
We'll run the `end-to-end` pipeline of geNomad on the `contigs_5k.fasta` file. 
```{bash}
genomad end-to-end --cleanup --splits 8 ~/transfer/incoming/evelien_stuff/MMBDTP/contigs_5k.fasta genomad_output genomad_output ~/transfer/incoming/evelien_stuff/MMBDTP/genomad/genomad_db/
```

Running the pipeline might take a while. You might want to check how big the file is and how many contigs there are.  

❓ How would you use the command line to check the number of contigs?

💡 You can use the [seqfu](https://telatin.github.io/seqfu2/) utilities for a lot of your sequence-based investigations. 

For your convenience, I've already run geNomad. Check here:
```{bash}
/qib/platforms/Informatics/transfer/incoming/evelien_stuff/MMBDTP/genomad/genomad_output/
```

### GeNomad output
geNomad produces a lot of files and folders, even when running it with the `--cleanup` flag that removes intermediary files. 

Let's have a look at the summary directory with the file `contigs_5k_virus_summary.tsv`. 

## Phanta
Unfortunately, Phanta is down for maintenance until July 3rd 2023, so you will have to try this on your own time. 

## MetaPhage
The reads to report pipeline MetaPhage is currently being redeveloped but the original version still works. The documentation is extremely comprehensive, so need to for me to elaborate here.   
If you can't get the pipeline installed, it is worth checking out the workflow itself. For your application it might be more useful to use only some of the underlying freeware programme components. 

⚠️ The pipeline requires [Nextflow](https://www.nextflow.io/) to be installed first to run the different modules/programmes.

What do you need to run the pipeline?
- read files
- a csv file to describe your metadata including the read file names
- a config file that can be generated using a custom python script, see explanation [here](https://mattiapandolfovr.github.io/MetaPhage/new)
- the databases for classification





