

# !xmipp_metadata_histogram (v3.1)


## Usage

Calculate histogram from a metadata column(1D) or from a couple of columns(2D)

 __See also__ [[Image_histogram_v3]]

 __Parameters__

$``:            input metadata      $`-o &lt;text_file`/dev/stdout&gt;     $``:            column to create the histogram      $``:            range for the histogram, automatic calculated if not provided      $`--steps &lt;N`100&gt;     $`--col2 &lt;label`&gt;     $`` ( requires --col2 ):            range for second column in 2D histogram      $`--steps2 &lt;N`100&gt;     $`--percentil &lt;p`50.&gt;     $`` ( requires --col2 ):            Only for 2D histograms
## Examples and notes

Calculate the histogram of the column 'angleRot' from a metadata:<pre>
xmipp_metadata_histogram -i images.xmd --col angleRot -o hist.txt
</pre>
## User's comments


