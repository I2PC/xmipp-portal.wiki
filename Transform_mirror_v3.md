

# !xmipp_transform_mirror (v3.0)


## Usage

Flip/Mirror around one of the main axis an image/volume

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $``:            flip around X axis   $ or``:            flip around Y axis   $ or``:            flip around Z axis


## Examples and notes

mirror around x axis:<pre>
xmipp_transform_mirror   -i 128.mrc -o 128x.spi --flipX
</pre>
## User's comments


