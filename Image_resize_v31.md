

# !xmipp_image_resize (v3.1)


## Usage

Resize image or volume dimensions.    You can select different ways to resize your image/volumes.

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            for 2D-images: do not apply transformation stored in metadata   $`--factor, -n &lt;n`0.5&gt;  $ or`--dim, -d &lt;x&gt; &lt;y`x&gt; &lt;z=x&gt;  $ or`--fourier, -f &lt;x&gt; &lt;y`x&gt; &lt;z=x&gt; &lt;thr=1&gt;  $ or`--pyramid, -p &lt;levels`1&gt;  $`--interp &lt;interpolation_type`spline&gt;  where &lt;interpolation_type&gt; can be:
  * 
  * 


## Examples and notes

Resize a group of images to half size<pre>
xmipp_image_resize -i images.xmd --factor 0.5 --oroot halvedOriginal
</pre>For pyramid resizing(increase volume size 4 times):<pre>
xmipp_image_resize -i input/bacteriorhodopsin.vol --pyramid 2 -o bdr_x4.vol
</pre>Resize from 128 to 64 using Fourier<pre>
xmipp_image_resize -i images.xmd --fourier 64 --oroot halvedFourierDim
</pre>
## User's comments


