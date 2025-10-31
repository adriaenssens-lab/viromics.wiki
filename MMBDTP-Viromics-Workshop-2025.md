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
Using a relative path from your home directory, you can find the folder here: `/shared/team/2025_training/week3/input`
Using an absolute path: `/shared/team/2025_training/week3/input`

Have a look at the `input` directory.

Now, after inspecting the files, we are going to make a symbolic link for our input so it reflects as an easy path for us without the need to copy those huge input files.

But before that, let us make our lives easier as we proceed, we will export our working directory to a simple variable. This will save us from typing long paths every time. We all have a directory with the structure `/shared/team/users/{your_name}/`, where `{your_name}` is your personal directory.

```bash
export WD=/shared/team/users/{your_name}/
```
 Now, instead of writing our full path to our personal directories, we will write `$WD`. To link the input directory, we will do: 

```bash
ln -s /shared/team/2025_training/week3/input $WD
```

Now you should be able to see the directory input having one .fa file and one subdirectory containing six .gz files on your immediate access
 ```bash
ls -R $WD/input
```




## Installing and Running Tools on the Notebook Server

First, we'll activate the environment.  
We all have the environment `qc_env` with `SeqFu` installed.  
You can activate the environment by running:

```bash
conda activate qc_env
```

<details>
<summary>Your qc_env not activating? Don't worry, click me
</summary>
If, for some reason, yours isn't working, no need to start the installation.  
Just activate using a path provided — open the text file by running:

```bash
vim /shared/team/users/envs.txt
```

Copy the `qc_env` path, then close the text file by writing `:q` to quit.  
Next, run the following to activate the environment:

```bash
conda activate {/path/to/env}
```


Just a reminder: If you don't like complicated stuff, you can use the left panel to navigate and click this file to open and copy the installed environment path.
</details> 


<details>
  <summary>You are not satisfied with the first alternative, but are still searching for seqfu? Click me</summary>
If you don’t have `seqfu` or prefer not to use the shared environment, you can install it in your own environment (not recommended as it may take a long time to resolve sometimes, if you can use the available path to activate the environment)
 and install it using:

```{bash}
mamba create -n seqfu -c conda-forge -c bioconda "seqfu>1.0" -y
conda activate seqfu
```
</details> 
You can read more about the tool https://telatin.github.io/seqfu2/.


### Investigating and manipulating files with SeqFu


SeqFu has many different utilities, as you have already experienced for the past few days. You may have another tool that does the same thing. For now, we'll use this tool, because we know it works (and it was made by a phriend). 

Let's run SeqFu stats on the input files:

```{bash}
cd $WD/input
seqfu stats -n human_gut_assembly.fa
```

When we're finished using this programme, we can deactivate the conda environment:

```{bash}
conda deactivate
```

When deactivating an environment, you do not need to specify the name; this is only true when activating an environment.

### geNomad

We will be using geNomad to identify bacteriophages and plasmids in genome/microbiome/virome assemblies. The tool is very easy to install; check the documentation [here](https://portal.nersc.gov/genomad/installation.html).

GeNomad can be installed as follows (here, the creation of the environment and installation are done in one go). Have you seen that `-y` at the end of the command? That will automatically accept the installation, removing the need for you to do so manually once dependencies have been fetched:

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

```
 Here is the path to the genomad database, `/shared/team/db/genomad/genomad_db/`


<details>
  <summary>Wanna help on this</summary>

You can run something similar to this

```{bash}
genomad end-to-end --cleanup --splits 4 --relaxed $WD/input/human_gut_assembly.fa $WD/genomad_output/ /shared/team/db/genomad/genomad_db/
```
</details> 


Genomad produces a lot of outputs. Let's explore!

### [optional] Checking quality of genomes with CheckV
We'll skip this step now and will only perform the quality checks after we have dereplicated our predicted virus genomes. 


### Dereplication/deduplication of genomes to vOTUs 

It is commonplace in virome analyses to cluster similar sequences together at the approximate level of species. These clustered sequences are referred to as viral operational taxonomic units (vOTUs). To do this, we're going to use a combination of [BLAST](https://www.ncbi.nlm.nih.gov/books/NBK279690/) and Python scripts that are available alongside [CheckV](https://bitbucket.org/berkeleylab/checkv/src/master/). Note that the two Python scripts we're using can be found in `/shared/team/2025_training/week3/scripts/`.

CheckV automatically installs **BLAST+** as a dependency, so you don’t need to install BLAST separately. Even though we are not using CheckV directly at this step, we need to install and activate its environment because it contains the required BLAST tools. We can once again install using Mamba as below:
  
```{bash}
mamba create -n checkv -c conda-forge -c bioconda checkv
```
To start off with, create a new folder called `deduplication` and move into the folder. 

Now you can run blast+ commands
First, create a blast+ database:

```{bash}
makeblastdb -in <PATH/TO/my_seqs.fna> -dbtype nucl -out $WD/my_db
```

Next, use megablast from the blast+ package to perform all-vs-all blastn of sequences:

```{bash}
blastn -query <PATH/TO/my_seqs.fna> -db $WD/my_db -outfmt '6 std qlen slen' -max_target_seqs 10000 -out $WD/my_blast.tsv -num_threads 4
```

Next, calculate pairwise ANI by combining local alignments between sequence pairs:

```{bash}
python /shared/team/2025_training/week3/scripts/anicalc.py -i $WD/my_blast.tsv -o $WD/my_ani.tsv
```

Finally, perform UCLUST-like clustering using the [MIUVIG recommended-parameters](https://www.nature.com/articles/nbt.4306) (95% ANI + 85% AF):

```{bash}
python /shared/team/2025_training/week3/scripts/aniclust.py --fna <PATH/TO/my_seqs.fna> --ani $WD/my_ani.tsv --out $WD/my_clusters.tsv --min_ani 95 --min_tcov 85 --min_qcov 0
```

Take a look at the `my_clusters.tsv` file, which contains two tab-delimited columns (i.e. separated by tabs). The first is a representative sequence for each cluster; this is what we're interested in. To get them, we'll use an awk command to get the first column and write it to a new file called `my_vOTUs.txt`:

```{bash}
awk '{print $1}' $WD/my_clusters.tsv > $WD/my_vOTUs.txt
```

We can then use a handy utility in `seqfu` called `seqfu list`, which is already installed (remember to activate the environment)! This will take a list of sequence IDs and extract the matching sequences from a fasta file:

```{bash}
seqfu list $WD/my_vOTUs.txt <PATH/TO/my_seqs.fna> > $WD/my_vOTUs.fa
```  
  
### Checking quality of vOTU genomes with CheckV

Now that we have some predicted viruses that are representatives of vOTUs, let's look at their completeness!  
[CheckV](https://bitbucket.org/berkeleylab/checkv/src/master/) is a tool developed to assess the quality and completeness of viral genomes assembled from viromes/metagenomes.



Now remember to activate the environment and invoke the help message (similar to geNomad above...). Once you've done that, typical usage looks a bit like this:

```{bash}
checkv end_to_end $WD/my_vOTUs.fa $WD/checkv_output -d </PATH/TO/CHECKV/DB> -t 4
```

Reminders:  
- We are using the vOTUs, but could do this directly on the genomad predicted virus genomes as well  
- You can choose your own output directory, but best to put it in your home directory
- The path to the CheckV database is `/shared/team/db/checkV/checkv-db-v1.5/`
  
Let's have a look at the summary output file.

<details>
<summary>You want to part ways with low-quality predictions?
</summary>
Removing low-quality predictions

If you decide, after looking at the CheckV quality summary, that you want to remove some of the vOTUs from the dataset, you can do it now. Ryan made a little script that uses the tsv file as input, together with the chosen minimum quality score, to subset a list. You can then use the same `seqfu list` approach to subset the fasta file of your vOTUs. 

```{bash}
bash /shared/team/2025_training/week3/scripts/filt.sh <PATH/TO/tsv> [Minimum Quality] > $WD/filter.txt
seqfu list $WD/filter.txt <PATH/TO/my_vOTUs.fa> > $WD/my_filtered_vOTUs.fa
```
</details>

### Minimap2 and Samtools

The easiest way to define the presence/absence of vOTUs within a sample and then estimate their abundance is by mapping the reads back to the assembly. There are loads of mappers/aligners available ([BWA](https://github.com/lh3/bwa), [bowtie2](https://github.com/BenLangmead/bowtie2), and [bbmap](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/bbmap-guide/) to name a few), but we're going to use [Minimap2](https://github.com/lh3/minimap2). Whatever mapper you use, you'll likely use [samtools](https://github.com/samtools/samtools) to process the output.

The reads can be found here: `/shared/team/2025_training/week3/input/reads`. There are forward and reverse Illumina reads for three samples. 

Here you can create an environment with both minimap2 and samtools installed:

```{bash}
mamba create -n mapping -c conda-forge -c bioconda minimap2 samtools
```
Let's make a directory for our outputs
```bash
mkdir mapping_output
```
Remember to activate the environment and invoke the help menus as we have done previously. This is a great way to test that you're in the correct environment and your programmes have been installed successfully.

A typical minimap2 command looks like this:

```{bash}
minimap2 -x sr -a -t 4 <MY_VOTUS.fa> $WD/input/reads/<sample_X_R1.fq.gz> $WD/input/reads/<sample_X_R2.fq.gz> | samtools view -bS -F4 - | samtools sort -\@ 16 - -o $WD/mapping_output/<sample_X.bam>
```

A lot is going on in this command (because it's actually three commands separated by pipes (`|`)). Be sure to look up what pipes are, and what the minimap2 parameters might be doing.

The alignments will be saved in BAM files. You should look up what BAM files are and what the difference is between BAM and SAM...

Run this comment for the three samples. 

**💡 Tip:**: In cases where you have a lot of samples, you would write a for loop to run all of them in sequence in one go, or use `parallel` to run the commands from a text file. 

### Generating a counts table for diversity analyses

We will take the .bam files and use these to see how many reads map to each of these vOTUs. 

#### CoverM
We will use [CoverM](https://github.com/wwood/CoverM) to calculate the relative abundances of the vOTUs in each of the samples. 

```{bash}
mamba create -n coverm -c conda-forge -c bioconda coverm
```
As inputs for CoverM, we will use the BAM files we have just generated. CoverM also allows you to do the mapping, but since we've already done that, no need to redo it. 
Let`s move to the mapping output directory
```{bash}
cd $WD/mapping_output/
```
There we have our outputs from minimap2, and we can use them as input for coverm

```{bash}
coverm contig --methods mean --bam-files sample_1.bam sample_2.bam sample_3.bam > coverm_mean.tsv
coverm contig --methods tpm --bam-files sample_1.bam sample_2.bam sample_3.bam > coverm_tpm.tsv
```
You could now further filter the mapping results to only report contigs that have a certain percentage of their genome covered by reads or have a minimum percentage identity for the mapped reads. 
We are not going to do that now, but you can read about it on the [coverm filter](https://wwood.github.io/CoverM/coverm-filter.html) page. 

#### Diversity analyses
We will not have time for these analyses today, but you could try it for yourself. Use the counts table from CoverM to feed into the R package vegan, for example. 


### What else can I find out about my viruses?

One thing we can do is investigate if our viruses are likely temperate or obligately lytic (some say virulent). There are a few different tools for this, but we can use [phageleads](https://phageleads.dk/) as it has a nice online version: [https://phageleads.dk/](https://phageleads.dk/)

Also, take a look at [bacphlip](https://github.com/adamhockenberry/bacphlip) or think about what specific genes you can look for to indicate if a virus is likely temperate or not (i.e. what kind of machinery would be needed?)

Our viruses are uncultured, so we don't know which hosts they may have come from. We can make an _in silico_ prediction of the hosts using a number of different methods (e.g. CRISPR hits, nucleotide frequencies, similarity to host (or other viruses)). No tools for this are perfect, and results should always be interpreted with a pinch of salt. Thankfully, Simon Roux has bundled all of the tools we might use into a single pipeline called [iPHoP](https://bitbucket.org/srouxjgi/iphop/src/main/). This can be installed using...

```{bash}
# mamba create -c conda-forge -c bioconda -n iphop_env python=3.8 iphop
```

⚠️ We will not run iPHoP as the database is 350Gb :O


