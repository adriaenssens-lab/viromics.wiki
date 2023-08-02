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
Database    | `/shared/team/phanta_dbs`
Conda env   | `/shared/team/conda/telatin.workshopea/phanta_envs`

Let's assign the repository directory and database directory to dedicated bash variables:

```bash
export PHANTA_DIR=/shared/team/phanta/
export PHANTA_DB=/shared/team/phanta_dbs
export PHANTA_ENV=/shared/team/conda/telatin.workshopea/phanta_envs
```

⚠️ If you open a new terminal, you will need to paste these three commands again to be able to invoke
the variables

## Instructions

1) Activate the conda environment:

``bash
conda activate $PHANTA_ENV
```

2) You have a set of input FASTQ files in the following location. Using `ls` check how many datasets.

```
/shared/team/workshop/subset
```

3) We made a [script](https://gist.github.com/telatin/4f404fc7d677a73d662d3d9c80021ea4)
to automate the execution of Phanta. If you correctly set $PHANTA_DB and $PHANTA_DIR it can be used as:

```bash
# Ensure you have the $WSUSER variable set or customise the output directory accordingly:
run-phanta.py -i /shared/team/workshop/subset -o $WSUSER/phanta-output -w $WSUSER/phanta-conf
```

💡 You can add `--run` to start the pipeline, or copy the `snakemake` command to the terminal to manually launch it.



## Output files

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