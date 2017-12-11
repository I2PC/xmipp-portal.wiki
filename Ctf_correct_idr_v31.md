

# !xmipp_ctf_correct_idr (v3.1)


## Usage

Correct CTF by using IDR    This utility allows you to make reconstructions removing the effect    of the CTF. The projection images are modified according to a current    guess of the reconstruction and the CTF definition. The modified images    should be used for reconstruction which now serves as a new current guess    for a new IDR iteration.    The method is fully described at [http://www.ncbi.nlm.nih.gov/pubmed/15005161](http://www.ncbi.nlm.nih.gov/pubmed/15005161)

The program will assume that the image phase have already been corrected    (otherwise the initial solution is too far from the true solution and the    algorithm does not converge).

 __See also__ [[Ctf_phase_flip_v3]]

 __Parameters__

$``:           Metadata with images and corresponding CTFs (ctfdat)      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            Volume with the current reconstruction   $`--mu &lt;s`1.8&gt;


## Examples and notes

<pre>
xmipp_ctf_correct_idr -i images.sel --vol currentGuess.vol -o idrCorrectedImages.stk
</pre>
## User's comments


