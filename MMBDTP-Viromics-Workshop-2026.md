<p>This workshop was redesigned by Raphael Hans Lwesya, adopting the training  created by: </p>
<ul>
<li>Evelien Adriaenssens</li>
<li>Andrea Telatin</li>
<li>Ryan Cook</li>
</ul>

<p>Support for the workshop was provided by <a href="https://www.climb.ac.uk/getting-started/">CLIMB</a>.</p>
<p>CLIMB allows us to run the entire workshop from your browser, using
Linux terminals (but Jupyter notebooks and R Studio are available too). To learn
more about the system, you can <a href="https://docs.climb.ac.uk/">check their documentation</a>.</p>
<hr>
<h2>Workflow at a glance</h2>
<pre><code>assembly (.fa) ──► geNomad ──► dereplicate.sh ──► CheckV ──► minimap2 + samtools ──► CoverM
                  (find viruses)  (cluster to vOTUs)  (quality)    (map reads)            (abundance table)
</code></pre>
<hr>
