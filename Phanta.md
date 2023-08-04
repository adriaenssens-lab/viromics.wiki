## What is Phanta

Viromics workflows were traditionally built around the (correct) assumption that most viral genomes in a novel sample will be unknown,
thus privileging assembly based _de novo_ approaches.
With the accumulation of new genomes, it is now possible for some well-known biomes to start using profilers which were originally developed
for the bacterial component of the microbiome. Phanta is a profiler based on Kraken2, shipping a custom database.

* GitHub: [Phanta repository](https://github.com/bhattlab/phanta)
* Cite: [Pinto et al. Phage-inclusive profiling of human gut microbiomes with Phanta (2023)](https://www.nature.com/articles/s41587-023-01799-4)

## How to use Phanta from the CLIMB Notebook

For the Evergreen workshop, you will find some all you need already downloaded, see the "Manual installation" section below if you want to install Phanta on your Linux machine

What        | Where
------------|------------
The program | `/shared/team/phanta`
Database    | `/shared/team/db/phanta_dbs`
Conda env   | `/shared/team/conda/telatin.workshopea/phanta_envs`

Let's assign the repository directory and database directory to dedicated bash variables:

```bash
export PHANTA_DIR=/shared/team/phanta/
export PHANTA_DB=/shared/team/db/phanta_dbs/unmasked_db_v1
export PHANTA_ENV=/shared/team/conda/telatin.workshopea/phanta_envs
```

⚠️ If you open a new terminal, you will need to paste these three commands again to be able to invoke
the variables, or simply `source /shared/team/.workshop` to get everything done

## Instructions

1) Activate the conda environment:

```bash
conda activate $PHANTA_ENV
```

:bulb: if the command doesn't work, it's likely because your current terminal does not have a `$PHANTA_ENV` variable set. This is the right time to fix it by `source /shared/team/.workshop` 

2) You have a set of input FASTQ files in the following location. Using `ls`, check how many datasets.

```text
/shared/team/inputs/reads/
```
:bulb: Paired-end sequencing produces two files per sample

3) We made a [script](https://gist.github.com/telatin/4f404fc7d677a73d662d3d9c80021ea4)
to automate the execution of Phanta. 

You need to specify an output directory in your tidy space, otherwise you might interfere with other's work

If you correctly set `$PHANTA_DB` and `$PHANTA_DIR` it can be used as:

```bash
# Ensure you have the $WSUSER variable set or customise the output directory accordingly:
run-phanta.py -c 8 -i /shared/team/inputs/reads/ -o $WSUSER/phanta-output -w $WSUSER/phanta-conf
```

Where:
- `-c` specifies the number of cores 
- `-i` points to the folder with the FASTQ files (will autodetect paired ends thanks to the _R1 and _R2 tags)
- `-o` is the output of Phanta
- `-w` is a directory where the launcher will save the configuration files
- run it with `--help` to see the other options and defaults

💡 You can add `--run` to start the pipeline, or copy the `snakemake` command to the terminal to manually launch it.

🕐 It took 8-12 minutes to run when we tested it.

## Output files

In your designed output directory, you will find two subdirectories:

* **classification**, with individual kraken-style profile reports for each individual sample in your input dataset

```text
100.00	3897735	0	R	1	root
99.16	3865187	0	D	10239	  Viruses
99.16	3865187	0	D1	2731341	    Duplodnaviria
99.16	3865187	0	K	2731360	      Heunggongvirae
99.16	3865187	0	P	2731618	        Uroviricota
99.16	3865187	0	C	2731619	          Caudoviricetes
99.16	3865187	0	O	28883	            Caudovirales
76.38	2976969	0	G	4000642	              mgv_g_4000642
40.95	1595949	1595949	S	4054827	                OTU-67667
20.10	783389	783389	S	4054814	                OTU-02192
3.51	136939	136939	S	4054611	                OTU-66022
```
* **final_merged_outputs** with combined reports:
   * counts.txt: provides the number of read (pairs) assigned to each taxon
   * relative_read_abundance.txt: same as counts.txt but normalized out of the total number of reads in each sample that were ultimately assigned to any taxon during abundance estimation.
   * relative_taxonomic_abundance.txt: similar to relative_read_abundance.txt but abundances are corrected for genome length. In addition, only species (and not higher taxonomic levels) are included in this report.

:bulb: From the Climb notebook you can easily preview TSV files double clicking on them from the side bar. TXT files won't be rendered as tables though, so you can

```bash
# Fisrst, `cd` into the directory containing the output files
for i in *.txt; do mv $i ${i/.txt/.tsv}; done
```
## Plotting the individual reports

MultiQC can produce an HTML plot out of Kraken2 reports. You can find MultiQC installed in the `bio` environment

```
conda activate /shared/team/conda/telatin.workshopea/bio

```

then you can run 
```
multiqc -o OUTPUT_DIR /PATH/TO/FILES
```

You can see an [example output](https://workshopea-evergreen.s3.climb.ac.uk/multiqc_report.html).

---

## Manual installation

1) Clone the repository:

```bash
git clone https://github.com/bhattlab/phanta.git
cd phanta
# To reproduce the tutorial
git checkout b70f202
export PHANTA_DIR=$PWD
```

2) Create the [conda environment](https://telatin.github.io/microbiome-bioinformatics/Install-Miniconda/).
Assuming you are inside the Phanta installation directory:

```bash
conda config --set channel_priority false
mamba env create -n phanta_env --file phanta_env.yaml 
```

3) Download the databases.

Create a location for the database (assuming $PHANTA_DB) and

```bash
cd $PHANTA_DB
wget http://ab_phanta.os.scg.stanford.edu/Phanta_DBs/database_V1.tar.gz
tar xzf database_V1.tar.gz
# check the name of the directory just created:
ls -l 
export $PHANTA_DB=$PWD/
```