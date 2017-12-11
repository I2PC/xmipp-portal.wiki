

# !xmipp_volume_correct_bfactor (v3.1)


## Usage

Sharpen a volume by applying a negative B-factor    The high-resolution features are enhanced, thereby correcting    the envelope functions of the microscope, detector etc. Three    modes are available:



1. An automated mode based on methodology developed by [Rosenthal and Henderson](http://www.ncbi.nlm.nih.gov/pubmed/14568533)





1. Based on the fall-off in a reference map (possibly obtained using xmipp_volume_from_pdb)





1. An user-provided (ad hoc) B-factor



 __See also__ [[Volume_enhance_contrast_v3]] [[Volume_from_pdb_v3]] [[Resolution_fsc_v3]]

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            Use automated B-factor fit in flat Wilson region   Note: do not use the automated mode for maps with resolutions   lower than 12-15 Angstroms!   $ or`--ref &lt;fn_ref&gt; &lt;mode`bfactorref&gt;  where &lt;mode&gt; can be:
  * 
  *  $ or``:            Use a user-provided (negative) B-factor



_Specific parameters_    $``:            Pixel size of the input volume (in Angstroms/pixel)       $``:            High-resolution limit for B-factor correction (in Ang.)       $``:            Output file Name with corrected volume       $`--fit_minres &lt;f`15&gt;     $`--fit_maxres &lt;f`-1&gt;     $`--fsc &lt;fscFile`&gt;
## Examples and notes

<pre>
xmipp_correct_bfactor -i volume.vol -o correctedVolume.vol --auto --sampling 1.4 --maxres 10
</pre>To plot the Guinier file you may use:<pre>
gnuplot
set xlabel "d^(-2)"
plot "correctedVolume.vol.guinier" using 1:2 title "log F" with line, "correctedVolume.vol.guinier" using 1:4 title "Corrected log F"with line
</pre>
## User's comments


