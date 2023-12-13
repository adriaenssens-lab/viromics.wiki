This workshop was created by:
- Evelien Adriaenssens
- Andrea Telatin
- Ryan Cook

Support for the workshop was provided by [CLIMB-BIG-DATA](https://www.climb.ac.uk/getting-started/).

CLIMB BIG DATA allows us to run the entire workshop from your browser, using
Linux terminals (but Jupyter notebooks and R Studio are available too). To learn
more about the system, you can [check their documentation](https://docs.climb.ac.uk/).

# Getting started...
  
## Setting up a Notebook Server
💡 A bit more information on Notebooks from the website available [here](https://docs.climb.ac.uk/notebook-servers/read-this-first/).  

You can navigate to https://bryn.climb.ac.uk/ and click on the "Notebook Servers" link on the left hand menu. On the right hand side of the screen, you will see a green button with "Launch notebook server". Click on the button, choose a standard server (not GPU) and wait for your notebook to be initialised.  
Once it's ready, you can click on the notebook link and it will open in a new browser tab or window.  
   
In the notebook launcher there are many options, we will choose Terminal to begin with.  
   
ℹ️ Using the notebook means we don't need a terminal app to access the computing environment.  

## Making our own Private Space...

Create a directory for your output files in `/shared/team/users/`. To easily recall your path, we will set a bash
variable called `WSUSER` (for Workshop User), and then use it to create the directory:

```bash
export WSUSER=/shared/team/users/andrea.telatin/
mkdir $WSUSER
```

We also created some other handy variables which you can load by:

````{bash}
source ~/shared-team/.workshop
````

## Finding the Input Files
The files we're using for this workshop are real datasets from the soil viromes sequenced on this project. All of the files can be found here:
````{bash}
/shared/team/soil_reads/*.fastq.gz
````

And the databases for programmes (e.g. genomad) can be found in here:
````{bash}
/shared/team/db
````

For ease, after we've chosen a sample each, create symbolic (or "soft") links for the two paired end files relating to your sample. First, make a directory for the soil project in your own folder and then produce the symbolic links. This can be done as such:
````{bash}
ln -s /shared/team/soil_reads/my_sample*.fastq.gz /shared/team/users/andrea.telatin/soil/reads/
````

## Installing and Running Tools on the Notebook Server
Most bioinformatic programmes aren't a single stand alone tool, they're built on top of other programmes and libraries. Because these additional programmes/libraries are essential for the programme to run, they're called "dependencies". The version of these dependencies can vary from programme to programme. 

For example, programme x may need samtools v1.2.0 to be able to run, but programme y may need samtools v0.9.3 and programme y may be unable to run with samtools v1.2.0. For this reason, many bioinformatic tools are installed using a package manager. The most widely used are conda and mamba. These are helpful managers which install the specific versions you need and save them into their own space (an "environment"). We can then "activate" this environment, so our system knows where to grab the correct versions of the dependencies. This is a very important concept in managing the installation/usage of different bioinformatic tools and it may be worth [reading further on this](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#activating-an-environment).

### SeqFu and FastP
These have already been installed in yesterday's environment `bactdemo`. We can re-activate the environment as we did yesterday:
````{bash}
conda activate bactdemo
````  

Let's run SeqFu stats as before (note that you may need to modify the paths as appropriate for your own data organisation and file names...):
````{bash}
seqfu stats --multiqc data/stats_mqc.txt data/*R1*gz
```` 

And similarly, we can run FastP as before...:
````{bash}
mkdir -p trimmed

# This is a single command split across multiple lines! Copy/paste the full command!
fastp --detect_adapter_for_pe --json trimmed/Sample1.json -w 4 -q 20 \
  -i data/Sample1_R1.fastq.gz -I  data/Sample1_R2.fastq.gz \
  -o  trimmed/Sample1_R1.fastq.gz -O trimmed/Sample1_R2.fastq.gz 

# This is another single command split across multiple lines!
fastp --detect_adapter_for_pe --json trimmed/Sample2.json -w 4 -q 20 \
  -i data/Sample2_R1.fastq.gz -I  data/Sample2_R2.fastq.gz \
  -o  trimmed/Sample2_R1.fastq.gz -O trimmed/Sample2_R2.fastq.gz 
````

And kraken2? Results won't likely tell us much, but let's have a look as we already have it installed...
````{bash}
# Create a directory to store Kraken2 reports
mkdir -p kraken

# Set the default Kraken2 database path
export KRAKEN2_DEFAULT_DB=/shared/public/db/kraken2/k2_standard_08gb/

# Run Kraken2 for Sample1
kraken2 --threads 4 --paired --report kraken/Sample1.tsv trimmed/Sample1_R{1,2}.fastq.gz > /dev/null

# Run Kraken2 for Sample2
kraken2 --threads 4 --paired --report kraken/Sample2.tsv trimmed/Sample2_R{1,2}.fastq.gz > /dev/null
````

Can't remember the specifics of the above? Well, you can read [yesterday's tutorial](https://telatin.github.io/microbiome-bioinformatics/climb-gambia/) if you want a refresher!

### MEGAHIT
Okay, so we have some quality controlled reads. Now, let's make an assembly! For this, we will be using [MEGAHIT]():
````{bash}
mamba create -n megahit -c bioconda megahit
````
As with any conda/mamba environment, you will need to activate the environment to use the programmes within: 
````{bash}
conda activate megahit
```` 
Using our trimmed reads, let's make an assembly (remember to modify the below to reflect your own paths and file names):
````{bash}
megahit --k-min 21 --k-max 149 --k-step 24 --min-contig-len 1500 --out-prefix MY_SAMPLE -1 TRIMMED_READS_R1.fq.gz -2 TRIMMED_READS_R2.fq.gz -o /full/path/to/my/assembly
```` 

### geNomad
We will be using geNomad to identify bacteriophages and plasmids in genome/microbiome/virome assemblies. The tool is very easy to install, check the documentation [here](https://portal.nersc.gov/genomad/installation.html).

In our Notebook, the package managers [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html) and [mamba](https://mamba.readthedocs.io/en/latest/user_guide/mamba.html) are already installed, so we can use them immediately.

GeNomad can be installed as following:
````{bash}
mamba create -n genomad -c conda-forge -c bioconda genomad
```` 
As with any conda/mamba environment, you will need to activate the environment to use the programmes within: 
````{bash}
conda activate genomad
````  
You can now check whether the programme was installed well and is functioning by invoking the help message.

````{bash}
genomad --help
```` 

Typical usage looks like this (remember to use `genomad --help` to look at the options/parameters you can choose, and remember to modify the command to suit your own inputs, outputs and desired options):
````{bash}
genomad end-to-end --cleanup --threads 8 <INPUT_SEQUENCES.fa> <OUTPUT_DIRECTORY> <PATH/TO/GENOMAD/DATABASE>
````
When we're finished using this programme, we can deactivate the conda environment:
````{bash}
conda deactivate
````
When deactivating an environment you do not need to specify the name, this is only true when activating an environment.

### CheckV
Now that we have some predicted viruses, let's look at their completeness! [CheckV](https://bitbucket.org/berkeleylab/checkv/src/master/) is a tool developed to assess the quality and completeness of viral genomes assembled from viromes/metagenomes.

We can once again install using mamba/conda as below:
  
````{bash}
mamba create -n checkv -c conda-forge -c bioconda checkv
```` 
Now remember to activate the environment and invoke the help message (similar to geNomad above...). Once you've done that, typical usage looks a bit like this:
````{bash}
checkv end_to_end <GENOMAD_PREDICTED_PHAGES.fa> <OUTPUT_DIRECTORY> -d </PATH/TO/CHECKV/DB> -t 8
````

### De-replication to vOTUs
It is commonplace in virome analyses to cluster similar sequences together at the approximate level of species. These clustered sequences are referred to as viral operational taxonomic units (vOTUs). To do this, we're going to use a combination of [BLAST](https://www.ncbi.nlm.nih.gov/books/NBK279690/) and python scripts that are available alongside [CheckV](https://bitbucket.org/berkeleylab/checkv/src/master/). Note that the two python scripts we're using can be found in `/shared/team/scripts`.

This might look daunting, but let's work through it one command at a time:

First, create a blast+ database:
````{bash}
makeblastdb -in <my_seqs.fna> -dbtype nucl -out <my_db>
````

Next, use megablast from blast+ package to perform all-vs-all blastn of sequences:
````{bash}
blastn -query <my_seqs.fna> -db <my_db> -outfmt '6 std qlen slen' -max_target_seqs 10000 -out <my_blast.tsv> -num_threads 8
````

Next, calculate pairwise ANI by combining local alignments between sequence pairs:
````{bash}
python /shared/team/scripts/anicalc.py -i <my_blast.tsv> -o <my_ani.tsv>
````

Finally, perform UCLUST-like clustering using the [MIUVIG recommended-parameters](https://www.nature.com/articles/nbt.4306) (95% ANI + 85% AF):
````{bash}
python /shared/team/scripts/aniclust.py --fna <my_seqs.fna> --ani <my_ani.tsv> --out <my_clusters.tsv> --min_ani 95 --min_tcov 85 --min_qcov 0
````

Take a look at the `my_clusters.tsv` file, this contains two tab-delimitied columns (i.e. separated by tabs). The first is a representative sequence for each cluster, this is what we're interested in. To get them, we'll use an awk command to get the first column and write it to a new file called `my_vOTUs.txt`:
````{bash}
awk '{print $1}' my_clusters.tsv >my_vOTUs.txt
````

We can then use a handy utility in `seqfu` called `seqfu list`, which is already installed! This will take a list of sequence IDs and extract the matching seqs from a fasta file:
```{bash}
seqfu list my_vOTUs.txt genomad_viruses.fna >my_vOTUs.fa
````


### Minimap2 and Samtools
The easiest way to define presence/absence of vOTUs within a sample and then estimate their abundance, is by mapping the reads back to the assembly. There are loads of mappers/aligners available ([BWA](https://github.com/lh3/bwa), [bowtie2](https://github.com/BenLangmead/bowtie2), and [bbmap](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/bbmap-guide/) to name a few), but we're going to use [Minimap2](https://github.com/lh3/minimap2). Whatever mapper you use, it's very likely that you'll use [samtools](https://github.com/samtools/samtools) to process the output. 

Here you can create an environment with both minimap2 and samtools installed:

````{bash}
mamba create -n mapping -c conda-forge -c bioconda minimap2 samtools
````

Remember to activate the environment and invoke the help menus as we have done previously. This is a great way to test that you're in the correct environment and your programmes have installed successfully.

A typical minimap2 command looks like this:

````{bash}
minimap2 -x sr -a -t 8 <MY_VOTUS.fa> <sample_X_R1.fq.gz> <sample_X_R2.fq.gz> | samtools view -bS -F4 - | samtools sort -\@ 16 - -o <sample_X.bam>
````

There's a lot going on in this command (because it's actually three commands separated by pipes (`|`) :open_mouth:), be sure to look up what pipes are, and what the minimap2 parameters might be doing).

The alignments will be saved in BAM files. You should look up what BAM files are and what the difference is between BAM and SAM...

### MetaPop
Now that we have our BAM files, let's do something with them! We can look at the alignments to work out which vOTUs are present in which samples, and estimate their relative abundance. Luckily for us, there's an automated tool for this: [MetaPop](https://github.com/metaGmetapop/metapop/).

MetaPop can be installed as below:

````{bash}
conda create --name metapop python=3.7
conda activate metapop
conda config --set channel_priority false
mamba install -y bcftools samtools prodigal numpy pysam r-ggrepel r-base r-data.table r-ggplot2 r-rcolorbrewer r-doparallel r-cowplot r-bit64 r-gggenes r-stringr r-vegan r-compositions r-pheatmap -c bioconda -c conda-forge -c r
pip install metapop
```` 

If you invoke the metapop help, or look at the documentation on their [GitHub](https://github.com/metaGmetapop/metapop), you will see that there are a lot of optional parameters. It's always a good idea to look at these to see what you might want to change.

Typical usage looks like this:

````{bash}
metapop --input_samples </PATH/TO/DIRECTORY/WITH/BAMS> --reference </PATH/TO/VOTUS.FA> --output <OUTPUT_DIRECTORY> --threads 8
````

## Emergency, I can't Install Anything!!!
Sometimes installing the same programme isn't always simple, and unpinned dependencies can break an installation in a matter of days. Just in case, we have some pre-prepared environments that you can activate as such:

````{bash}
conda activate /shared/team/conda/telatin.workshopea/phanta_envs
````