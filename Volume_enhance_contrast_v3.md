

# !xmipp_volume_enhance_contrast (v3.0)


## Usage

Enhance volume contrast by applying a non-linear transformation to gray levels    The contrast enhancement is based on an evolution of an article of [Sean Matz](http://www.ncbi.nlm.nih.gov/pubmed/16579377) and is further     explained [here](http://biocomp.cnb.csic.es/~coss/Articulos/Fuentes2010.pdf)    The algorithm detects the molecule borders and applies a nonlinear transformation     of the gray values

 __See also__ [[Volume_correct_bfactor_v3]]

 __Parameters__

$``:            Input volume      $`-o &lt;file`&gt;     $``:            Remove the noise of the background      $`--alpha &lt;a`0.01&gt;     $`--lowerIntensity &lt;intensity`0&gt;     $`--saveMask &lt;filename`&gt;
## Examples and notes

<pre>
xmipp_volume_enhance_contrast -i volume.vol -o volumeEnhanced.vol
</pre>
## User's comments


