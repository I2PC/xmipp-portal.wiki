

# !xmipp_mlf_refine3d (v3.1)


## Usage

Separate structurally heterogenous data sets into homogeneous classes by a    multi-reference 3D-angular refinement using a maximum-likelihood(ML) target function.

 __Parameters__

$``:            Metadata or stack with input images       $`--nref &lt;int`1&gt;     $`--ref &lt;reference_file`&gt;     $`--oroot &lt;rootname`mlf2d&gt;     $``:            Also check mirror image of each reference       $`--thr &lt;N`1&gt;     $`--iem &lt;blocks`1&gt;     $`` ( requires --sampling_rate ):            do not use any CTF correction, you should provide sampling rate      $``:            If provided, this sampling rate will overwrites the one in the ctf file      $`--ang &lt;float`10&gt;

_ML additional options:_    $`--eps &lt;float`5e-5&gt;     $`--iter &lt;int`25&gt;     $`--psi_step &lt;float`5.&gt;     $`--noise &lt;float`1&gt;     $`--offset &lt;float`3.&gt;     $`--frac &lt;docfile`&gt;     $`-C &lt;double`1e-12&gt;     $``:            Kick-start the fast algorithm from all-zero offsets       $``:            Do not re-estimate the standard deviation in the pixel noise       $``:            Do not re-estimate the standard deviation in the origin offsets       $``:            Do not re-estimate the model fractions       $`--student &lt;df`6&gt; =:            Use t-distributed instead of Gaussian model for the noise    df` Degrees of freedom for the t-distribution`:            Refined normalization parameters for each particle       $``:            Save memory A(deprecated)      $``:            Save memory B(deprecated)      $`--search_shift &lt;int`3&gt;     $`--reduce_snr &lt;factor`1&gt;     $``:            Use this if the experimental images have not been phase flipped       $``:            Use this if the references (-ref) are not CTF-deconvoluted       $`--limit_resolution &lt;first_high`0&gt; &lt;high=0&gt; &lt;low=999&gt;     $`--fix_high &lt;float`-1&gt;     $``:

_Additional options:_    $`--recons &lt;recons_type`wlsART&gt;        where &lt;recons_type&gt; can be:

* 
  * 
  *  $``:            Start wlsART reconstructions from all-zero volumes    $`--sym &lt;symfile`c1&gt;  $`--low_pass &lt;freq`-1&gt;  $`--sym_mask &lt;maskfile`&gt;  $`--tilt &lt;min`-91.&gt; &lt;max=91.&gt;  $``:            Randomly perturb reference projection directions


## User's comments


