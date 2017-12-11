

# !xmipp_transform_mask (v3.1)


## Usage

Create or Apply a mask. Count pixels/voxels within a mask

You do not need to give the dimensions of the mask but you simply provide     an example of image/volume you are going to apply the mask to, then the dimensions     are taken from this file and the mask is created. In the creation of the mask,     a file with the mask is written to disk but it is not applied to the input file.

You can generate blank images/volumes with the size of the sample one if you do not     supply any mask type.You may also apply masks without having to generate the corresponding    files (but you also can save them)

This utility also allows you to count the number of pixels/voxels in an image/volume    which are inside a given mask and whose value is below|above or both some threshold.

See [here](http://xmipp.cnb.csic.es/twiki/bin/view/Xmipp/Transform_mask_v3) for more information about the program.

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $`--mask &lt;mask_type`circular&gt;

       where &lt;mask_type&gt; can be:

* 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  *  2D or 3D sincs    if w > 0`> outside sinc    if w < 0 => inside sinc  -m &lt;blob_order`2&gt;  $`-a &lt;blob_alpha`10.4&gt;  $`--center &lt;x0`0&gt; &lt;y0=0&gt; &lt;z0=0&gt;  $``:            Don't apply and save mask   $``:            Voxels within mask >= th   $``:            Voxels within mask <= th   $`--substitute &lt;val`0&gt;


## Examples and notes

Sample at circular mask inside radius 72:<pre>
xmipp_transform_mask  -i reference.vol -o output_volume.vol --mask circular -72
</pre>As above but save mask:<pre>
xmipp_transform_mask  -i reference.vol --create_mask  output_mask.vol --mask circular -25
</pre>Mask and overwrite a selection file:<pre>
xmipp_transform_mask  -i t7_10.sel --mask circular -72
</pre>Mask using rectangular mask:<pre>
xmipp_transform_mask -i singleImage.spi -o salida20.spi --mask rectangular -10 -10
</pre>
## User's comments


