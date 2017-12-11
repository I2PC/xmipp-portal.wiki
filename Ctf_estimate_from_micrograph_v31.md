

# !xmipp_ctf_estimate_from_micrograph (v3.1)


## Usage

Estimate the CTF from a micrograph.    The PSD of the micrograph is first estimated using periodogram averaging or    ARMA models ( [See article](http://www.ncbi.nlm.nih.gov/pubmed/12623169)).    Then, the PSD is enhanced ( [See article](http://www.ncbi.nlm.nih.gov/pubmed/16987671)).    And finally, the CTF is fitted to the PSD, being guided by the enhanced PSD    ( [See article](http://www.ncbi.nlm.nih.gov/pubmed/17911028)).

 __See also__ [[Ctf_enhance_psd_v3]]

 __Parameters__

$``:            File with the micrograph      $`--oroot &lt;rootname`&gt;

_PSD estimation_    $`--psd_estimator &lt;method`periodogram&gt;        where &lt;method&gt; can be:

* 
  * 
  *  $`--pieceDim &lt;d`512&gt;  $`--overlap &lt;o`0.5&gt;  $`--skipBorders &lt;s`2&gt;  $`--Nsubpiece &lt;N`1&gt; =:            Each piece is further subdivided into[[NxN]] subpieces.   This option is useful for small micrographs in which    not many pieces of size pieceDim x pieceDim can be defined.    Note that this is not the same as defining a smaller pieceDim.    Defining a smaller pieceDim, would result in a small PSD, while    subdividing the piece results in a large PSD, although smoother.   $`--mode &lt;mode`micrograph&gt;  where &lt;mode&gt; can be:
  * 
  * 
  * 



_CTF fit_    $``:            Do not fit a CTF to PSDs

_ARMA models_    $`--N_AR &lt;N`24&gt;     $`--M_AR &lt;N`24&gt;     $`--N_MA &lt;N`20&gt;     $`--M_MA &lt;N`20&gt;

_Downsampling_    $`--downSamplingPerformed &lt;F`1&gt;

_CTF fit: Optimization constraints_    $`--min_freq &lt;fmin`0.03&gt;     $`--max_freq &lt;fmax`0.35&gt;     $`--fastDefocus &lt;lambda`2&gt; &lt;size=10&gt;     $`--defocus_range &lt;D`8000&gt;     $``:            Show optimization process      $``:            By default, noise is astigmatic      $`--enhance_weight &lt;w`1&gt;     $`--model_simplification &lt;s`0&gt;     $`--bootstrapFit &lt;N`-1&gt;

_CTF fit: Output CTF models_    $`--ctfmodelSize &lt;size`256&gt;

_PSD enhancement_    $``:            Bandpass cutoff. Normalized to 0.5   If fmax>0.35, f1 default=0.01   If fmax<0.35, f1 default=0.02      $``:            Bandpass cutoff. Normalized to 0.5.   If fmax>0.35, f2 default=0.08   If fmax<0.35, f2 default=0.15

_CTF description_    $``:            ctfparam file   Parameters from this file are    overriden by the parameters in the command line      $``:            Angstroms/pixel. Ex: 1.4   This parameter is compulsory if a CTF is needed.      $``:            Accelerating voltage (kV). Ex: 200   This parameter is compulsory if a CTF is needed.      $``:            Milimiters. Ex: 5.6   This parameter is compulsory if a CTF is needed.      $``:            Defocus in Angstroms (Ex: 2000)      $``:            If astigmatic      $`--azimuthal_angle &lt;ang`0&gt;     $`--chromatic_aberration &lt;Ca`0&gt;     $`--energy_loss &lt;espr`0&gt;     $`--lens_stability &lt;ispr`0&gt;     $`--convergence_cone &lt;alpha`0&gt;     $`--longitudinal_displace &lt;DeltaF`0&gt;     $`--transversal_displace &lt;DeltaR`0&gt;     $`--Q0 &lt;Q0`0&gt;     $`--K &lt;K`1&gt;
## Examples and notes

Estimate PSD<pre>
xmipp_ctf_estimate_from_micrograph --micrograph micrograph.mrc --dont_estimate_ctf
</pre>Estimate a single CTF for the whole micrograph<pre>
xmipp_ctf_estimate_from_micrograph --micrograph micrograph.mrc --sampling_rate 1.4 --voltage 200 --spherical_aberration 2.5
</pre>Estimate a single CTF for the whole micrograph providing a starting point for the defocus<pre>
xmipp_ctf_estimate_from_micrograph --micrograph micrograph.mrc --sampling_rate 1.4 --voltage 200 --spherical_aberration 2.5 --defocusU -15000
</pre>Estimate a CTF per region<pre>
xmipp_ctf_estimate_from_micrograph --micrograph micrograph.mrc --mode regions micrograph.pos --sampling_rate 1.4 --voltage 200 --spherical_aberration 2.5 --defocusU -15000
</pre>Estimate a CTF per particle<pre>
xmipp_ctf_estimate_from_micrograph --micrograph micrograph.mrc --mode particles micrograph.pos --sampling_rate 1.4 --voltage 200 --spherical_aberration 2.5 --defocusU -15000
</pre>
## User's comments


