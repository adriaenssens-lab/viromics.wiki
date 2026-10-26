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
<p>You don't need to give a name when deactivating; that is only needed when activating.</p>
<p>These are the environments we will use today:</p>

Step | Environment | Tools inside
-- | -- | --
Inspecting sequences | $ENVS/qc_env | SeqFu
Virus identification | $ENVS/genomad | geNomad
Dereplication | (handled by the script) | BLAST+, SeqFu
Genome quality | $ENVS/checkv | CheckV, BLAST+
Read mapping | $ENVS/mapping | minimap2, samtools
Abundance table | $ENVS/coverm | CoverM

On Progress....................................


<p>Take a look at <code>my_clusters.tsv</code>. Which clusters have the most members?</p>
<details>
<summary> Curious what is inside the script? Click me </summary>
<pre><code class="language-bash">less /shared/team/2025_training/week3/scripts/dereplicate.sh
</code></pre>
<p>Each of the five steps is a single command. Try running them one by one yourself if you want to see what each produces.</p>
</details>
<hr>
<h2>Checking Quality of vOTU Genomes with CheckV</h2>
<p>Now that we have some predicted viruses that are representatives of vOTUs, let's look at their completeness! <a href="https://bitbucket.org/berkeleylab/checkv/src/master/">CheckV</a> is a tool developed to assess the quality and completeness of viral genomes assembled from viromes/metagenomes.</p>
<pre><code class="language-bash">conda activate $ENVS/checkv
checkv -h
</code></pre>
<p>Typical usage:</p>
<pre><code class="language-bash">checkv end_to_end $WD/deduplication/my_vOTUs.fa $WD/checkv_output \
    -d /shared/team/db/checkV/checkv-db-v1.5/ -t 4
conda deactivate
</code></pre>
<p>Reminders:</p>
<ul>
<li>We are using the vOTUs, but could do this directly on the geNomad predicted virus genomes as well</li>
<li>The path to the CheckV database is <code>/shared/team/db/checkV/checkv-db-v1.5/</code></li>
</ul>
<p>Let's have a look at the summary output file, <code>$WD/checkv_output/quality_summary.tsv</code>.</p>
<details>
<summary> Want to part ways with low-quality predictions? Click me </summary>
<p>If, after looking at the CheckV quality summary, you want to remove some of the vOTUs, you can do it now. Ryan made a little script that takes the summary file and a chosen minimum quality, and returns a list of vOTUs to keep. You then use <code>seqfu list</code> to subset the fasta file.</p>
<pre><code class="language-bash">conda activate $ENVS/qc_env
bash /shared/team/2025_training/week3/scripts/filt.sh $WD/checkv_output/quality_summary.tsv [Minimum Quality] &gt; $WD/filter.txt
seqfu list $WD/filter.txt $WD/deduplication/my_vOTUs.fa &gt; $WD/my_filtered_vOTUs.fa
conda deactivate
</code></pre>
<p>If you do this, use <code>my_filtered_vOTUs.fa</code> instead of <code>my_vOTUs.fa</code> in the mapping step.</p>
</details>
<hr>
<h2>Mapping Reads with Minimap2 and Samtools</h2>
<p>The easiest way to define the presence/absence of vOTUs within a sample and then estimate their abundance is by mapping the reads back to the vOTUs. There are loads of mappers/aligners available (<a href="https://github.com/lh3/bwa">BWA</a>, <a href="https://github.com/BenLangmead/bowtie2">bowtie2</a>, and <a href="https://jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/bbmap-guide/">bbmap</a> to name a few), but we're going to use <a href="https://github.com/lh3/minimap2">Minimap2</a>. Whatever mapper you use, you'll likely use <a href="https://github.com/samtools/samtools">samtools</a> to process the output.</p>
<p>The reads are in <code>$WD/input/reads</code>: forward (R1) and reverse (R2) Illumina reads for three samples. Have a look at the file names first:</p>
<pre><code class="language-bash">ls $WD/input/reads
</code></pre>
<p>Activate the environment, check the help menus, and make an output folder:</p>
<pre><code class="language-bash">conda activate $ENVS/mapping
minimap2 --help
samtools --help
mkdir -p $WD/mapping_output
</code></pre>
<p>A command for <strong>one</strong> sample looks like this:</p>
<pre><code class="language-bash">minimap2 -x sr -a -t 4 $WD/deduplication/my_vOTUs.fa \
    $WD/input/reads/&lt;sample_X_R1.fq.gz&gt; $WD/input/reads/&lt;sample_X_R2.fq.gz&gt; \
  | samtools view -bS -F4 - \
  | samtools sort -@ 4 - -o $WD/mapping_output/&lt;sample_X.bam&gt;
</code></pre>
<p>A lot is going on here, because it's actually three commands joined by pipes (<code>|</code>): the output of one becomes the input of the next. Be sure to look up what pipes are, what the minimap2 parameters are doing, and what <code>-F4</code> does in <code>samtools view</code>. The alignments are saved in BAM files. Look up what BAM files are and how they differ from SAM files.</p>
<p><strong>💡 Running all three samples at once:</strong> rather than typing the command three times, we can use a <code>for</code> loop. It finds every R1 file, works out the matching R2 file and the sample name, and maps them:</p>
<pre><code class="language-bash">for R1 in $WD/input/reads/*_R1*.gz; do
    R2=${R1/_R1/_R2}
    SAMPLE=$(basename "$R1" | sed 's/_R1.*//')
    echo "Mapping $SAMPLE..."
    minimap2 -x sr -a -t 4 $WD/deduplication/my_vOTUs.fa "$R1" "$R2" \
      | samtools view -bS -F4 - \
      | samtools sort -@ 4 - -o $WD/mapping_output/${SAMPLE}.bam
done
conda deactivate
</code></pre>
<hr>
<h2>Generating a Counts Table</h2>
<p>We will take the BAM files and use them to see how many reads map to each vOTU. We will use <a href="https://github.com/wwood/CoverM">CoverM</a> to calculate the abundance of the vOTUs in each sample. CoverM can also do the mapping itself, but since we've already done that, no need to redo it.</p>
<pre><code class="language-bash">conda activate $ENVS/coverm
cd $WD/mapping_output/
coverm contig --methods mean --bam-files *.bam &gt; coverm_mean.tsv
coverm contig --methods tpm  --bam-files *.bam &gt; coverm_tpm.tsv
conda deactivate
</code></pre>
<p>You could further filter the mapping results to only report contigs that have a certain percentage of their genome covered by reads, or a minimum percentage identity for the mapped reads. We are not going to do that now, but you can read about it on the <a href="https://wwood.github.io/CoverM/coverm-filter.html">coverm filter</a> page.</p>
<h3>Diversity analyses</h3>
<p>We will not have time for these analyses today, but you could try it for yourself. Use the counts table from CoverM to feed into the R package vegan, for example.</p>
<hr>
<h2>What else can I find out about my viruses?</h2>
<p>One thing we can do is investigate if our viruses are likely temperate or obligately lytic (some say virulent). There are a few different tools for this, but we can use <a href="https://phageleads.dk/">PhageLeads</a> as it has a nice online version.</p>
<p>Also, take a look at <a href="https://github.com/adamhockenberry/bacphlip">BACPHLIP</a>, or think about what specific genes you could look for to indicate whether a virus is likely temperate (i.e. what kind of machinery would be needed?).</p>
<p>Our viruses are uncultured, so we don't know which hosts they came from. We can make an <em>in silico</em> prediction of the hosts using a number of different methods (e.g. CRISPR hits, nucleotide frequencies, similarity to host or other viruses). No tool for this is perfect, and results should always be interpreted with a pinch of salt. Thankfully, Simon Roux has bundled the tools we might use into a single pipeline called <a href="https://bitbucket.org/srouxjgi/iphop/src/main/">iPHoP</a>.</p>
<p>⚠️ We will not run iPHoP, as its database is 350 GB :O</p></body></html># MMBDTP Viromics Workshop 2025

This workshop was created by:

- Evelien Adriaenssens
- Andrea Telatin
- Ryan Cook

and is supported by Raphael Hans Lwesya.

Support for the workshop was provided by [[CLIMB](https://www.climb.ac.uk/getting-started/)](https://www.climb.ac.uk/getting-started/).

CLIMB allows us to run the entire workshop from your browser, using
Linux terminals (but Jupyter notebooks and R Studio are available too). To learn
more about the system, you can [[check their documentation](https://docs.climb.ac.uk/)](https://docs.climb.ac.uk/).

---

## Workflow at a glance

```
assembly (.fa) ──► geNomad ──► dereplicate.sh ──► CheckV ──► minimap2 + samtools ──► CoverM
                  (find viruses)  (cluster to vOTUs)  (quality)    (map reads)            (abundance table)
```

---

## Setting Up

### Two shortcuts we will use all day

To save typing long paths, we will store two locations in variables. We all have a personal directory with the structure `/shared/team/users/{your_name}/`, where `{your_name}` is your own folder name.

```bash
export WD=/shared/team/users/{your_name}/            # your working directory
export ENVS=/shared/team/conda/rlwesya.mmb-dtp       # the shared conda environments
```

Now, instead of writing full paths, we can write `$WD` and `$ENVS`.

> ⚠️ Variables only last for your current terminal session. If you open a new terminal, run the two `export` lines again.

### Finding the Input Files

We will be using contigs and read files from one of our own studies on bacteriophages in the human gut, published in [[Microbial Genomics](https://www.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.001236)](https://www.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.001236). For the sake of this workshop, we will be using Illumina reads and assemblies only.

The input files are in the shared space at `/shared/team/2025_training/week3/input`. Instead of copying these large files, we will make a symbolic link (a shortcut) to them in our working dirctory:

```bash
ln -s /shared/team/2025_training/week3/input $WD
```

You should now see the `input` directory containing one `.fa` file and a `reads` subdirectory with six `.gz` files:

```bash
ls -R $WD/input
```

---
<!-- reusussing the arow &#9472;&#9472;&#9658;-->