

# !xmipp_image_residuals (v3.1)


## Usage

Analyze image residuals

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.


## Examples and notes

<pre>
xmipp_image_residuals -i residuals.stk -o autocorrelations.stk --save_metadata_stack autocorrelations.xmd
</pre>
## User's comments


