

# !xmipp_transform_mirror (v3.1)


## Usage

Flip/Mirror around one of the main axis an image/volume

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            flip around X axis   $ or``:            flip around Y axis   $ or``:            flip around Z axis


## Examples and notes

mirror around x axis:<pre>
xmipp_transform_mirror   -i 128.mrc -o 128x.spi --flipX
</pre>
## User's comments


