

# !xmipp_ctf_enhance_psd (v3.1)


## Usage

Enhances the visibility of the Thon rings in a Power Spectrum Density (PSD).

 __See also__ [[Ctf_estimate_from_micrograph_v3]]

 __Parameters__

$``:           Metadata with PSDs or a single PSD      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $`--method &lt;mth`filter&gt;  where &lt;mth&gt; can be:
  *  Ad hoc filters. The algorithm is fully described at&nbsp;<a href="http://www.ncbi.nlm.nih.gov/pubmed/16987671">this article</a>   The frequency limits define a raised-cosine bandpass filter, frequencies are normalized to 0.5
  * 



_Output parameters_    $``:            By default, the output is centered      $``:            Don't take log10 before working

_Output mask parameters_    $`--m1 &lt;freq_low`0.025&gt;     $`--m2 &lt;freq_high`0.3&gt;
## Examples and notes

<pre>
xmipp_ctf_enhance_psd -i myPSD.psd -o myPSD_enhanced.psd
</pre>
## User's comments


