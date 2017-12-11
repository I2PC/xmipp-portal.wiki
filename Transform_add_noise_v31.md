

# !xmipp_transform_add_noise (v3.1)


## Usage

Add random noise to the input images.    Noise can be generated using uniform, gaussian or t-student distributions.

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            Type of noise to add   where &lt;rand_mode&gt; can be:
  * 
  * 
  *  $``:           Crop noise histogram below this value    $``:           Crop noise histogram above this value


## Examples and notes

Add noise to a single image, writing in different image:<pre>
xmipp_transform_add_noise -i cleanImage.spi --type gaussian 10 5 -o noisyGaussian.spi
</pre> Following`cleanImage.spi` at left and`noisyGaussian.spi`at right:  Add uniform noise to a volume, overriding input volume:<pre>
xmipp_transform_add_noise -i g0ta.vol -uniform -0.1 0.1
</pre>
## User's comments




