

# !xmipp_transform_center_image (v3.1)


## Usage

Center a set of images (preferably with a good SNR, e.g., class averages).    After calling the program, all classes will be centered and they will tend    to show the same orientation. The program centers the images by comparing    the image with its X, Y, and XY mirrors. The orientation is determined by    comparing the image with its X mirror.

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $`--iter &lt;n`10&gt;  $``:            Limit the maximum shift allowed


## Examples and notes

Center images in smallStack.stk and store results in a different file:<pre>
xmipp_transform_center_image -i smallStack.stk -o stackCentered.stk
</pre>
## User's comments


