# Viromics workshop 

This workshop was created by:
- Evelien Adriaenssens
- Andrea Telatin
- Ryan Cook
- Claire Elek
- Hannah Pye 

# Getting started

### Installing package managers mamba and conda 


??



### geNomad
We will be using geNomad to identify bacteriophages and plasmids in genome/microbiome/virome assemblies. The tool is very easy to install, check the documentation [here](https://portal.nersc.gov/genomad/installation.html).

GeNomad utilises an alignment-free and gene-based classifier hybrid approach to identify mobile genetic elements in a dataset.

There are 5 stages to the geNomad framework:
1) alignment-free classification in the sequence branch
2) sequence annotation and gene-based classification in the marker branch
3) aggregation of the branch scores
4) score calibration
5) output generation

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
Fist, we need to download the database to a directory (we will need to use the absolute path to the database in the next step!)

````{bash}
genomad download-database .
```` 
Use the `end-to-end` command to run the full geNomad pipeline (remember to use `genomad --help` to look at the options/parameters you can choose, and remember to modify the command to suit your own inputs, outputs and desired options):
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