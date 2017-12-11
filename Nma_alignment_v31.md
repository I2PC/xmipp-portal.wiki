

# !xmipp_nma_alignment (v3.1)


## Usage

Align images with an atomic or pseudo-atomic (from EM volume) structure by computing deformation amplitudes along normal modes, three Euler angles, and two in-plane shifts    See [here](http://xmipp.cnb.csic.es/twiki/bin/view/Xmipp/Nma_alignment_v3) for further information about the parameters of this program.

 __Parameters__

$``:           Metadata with image filenames      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            Reference atomic or pseudo-atomic structure in PDB format   $`--odir &lt;outputDir`.&gt;  $``:            Resume processing



_Generation of the deformed reference volumes_    $``:            File with a list of mode filenames      $`--sampling_rate &lt;Ts`1&gt;     $`--filterVol &lt;cutoff`15.&gt;     $``:            Center the PDB structure      $`--fixed_Gaussian &lt;std`-1&gt;

_Combined elastic and rigid-body alignment_    $`--trustradius_scale &lt;s`1&gt;     $`--mask &lt;m`&gt;     $``:            Real-space instead of wavelet-space (default) projection matching (global matching) that is refined by local (Fourier central slice) projection matching  Note that wavelet-based method needs the image size to be power of 2      $`--discrAngStep &lt;ang`10&gt;     $`--gaussian_Fourier &lt;s`0.5&gt;     $`--gaussian_Real &lt;s`0.5&gt;     $`--zerofreq_weight &lt;s`0.&gt;
## Examples and notes

<pre>
xmipp_nma_alignment -i images.sel --pdb 2tbv.pdb --modes modelist.xmd --trustradius_scale 1.2 --sampling_rate 3.2 -o output.xmd --resume
</pre>
## User's comments


