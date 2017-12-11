

# !xmipp_micrograph_automatic_picking (v3.1)


## Usage

Automatic particle picking for micrographs    The algorithm is designed to learn the particles from the user, as well as from its own errors.    The algorithm is fully described in [this paper](http://www.ncbi.nlm.nih.gov/pubmed/19555764).

 __Parameters__

$``:            Micrograph image      $``:            Output rootname      $``:            Operation mode         where &lt;mode&gt; can be:

* 
  * 
  * 
  * 
  *  $``:            Bayesian model of the particles to pick   $``:            Particle size in pixels   $`--thr &lt;p`1&gt;  $``:            Perform a fast preprocessing of the micrograph (Fourier filter instead of Wavelet filter)   $``:            Read the micrograph in memory   $`--filter_num &lt;n`6&gt;  $`--NPCA &lt;n`4&gt;  $`--NCORR &lt;n`2&gt;  $`--autoPercent &lt;n`90&gt;


## Examples and notes

Automatically select particles during training:<pre>
xmipp_micrograph_automatic_picking -i micrograph.tif --particleSize 100 --model model --thr 4 --outputRoot micrograph --mode try
</pre>Training:<pre>
xmipp_micrograph_automatic_picking -i micrograph.tif --particleSize 100 --model model --thr 4 --outputRoot micrograph --mode train manual.pos
</pre>Automatically select particles after training:<pre>
xmipp_micrograph_automatic_picking -i micrograph.tif --particleSize 100 --model model --thr 4 --outputRoot micrograph --mode autoselect
</pre>
## User's comments


