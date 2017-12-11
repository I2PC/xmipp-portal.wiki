

# !xmipp_transform_center_image (v3.0)


## Usage

Center a set of images (preferably with a good SNR, e.g., class averages).    After calling the program, all classes will be centered and they will tend     to show the same orientation. The program centers the images by comparing     the image with its X, Y, and XY mirrors. The orientation is determined by     comparing the image with its X mirror.

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--iter &lt;n`10&gt;  $``:            Limit the maximum shift allowed


## Examples and notes

Center images in smallStack.stk and store results in a different file:<pre>
xmipp_transform_center_image -i smallStack.stk -o stackCentered.stk 
</pre>
## User's comments


