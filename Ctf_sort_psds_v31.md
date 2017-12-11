

# !xmipp_ctf_sort_psds (v3.1)


## Usage

Evaluate the CTFs and PSDs of a set of micrographs.    This process is strongly coupled to the output produced by the preprocessing micrographs step of the Xmipp protocols.    For each input PSD, the program writes its enhanced version since it is used in the computation of some of the criteria.    The different criteria for evaluating the PSDs are:

$ __Damping__: this is the envelope value at the border of the PSD. Micrographs    with a high envelope value at border are either wrongly estimated strongly undersampled.

$ __First zero average__: this is average in Angstroms of the first zero.    Normally, this value should be between 4x and 10x the sampling rate in Angstroms.

$ __Maximum frequency__: this is the resolution (in Angstroms) at which the envelope drops below 1% of the maximum envelope

$ __First zero disagreement__: if the CTF has been estimated by two different methods    (normally Xmipp and Ctffind), then this criterion measures the average disagreement    in Angstroms between the first zero in the two estimates. Low disagreements are    indicative of correct fit.

$ __First zero ratio__: this measures the astigmatism of the CTF by computing the ratio    between the largest and smallest axes of the first zero ellipse. Ratios close to 1    indicate no astigmatism.

$ __Ratio between the standard deviation at 1st zero and 1st minimum__: the variance in the experimental PSD along the    first zero and the first CTF minimum should be approximately equal (ratio=1).

$ __CTF margin__: ratio between the average difference in the experimental PSD between the 1st Thon    ring and its previous zero, and the variance of the experimental PSD along the first zero    first zero and the first CTF minimum should be approximately equal (ratio=1).

$ __Fitting score__: the CTF is computed by fitting a theoretical model to the experimentally observed PSD.    This criterion is the fitting score. Smaller scores correspond to better fits.

$ __Fitting correlation between zeros 1 and 3__: the region between the first and third zeroes    is particularly important since it is where the Thon rings are most visible.    This criterion reports the correlation between the experimental and theoretical PSDs    within this region. High correlations indicate good fits.

$ __Non-astigmatic validity__: if we consider the CTF cosine part in the direction U and V    and add both as if they were waves, this criterion shows the frequency (in Angstroms) at which    both waves would interfere completely destructively. Beyond this frequency, it cannot be assumed that    a non-astigmatic CTF correction can manage an astigmatic CTF

$ __PSD correlation at 90 degrees__: The PSD of non-astigmatic micrographs correlate well    with itself after rotating the micrograph 90 degrees. This is so because non-astigmatic    PSDs are circularly symmetrical, while astigmatic micrographs are elliptically symmetrical.    High correlation when rotating 90 degrees is an indicator of non-astigmatism.    This criterion is computed on the enhanced PSD. See [[Ctf_enhance_psd_v3]].

$ __PSD radial integral__: this criterion reports the integral of the radially symmetrized PSD.    This criterion can highlight differences among the background noises of micrographs.    This criterion is computed on the enhanced PSD. See [[Ctf_enhance_psd_v3]].

$ __PSD variance__: the PSD is estimated by averaging different PSD local estimates in small regions of the micrograph.    This criterion measures the variance of the different PSD local estimates. Untilted micrographs    have equal defoci all over the micrograph, and therefore, the variance is due only to noise.    However, tilted micrographs have an increased PSD variance since different regions of the micrograph    have different defoci. Low variance of the PSD are indicative of non-tilted micrographs

$ __PSD Principal Component 1 Variance__: when considering the local PSDs previously defined as vectors    in a multidimensional space, we can compute the variance of their projection onto the first principal component axis.    Low variance of this projection is indicative of a uniformity of local PSDs, i.e., this is another measure    of the presence of tilt in the micrograph.

$ __PSD PCA Runs test__: when computing the projections onto the first principal component, as discussed in the previous criterion,    one might expect that the sign of the projection is random for untilted micrographs. Micrographs with a marked    non-random pattern of projections are indicative of tilted micrographs. The larger the value of this criterion, the less random the pattern is.

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`micrograph&gt;  $`-o, --output &lt;output_file`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.



_Enhancement filter parameters_    $`-f1 &lt;freq_low`0.02&gt;     $`-f2 &lt;freq_high`0.2&gt;     $`-decay &lt;freq_decay`0.02&gt;     $`-m1 &lt;mfreq_low`0.01&gt;     $`-m2 &lt;mfreq_high`0.45&gt;     $`--downsampling &lt;K`1&gt;
## User's comments


