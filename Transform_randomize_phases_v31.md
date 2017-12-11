

# !xmipp_transform_randomize_phases (v3.1)


## Usage

This program randomizes all phases beyond a certain frequency

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $`--freq &lt;mode`discrete&gt;  where &lt;mode&gt; can be:
  * 
  * 


## Examples and notes

Randomize all phases beyond 15 A in a volume whose sampling rate is 2 A/pixel<pre>
xmipp_transform_randomize_phases -i volume.vol --freq continuous 15 2
</pre>
## User's comments


