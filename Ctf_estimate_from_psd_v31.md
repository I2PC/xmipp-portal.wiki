

# !xmipp_ctf_estimate_from_psd (v3.1)


## Usage

Adjust a parametric model to a PSD file.    The PSD is enhanced ( [See article](http://www.ncbi.nlm.nih.gov/pubmed/16987671)).    And finally, the CTF is fitted to the PSD, being guided by the enhanced PSD    ( [See article](http://www.ncbi.nlm.nih.gov/pubmed/17911028)).

 __See also__ [[Ctf_estimate_from_micrograph_v3]] [[Ctf_enhance_psd_v3]]

 __Parameters__

$``:            PSD file

_Downsampling_    $`--downSamplingPerformed &lt;F`1&gt;

_CTF fit: Optimization constraints_    $`--min_freq &lt;fmin`0.03&gt;     $`--max_freq &lt;fmax`0.35&gt;     $`--fastDefocus &lt;lambda`2&gt; &lt;size=10&gt;     $`--defocus_range &lt;D`8000&gt;     $``:            Show optimization process      $``:            By default, noise is astigmatic      $`--enhance_weight &lt;w`1&gt;     $`--model_simplification &lt;s`0&gt;     $`--bootstrapFit &lt;N`-1&gt;

_CTF fit: Output CTF models_    $`--ctfmodelSize &lt;size`256&gt;

_PSD enhancement_    $``:            Bandpass cutoff. Normalized to 0.5   If fmax>0.35, f1 default=0.01   If fmax<0.35, f1 default=0.02      $``:            Bandpass cutoff. Normalized to 0.5.   If fmax>0.35, f2 default=0.08   If fmax<0.35, f2 default=0.15

_CTF description_    $``:            ctfparam file   Parameters from this file are    overriden by the parameters in the command line      $``:            Angstroms/pixel. Ex: 1.4   This parameter is compulsory if a CTF is needed.      $``:            Accelerating voltage (kV). Ex: 200   This parameter is compulsory if a CTF is needed.      $``:            Milimiters. Ex: 5.6   This parameter is compulsory if a CTF is needed.      $``:            Defocus in Angstroms (Ex: 2000)      $``:            If astigmatic      $`--azimuthal_angle &lt;ang`0&gt;     $`--chromatic_aberration &lt;Ca`0&gt;     $`--energy_loss &lt;espr`0&gt;     $`--lens_stability &lt;ispr`0&gt;     $`--convergence_cone &lt;alpha`0&gt;     $`--longitudinal_displace &lt;DeltaF`0&gt;     $`--transversal_displace &lt;DeltaR`0&gt;     $`--Q0 &lt;Q0`0&gt;     $`--K &lt;K`1&gt;
## User's comments


