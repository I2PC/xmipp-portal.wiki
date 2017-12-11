

# !xmipp_angular_continuous_assign (v3.0)


## Usage

Make a continuous angular assignment    This program assigns Euler angles to experimental projections by     minimizing the difference between the given experimental image and     the central slice of a reference volume in Fourier space. All     interpolations are based on a B-spline model of the images and the     volume. The translations are also optimized. Since an iterative     optimization is performed, it must be initialized with some rough     estimate of the angles. The output of xmipp_angular_predict can be     used as initialization without any transformation.    The method is fully described at [http://www.ncbi.nlm.nih.gov/pubmed/15885434](http://www.ncbi.nlm.nih.gov/pubmed/15885434)

 __Parameters__

$``:           Metadata with initial alignment      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`-o, --output &lt;output_file`&gt;  $``:            Reference volume   $`--gaussian_Fourier &lt;s`0.5&gt;  $`--gaussian_Real &lt;s`0.5&gt;  $`--zerofreq_weight &lt;s`0.&gt;  $`--max_iter &lt;max`60&gt;  $`--max_shift &lt;s`-1&gt;  $`--max_angular_change &lt;a`-1&gt;


## Examples and notes

A typical use is:<pre>
xmipp_angular_continuous_assign -i anglesFromDiscreteAssignment.doc --ref reference.vol -o assigned_angles.xmd
</pre>
## User's comments


