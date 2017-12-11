

# !xmipp_transform_range_adjust (v3.1)


## Usage

Adjust the grey level value of the pixels to a specified range.

 __See also__ [[Transform_normalize_v3]]

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            Output minimum and maximum values.   $`--noise &lt;sigma`0&gt;  $`--mask &lt;mask_type`circular&gt;  where &lt;mask_type&gt; can be:
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  *  $`--center &lt;x0`0&gt; &lt;y0=0&gt; &lt;z0=0&gt;


## Examples and notes

Adjust an image in the range [-1, 1]:<pre>
xmipp_transform_range_adjust -i image.xmp -o image_adjust.xmp --range -1 1
</pre>Adjust images in a stack applying a circular mask:<pre>
xmipp_transform_range_adjust -i images.stk -o image_adjust.stk --range -1 1 --mask circular -32
</pre>Adjust a selection file in the range [-100, 100] with sigma noise 10:<pre>
xmipp_transform_range_adjust -i selection.sel --oroot images/im_adjust:spi -o selection_adjust.sel --range -100 100 --noise 10
</pre>
## User's comments


