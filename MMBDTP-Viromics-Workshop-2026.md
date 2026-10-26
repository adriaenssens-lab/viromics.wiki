<p>This workshop was redesigned by Raphael Hans Lwesya, adopting the training  created by: </p>
<ul>
<li>Evelien Adriaenssens</li>
<li>Andrea Telatin</li>
<li>Ryan Cook</li>
</ul>

<p>Support for the workshop was provided by <a href="https://www.climb.ac.uk/getting-started/">CLIMB</a>.</p>
<p>CLIMB allows us to run the entire workshop from your browser, using
Linux terminals (but Jupyter notebooks and RStudio are available too). To learn
more about the system, you can <a href="https://docs.climb.ac.uk/">check their documentation</a>.</p>
<hr>
<h2>Workflow at a glance</h2>
<pre><code>assembly (.fa) &#9472;&#9472;&#9658; geNomad &#9472;&#9472;&#9658; dereplicate.sh &#9472;&#9472;&#9658; CheckV &#9472;&#9472;&#9658; minimap2 + samtools &#9472;&#9472;&#9658; CoverM 
              (find viruses) (cluster to vOTUs) (quality)      (map reads)        (abundance table)
</code></pre>
<hr>
<h2>Setting Up</h2>
<h3>Two shortcuts we will use all day</h3>
<p>To save typing long paths, we will store two locations in variables. We all have a personal directory with the structure <code>/shared/team/users/{your_name}/</code>, where <code>{your_name}</code> is your own folder name.</p>
<pre><code class="language-bash">export WD=/shared/team/users/{your_name}/            # your working directory
export ENVS=/shared/team/conda/rlwesya.mmb-dtp       # the shared conda environments
</code></pre>
<p>Now, instead of writing full paths, we can write <code>$WD</code> and <code>$ENVS</code>.</p>
<blockquote>
<p>⚠️ Variables only last for your current terminal session. If you open a new terminal, run the two <code>export</code> lines again.</p>
</blockquote>
<h3>Finding the Input Files</h3>
<p>We will be using contigs and read files from one of our own studies on bacteriophages in the human gut, published in <a href="https://www.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.001236">Microbial Genomics</a>. For the sake of this workshop, we will be using Illumina reads and assemblies only.</p>
<p>The input files are in the shared space at <code>/shared/team/2025_training/week3/input</code>. Instead of copying these large files, we will make a symbolic link (a shortcut) to them in our working directory:</p>
<pre><code class="language-bash">ln -s /shared/team/2025_training/week3/input $WD
</code></pre>
<p>You should now see the <code>input</code> directory containing one <code>.fa</code> file and a <code>reads</code> subdirectory with six <code>.gz</code> files:</p>
<pre><code class="language-bash">ls -R $WD/input
</code></pre>
<hr>
<h2>Using Conda Environments</h2>
<h3>How an environment is installed (read only - do not run)</h3>
<p>In real projects you will usually install tools yourself with <code>mamba/conda</code>. For example, this is how the geNomad environment was created: the environment is created and the tool installed in one go, and the <code>-y</code> at the end automatically accepts the installation.</p>
<pre><code class="language-bash"># Example only — already done for you
mamba create -n genomad -c conda-forge -c bioconda genomad -y
</code></pre>
<p>Every other tool is installed the same way. To save time today, <strong>all environments have already been installed for you</strong> in a shared location, so you only need to activate them.</p>
<h3>Activating a shared environment</h3>
<p>Because the environments live in a shared folder, we activate them by their path:</p>
<pre><code class="language-bash">conda activate $ENVS/qc_env
</code></pre>
<p>and deactivate with:</p>
<pre><code class="language-bash">conda deactivate
</code></pre>
You don't need to give a name when deactivating; that is only needed when activating.

These are the environments we will use today:

| Step | Environment | Tools inside |
|---|---|---|
| Inspecting sequences | `$ENVS/qc_env` | SeqFu |
| Virus identification | `$ENVS/genomad` | geNomad |
| Dereplication | *(handled by the script)* | BLAST+, SeqFu |
| Genome quality | `$ENVS/checkv` | CheckV, BLAST+ |
| Read mapping | `$ENVS/mapping` | minimap2, samtools |
| Abundance table | `$ENVS/coverm` | CoverM |

<details>
<summary>Want to see every available environment and what it contains? Click me</summary>

The full list of environments and their tools is in a text file:

```bash
less /shared/team/users/envs.txt
```

Press `q` to quit. You can also use the left panel to navigate to the file and open it.
</details>

<details>
<summary>Is your prompt now very long? Click me</summary>

When you activate by path, the full path appears in your prompt. To show only the environment name, run this once:

```bash
conda config --set env_prompt '({name}) '
```
</details>

---

## Investigating Files with SeqFu

SeqFu has many different utilities, as you have already experienced for the past few days. You may have another tool that does the same thing. For now, we'll use this tool, because we know it works (and it was made by a phriend). You can read more about it at https://telatin.github.io/seqfu2/.

Let's run SeqFu stats on the assembly:

```bash
conda activate $ENVS/qc_env
cd $WD/input
seqfu stats -n human_gut_assembly.fa
conda deactivate
```

---

## Identifying Viruses with geNomad

We will be using geNomad to identify bacteriophages and plasmids in genome/microbiome/virome assemblies. You can check the documentation [here](https://portal.nersc.gov/genomad/).

Activate the environment and check that it works by invoking the help message:

```bash
conda activate $ENVS/genomad
genomad --help
```

Typical usage looks like this (use `genomad --help` to look at the options you can choose):

```bash
genomad end-to-end --cleanup --splits 4 --relaxed <INPUT.fa> <PATH/TO/OUTPUT/DIRECTORY> <PATH/TO/GENOMAD-DB>
```

The geNomad database is at `/shared/team/db/genomad/genomad_db/`.

<details>
  <summary>Want help with this? Click me</summary>

```bash
genomad end-to-end --cleanup --splits 4 --relaxed \
    $WD/input/human_gut_assembly.fa \
    $WD/genomad_output/ \
    /shared/team/db/genomad/genomad_db/
```
</details>

When finished:

```bash
conda deactivate
```

geNomad produces a lot of outputs. Let's explore! The predicted virus genomes we need next are in:

```
$WD/genomad_output/human_gut_assembly_summary/human_gut_assembly_virus.fna
```

---

## Dereplicating Genomes into vOTUs

It is commonplace in virome analyses to cluster similar sequences together at the approximate level of species. These clustered sequences are referred to as viral operational taxonomic units (vOTUs). We cluster using the [MIUViG recommended parameters](https://www.nature.com/articles/nbt.4306): **95% average nucleotide identity (ANI)** over **85% of the shorter sequence (aligned fraction, AF)**.

This takes five steps, which we have bundled into a single script, `dereplicate.sh`:

1. **`makeblastdb`** builds a BLAST database from the viral contigs
2. **`blastn`** compares every sequence against every other sequence (all-vs-all)
3. **`anicalc.py`** combines the local alignments into pairwise ANI values
4. **`aniclust.py`** clusters sequences into vOTUs (95% ANI + 85% AF)
5. **`seqfu list`** extracts one representative sequence per vOTU

The two Python scripts come with [CheckV](https://bitbucket.org/berkeleylab/checkv/src/master/), and BLAST+ comes from the CheckV environment. You don't need to activate anything: the script finds the tools itself.

Run it with the geNomad virus predictions as input:

```bash
bash /shared/team/2025_training/week3/scripts/dereplicate.sh \
    $WD/genomad_output/human_gut_assembly_summary/human_gut_assembly_virus.fna \
    $WD/deduplication \
    4
```

The three arguments are the input fasta, the output folder and the number of threads. When it finishes, it reports how many sequences went in and how many vOTUs came out.

Outputs in `$WD/deduplication/`:

| File | Contents |
|---|---|
| `my_blast.tsv` | all-vs-all BLAST results |
| `my_ani.tsv` | pairwise ANI and alignment fraction |
| `my_clusters.tsv` | two columns: the cluster representative, and all members of the cluster |
| `my_vOTUs.txt` | list of representative IDs |
| `my_vOTUs.fa` | **the vOTU sequences — our input for the next steps** |

Take a look at `my_clusters.tsv`. Which clusters have the most members?

<details>
<summary>Curious what is inside the script? Click me</summary>

```bash
less /shared/team/2025_training/week3/scripts/dereplicate.sh
```

Each of the five steps is a single command. Try running them one by one yourself if you want to see what each produces.
</details>

---

## Checking Quality of vOTU Genomes with CheckV

Now that we have some predicted viruses that are representatives of vOTUs, let's look at their completeness! [CheckV](https://bitbucket.org/berkeleylab/checkv/src/master/) is a tool developed to assess the quality and completeness of viral genomes assembled from viromes/metagenomes.

```bash
conda activate $ENVS/checkv
checkv -h
```

Typical usage:

```bash
checkv end_to_end $WD/deduplication/my_vOTUs.fa $WD/checkv_output \
    -d /shared/team/db/checkV/checkv-db-v1.5/ -t 4
conda deactivate
```

Reminders:
- We are using the vOTUs, but could do this directly on the geNomad predicted virus genomes as well
- The path to the CheckV database is `/shared/team/db/checkV/checkv-db-v1.5/`

Let's have a look at the summary output file, `$WD/checkv_output/quality_summary.tsv`.

<details>
<summary>Want to part ways with low-quality predictions? Click me</summary>

If, after looking at the CheckV quality summary, you want to remove some of the vOTUs, you can do it now. Ryan made a little script that takes the summary file and a chosen minimum quality, and returns a list of vOTUs to keep. You then use `seqfu list` to subset the fasta file.

```bash
conda activate $ENVS/qc_env
bash /shared/team/2025_training/week3/scripts/filt.sh $WD/checkv_output/quality_summary.tsv [Minimum Quality] > $WD/filter.txt
seqfu list $WD/filter.txt $WD/deduplication/my_vOTUs.fa > $WD/my_filtered_vOTUs.fa
conda deactivate
```

If you do this, use `my_filtered_vOTUs.fa` instead of `my_vOTUs.fa` in the mapping step.
</details>

---

## Mapping Reads with Minimap2 and Samtools

The easiest way to define the presence/absence of vOTUs within a sample and then estimate their abundance is by mapping the reads back to the vOTUs. There are loads of mappers/aligners available ([BWA](https://github.com/lh3/bwa), [bowtie2](https://github.com/BenLangmead/bowtie2), and [bbmap](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/bbmap-guide/) to name a few), but we're going to use [Minimap2](https://github.com/lh3/minimap2). Whatever mapper you use, you'll likely use [samtools](https://github.com/samtools/samtools) to process the output.

The reads are in `$WD/input/reads`: forward (R1) and reverse (R2) Illumina reads for three samples. Have a look at the file names first:

```bash
ls $WD/input/reads
```

Activate the environment, check the help menus, and make an output folder:

```bash
conda activate $ENVS/mapping
minimap2 --help
samtools --help
mkdir -p $WD/mapping_output
```

A command for **one** sample looks like this:

```bash
minimap2 -x sr -a -t 4 $WD/deduplication/my_vOTUs.fa \
    $WD/input/reads/<sample_X_R1.fq.gz> $WD/input/reads/<sample_X_R2.fq.gz> \
  | samtools view -bS -F4 - \
  | samtools sort -@ 4 - -o $WD/mapping_output/<sample_X.bam>
```

A lot is going on here, because it's actually three commands joined by pipes (`|`): the output of one becomes the input of the next. Be sure to look up what pipes are, what the minimap2 parameters are doing, and what `-F4` does in `samtools view`. The alignments are saved in BAM files. Look up what BAM files are and how they differ from SAM files.

**💡 Running all three samples at once:** rather than typing the command three times, we can use a `for` loop. It finds every R1 file, works out the matching R2 file and the sample name, and maps them:

```bash
for R1 in $WD/input/reads/*_R1*.gz; do
    R2=${R1/_R1/_R2}
    SAMPLE=$(basename "$R1" | sed 's/_R1.*//')
    echo "Mapping $SAMPLE..."
    minimap2 -x sr -a -t 4 $WD/deduplication/my_vOTUs.fa "$R1" "$R2" \
      | samtools view -bS -F4 - \
      | samtools sort -@ 4 - -o $WD/mapping_output/${SAMPLE}.bam
done
conda deactivate
```

---

## Generating a Counts Table

We will take the BAM files and use them to see how many reads map to each vOTU. We will use [CoverM](https://github.com/wwood/CoverM) to calculate the abundance of the vOTUs in each sample. CoverM can also do the mapping itself, but since we've already done that, no need to redo it.

```bash
conda activate $ENVS/coverm
cd $WD/mapping_output/
coverm contig --methods mean --bam-files *.bam > coverm_mean.tsv
coverm contig --methods tpm  --bam-files *.bam > coverm_tpm.tsv
conda deactivate
```

You could further filter the mapping results to only report contigs that have a certain percentage of their genome covered by reads, or a minimum percentage identity for the mapped reads. We are not going to do that now, but you can read about it on the [coverm filter](https://wwood.github.io/CoverM/coverm-filter.html) page.

### Diversity analyses

We will not have time for these analyses today, but you could try it for yourself. Use the counts table from CoverM to feed into the R package vegan, for example.

---

## What else can I find out about my viruses?

One thing we can do is investigate if our viruses are likely temperate or obligately lytic (some say virulent). There are a few different tools for this, but we can use [PhageLeads](https://phageleads.dk/) as it has a nice online version.

Also, take a look at [BACPHLIP](https://github.com/adamhockenberry/bacphlip), or think about what specific genes you could look for to indicate whether a virus is likely temperate (i.e. what kind of machinery would be needed?).

Our viruses are uncultured, so we don't know which hosts they came from. We can make an _in silico_ prediction of the hosts using a number of different methods (e.g. CRISPR hits, nucleotide frequencies, similarity to host or other viruses). No tool for this is perfect, and results should always be interpreted with a pinch of salt. Thankfully, Simon Roux has bundled the tools we might use into a single pipeline called [iPHoP](https://bitbucket.org/srouxjgi/iphop/src/main/).

⚠️ We will not run iPHoP, as its database is 350 GB :O


---
<!-- reusussing the arow &#9472;&#9472;&#9658;-->