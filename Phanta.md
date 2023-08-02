## What is Phanta

Viromics workflows were traditionally built around the (correct) assumption that most viral genomes in a novel sample will be unknown,
thus privileging assembly based _de novo_ approaches.
With the accumulation of new genomes, it is now possible for some well-known biomes to start using profilers which were originally developed
for the bacterial component of the microbiome. Phanta is a profiler based on Kraken2, shipping a custom database.

* GitHub: [Phanta repository](https://github.com/bhattlab/phanta)
* Cite: [Pinto et al. Phage-inclusive profiling of human gut microbiomes with Phanta (2023)](https://www.nature.com/articles/s41587-023-01799-4)

## How to use Phanta from the CLIMB Notebook

For the Evergreen workshop, you will find:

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



## Output files