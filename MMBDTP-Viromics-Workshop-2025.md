# MMBDTP Viromics Workshop 2025

This workshop was created by:

- Evelien Adriaenssens
- Andrea Telatin
- Ryan Cook

and is supported by Raphael Hans Lwesya. 

Support for the workshop was provided by [CLIMB](https://www.climb.ac.uk/getting-started/).

CLIMB allows us to run the entire workshop from your browser, using
Linux terminals (but Jupyter notebooks and R Studio are available too). To learn
more about the system, you can [check their documentation](https://docs.climb.ac.uk/).

---
  
## Finding the Input Files

We will be using contigs and read files from one of our own studies on bacteriophages in the human gut, published in [Microbial Genomics](https://www.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.001236). For the sake of this workshop, we will be using Illumina reads and assemblies only.  

The files that we will be using are in the shared space in a folder called `inputs`. There are two ways of getting to them.  
Using a relative path from your home directory, you can find the folder here: `/shared-team/2025_training/week3/input`
Using an absolute path: `/shared/team/2025_training/week3/input`

Have a look at the `assembly`directory.

Now, after inspecting the files, we are going to make a symbolic link for our input so it reflects as an easy path for us without the need to copy those huge input files.

We all have a directory with the structure `/shared/team/users/{your_name}/`, where `{your_name}` is the name of the directory, which should be your name unless you chose otherwise. 

`ln -s /shared/team/2025_training/week3/input /shared/team/users/{your_name}/`

Now you should be able to see the directory input having one .fa file and one subdirectory containing six .gz files on your immediate access
 `ls -R /shared/team/users/{your_name}/input`

## Installing and Running Tools on the Notebook Server

Most bioinformatic programmes aren't a single standalone tool; they're built on top of other programmes and libraries.
Because these additional programmes/libraries are essential for the programme to run, they're called "dependencies".
The version of these dependencies can vary from programme to programme.

For example, programme x may need samtools v1.2.0 to be able to run,
but programme y may need samtools v0.9.3, and programme y may be unable to run with samtools v1.2.0.

For this reason, many bioinformatic tools are installed using a package manager.
The most widely used are conda and mamba. These are helpful managers which install
the specific versions you need and save them into their own space (an "environment").
We can then "activate" this environment, so our system knows where to grab the correct versions of the dependencies.

This is a very important concept in managing the installation/usage of different bioinformatic tools and it may be worth [reading further on this](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#activating-an-environment).

First, we'll activate the environment. 
We all have the environment `qc_env` with `SeqFu` installed. You can activate the environment by running `conda activate qc_env`. If, for some reason, yours isn't working, no need to start the installation; just activate using a path provided use `vim /shared/team/users/envs.txt' to open the text file then copy the path then close the text file by writting `:q` to quite then run `/shared/team/users/{your_name}/input` to activate the environment. Just to remind you that you can use the left panel to navigate and click this file to open. 

#then copy the qc_env path and use that to activate the environment
conda activate {/path/to/env}
```
If you wish to install yours (Read more about the tool [here](https://telatin.github.io/seqfu2/)).
```{bash}
mamba create -n seqfu -c conda-forge -c bioconda "seqfu>1.0" -y
conda activate seqfu
``` 


### Investigating and manipulating files with SeqFu

SeqFu has many different utilities, as you have already experienced several. You may have another tool that does the same thing. For now, we'll use this tool, because we know it works (and it was made by a phriend). 

Let's run SeqFu stats on the input files:

```{bash}
cd /shared/team/users/{your_name}/input
seqfu stats -n human_gut_assembly.fa
```

When we're finished using this programme, we can deactivate the conda environment:

```{bash}
conda deactivate
```

When deactivating an environment, you do not need to specify the name; this is only true when activating an environment.

### geNomad

We will be using geNomad to identify bacteriophages and plasmids in genome/microbiome/virome assemblies. The tool is very easy to install; check the documentation [here](https://portal.nersc.gov/genomad/installation.html).

GeNomad can be installed as following (here, the creation of the environment and installation are done in one go). Have you seen that ```{bash} -y``` at the end of the command? That will automatically accept the installation, removing the need for you to do so:

```{bash}
mamba create -n genomad -c conda-forge -c bioconda genomad -y
```

As with any conda/mamba environment, you will need to activate the environment to use the programmes within:

```{bash}
conda activate genomad
```  

You can now check whether the programme was installed well and is functioning by invoking the help message.

```{bash}
genomad --help
```

Typical usage looks like this (remember to use `genomad --help` to look at the options/parameters you can choose, and remember to modify the command to suit your own inputs, outputs and desired options):

```{bash}
genomad end-to-end --cleanup --splits 4 --relaxed <INPUT.fa> <PATH/TO/OUTPUT/DIRECTORY> <PATH/TO/GENOMAD-DB>

# example: genomad end-to-end --cleanup --splits 4 --relaxed /shared/team/users/{your_name}/input/human_gut_assembly.fa ~/genomad_output/ /shared/team/db/genomad/genomad_db/
```

Genomad produces a lot of outputs. Let's explore!

### [optional] Checking quality of genomes with CheckV
We'll skip this step now and will only perform the quality checks after we have dereplicated our predicted virus genomes. 


### Dereplication/deduplication of genomes to vOTUs 

It is commonplace in virome analyses to cluster similar sequences together at the approximate level of species. These clustered sequences are referred to as viral operational taxonomic units (vOTUs). To do this, we're going to use a combination of [BLAST](https://www.ncbi.nlm.nih.gov/books/NBK279690/) and python scripts that are available alongside [CheckV](https://bitbucket.org/berkeleylab/checkv/src/master/). Note that the two python scripts we're using can be found in `/shared/team/scripts`.

To start off with, create a new folder called `deduplication` and move into the folder. 

First, create a blast+ database:

```{bash}
makeblastdb -in <PATH/TO/my_seqs.fna> -dbtype nucl -out my_db
```

Next, use megablast from blast+ package to perform all-vs-all blastn of sequences:

```{bash}
blastn -query <PATH/TO/my_seqs.fna> -db my_db -outfmt '6 std qlen slen' -max_target_seqs 10000 -out my_blast.tsv -num_threads 4
```

Next, calculate pairwise ANI by combining local alignments between sequence pairs:

```{bash}
python /shared/team/2025_training/week3/scripts/anicalc.py -i my_blast.tsv -o my_ani.tsv
```

Finally, perform UCLUST-like clustering using the [MIUVIG recommended-parameters](https://www.nature.com/articles/nbt.4306) (95% ANI + 85% AF):

```{bash}
python /shared/team/2025_training/week3/scripts/aniclust.py --fna <PATH/TO/my_seqs.fna> --ani my_ani.tsv --out my_clusters.tsv --min_ani 95 --min_tcov 85 --min_qcov 0
```

Take a look at the `my_clusters.tsv` file, this contains two tab-delimitied columns (i.e. separated by tabs). The first is a representative sequence for each cluster, this is what we're interested in. To get them, we'll use an awk command to get the first column and write it to a new file called `my_vOTUs.txt`:

```{bash}
awk '{print $1}' my_clusters.tsv > my_vOTUs.txt
```

We can then use a handy utility in `seqfu` called `seqfu list`, which is already installed (remember to activate the environment)! This will take a list of sequence IDs and extract the matching seqs from a fasta file:

```{bash}
seqfu list my_vOTUs.txt <PATH/TO/my_seqs.fna> > my_vOTUs.fa
```  
  
### Checking quality of vOTU genomes with CheckV

Now that we have some predicted viruses that are representives of vOTUs, let's look at their completeness!  
[CheckV](https://bitbucket.org/berkeleylab/checkv/src/master/) is a tool developed to assess the quality and completeness of viral genomes assembled from viromes/metagenomes.

We can once again install using mamba/conda as below:
  
```{bash}
mamba create -n checkv -c conda-forge -c bioconda checkv
```

Now remember to activate the environment and invoke the help message (similar to geNomad above...). Once you've done that, typical usage looks a bit like this:

```{bash}
checkv end_to_end my_vOTUs.fa <OUTPUT_DIRECTORY> -d </PATH/TO/CHECKV/DB> -t 8
```

Reminders:  
- We are using the vOTUs, but could do this directly on the genomad predicted virus genomes as well  
- You can choose your own output directory, but best to put it in your home directory
- The path to the CheckV database is `/shared/team/db/checkV/checkv-db-v1.5/`
  
Let's have a look at the summary output file.

#### [optional] Removing low-quality predictions

If you decide, after looking at the CheckV quality summary, that you want to remove some of the vOTUs from the dataset, you can do it now. Ryan made a little script that uses the tsv file as input, together with the chosen minimum quality score, to subset a list. You can then use the same `seqfu list` approach to subset the fasta file of your vOTUs. 

```{bash}
bash /shared/team/scripts/filt.sh <PATH/TO/tsv> [Minimum Quality] > filter.txt
seqfu list filter.txt <PATH/TO/my_vOTUs.fa> > my_filtered_vOTUs.fa
```

### Minimap2 and Samtools

The easiest way to define the presence/absence of vOTUs within a sample and then estimate their abundance is by mapping the reads back to the assembly. There are loads of mappers/aligners available ([BWA](https://github.com/lh3/bwa), [bowtie2](https://github.com/BenLangmead/bowtie2), and [bbmap](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/bbmap-guide/) to name a few), but we're going to use [Minimap2](https://github.com/lh3/minimap2). Whatever mapper you use, you'll likely use [samtools](https://github.com/samtools/samtools) to process the output.

The reads can be found here: `/shared/team/2025_training/week3/input/reads`. There are forward and reverse Illumina reads for three samples. 

Here you can create an environment with both minimap2 and samtools installed:

```{bash}
mamba create -n mapping -c conda-forge -c bioconda minimap2 samtools
```

Remember to activate the environment and invoke the help menus as we have done previously. This is a great way to test that you're in the correct environment and your programmes have installed successfully.

A typical minimap2 command looks like this:

```{bash}
minimap2 -x sr -a -t 8 <MY_VOTUS.fa> <sample_X_R1.fq.gz> <sample_X_R2.fq.gz> | samtools view -bS -F4 - | samtools sort -\@ 16 - -o <sample_X.bam>
```

There's a lot going on in this command (because it's actually three commands separated by pipes (`|`):open_mouth:), be sure to look up what pipes are, and what the minimap2 parameters might be doing).

The alignments will be saved in BAM files. You should look up what BAM files are and what the difference is between BAM and SAM...

Run this comment for the three samples. 

:info: In cases where you have a lot of samples, you would write a for loop to run all of them in sequence in one go, or use `parallel` to run the commands from a text file. 

### Generating a counts table for diversity analyses

We will take the .bam files and use these to see how many reads map to each of these vOTUs. 

#### CoverM
We will use [CoverM](https://github.com/wwood/CoverM) to calculate the relative abudances of the vOTUs in each of the samples. 

```{bash}
mamba create -n coverm -c conda-forge -c bioconda coverm
```
As inputs for CoverM, we will use the bam files we have just generated. CoverM also allows you to do the mapping, but since we've already done that, no need to redo it. 

```{bash}
coverm contig --methods mean --bam-files sample_1.bam sample_2.bam sample_3.bam > coverm_mean.tsv
coverm contig --methods tpm --bam-files sample_1.bam sample_2.bam sample_3.bam > coverm_tpm.tsv
```
You could now further filter the mapping results to only report contigs that have a certain percentage of their genome covered by reads or have a minimum percentage identity for the mapped reads. 
We are not going to do that now, but you can read about it on the [coverm filter](https://wwood.github.io/CoverM/coverm-filter.html) page. 

#### Diversity analyses
We will not have time for these analyses today, but you could try it for yourself. Use the counts table from CoverM to feed into the r package vegan for example. 


### Phage genome annotation with PHAROKKA

There are many annotation tools available for microbial genomes, with [Prokka](https://github.com/tseemann/prokka) being most widely used, although the bacterial world seems to be shifting towards [bakta](https://github.com/oschwengers/bakta) as a successor to Prokka, and the phage/virus equivalent is [Pharokka](https://github.com/gbouras13/pharokka). In brief, an annotation pipeline performs two main steps:

1: Predict what the coding regions are
2: Attempt to assign function to the coding regions

You may remember from the previous steps that genomad and checkv already include an annotation step, because they need to compare predicted protein sequences to known virus proteins (and other proteins) to identify hallmark genes. What these programmes are not meant for is the second step, functional annotation. 

We're going to use Pharokka to annotate some of our viruses and then inspect the outputs. It can be installed as following:

```{bash}
mamba create -n pharokka -c conda-forge -c bioconda pharokka
```

Database can be found in `/shared/team/db/pharokka_db`

Typical usage looks like this:

```{bash}
pharokka.py -i my_really_cool_virus.fa -o my_really_cool_annotated_phage_output_directory -d /shared/team/db/pharokka_latest -t 4 -g prodigal-gv 
```

Smashed through this? Look at the [Pharokka](https://github.com/gbouras13/pharokka) documentation and try out `pharokka_plotter.py`...
You can also give Phold a try on the Google Collab notebook. 


### What else can I found out about my viruses?

One thing we can do is investigate if our viruses are likely temperate or obligately lytic (some say virulent). There's a few different tools for this but we can use [phageleads](https://phageleads.dk/) as it has a nice online version: [https://phageleads.dk/](https://phageleads.dk/)

Also take a look at [bacphlip](https://github.com/adamhockenberry/bacphlip) or think about what specific genes you can look for to indicate if a virus is likely temperate or not (i.e. what kind of machinery would be needed?)

Our viruses are uncultured, so we don't know which hosts they may have came from. We can make an _in silico_ prediction of the hosts using a number of different methods (e.g. CRISPR hits, nucleotide frequencies, similarity to host (or other viruses)). No tools for this are perfect and results should always be interpreted with a pinch of salt. Thankfully, Simon Roux has bundled all of the tools we might use into a single pipeline called [iPHoP](https://bitbucket.org/srouxjgi/iphop/src/main/). This can be installed using...

```{bash}
# mamba create -c conda-forge -c bioconda -n iphop_env python=3.8 iphop
```

⚠️ We will not run iPHoP as the database is 350Gb :O
