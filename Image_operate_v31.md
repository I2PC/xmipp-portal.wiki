

# !xmipp_image_operate (v3.1)


## Usage

A simple Xmipp images calculator. Binary and unary operations

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.



_Binary operations:_    $``:           Sums two images, volumes or adds a numerical value to an image      $ or``:           Substracts two images, volumes or substracts a numerical value to an image      $ or``:           Multiplies two images, volumes, or multiplies per a given number      $ or``:           Divides two images, volumes, or divides per a given number      $ or``:           Minimum of two images, volumes, or number (pixel-wise)      $ or``:           Maximum of two images, volumes, or number (pixel-wise)      $ or``:           Returns -1 if the left value is less, 0 if are equal or 1 if greater.(pixel-wise)      $ or``:           Dot product between two images or volumes

_Relational operations:_    $ or``:           Returns 1 if the pixels values are equal, 0 otherwise (pixel-wise)      $ or``:           Returns 1 if the pixels values are equal  less, 0 otherwise (pixel-wise)      $ or``:           Returns 1 if the pixels values are equal  less, 0 otherwise (pixel-wise)      $ or``:           Returns 1 if the pixels values are equal  less, 0 otherwise (pixel-wise)      $ or``:           Returns 1 if the pixels values are equal  less, 0 otherwise (pixel-wise)      $ or``:           Returns 1 if the pixels values are equal  less, 0 otherwise (pixel-wise)

_Unary operations:_    $ or``:           Computes the natural logarithm of an image      $ or``:           Computes the decimal logarithm of an image      $ or``:           Computes the square root of an image      $ or``:           Computes the absolute value of an image      $ or`--pow &lt;value`2&gt;     $ or``:           Extracts a given slice from a volume      $ or``:           Extracts a given column from a image or volume      $ or``:           Extracts a given row from a image or volume      $ or``:           Compute the radial average of an image      $ or``:           Set the image to 0
## Examples and notes

Sum two volumes and save result<pre>
xmipp_image_operate -i volume1.vol --plus volume2.vol -o result.vol
</pre>Calculate the log10 of an image called example.xmp and store the resulting one in example_log.xmp<pre>
xmipp_image_operate -i example.xmp --log10 -o example_log.xmp
</pre>Calculate the square root of a volume called example.vol and store it in expample_sq.vol<pre>
xmipp_image_operate -i example.vol --sqrt  -o expample_sq.vol
</pre>Extract the slice number 10 of a set of of volumes given in the sel file called volumes.sel. The names of the output images its supposed to be in the selfile images.sel<pre>
xmipp_image_operate -i volumes.sel --slice 10 -o images.sel
</pre>Sum 5 to every image in images.sel and rewrite the input images<pre>
xmipp_image_operate -i images.sel --plus 5
</pre>Substract two volumes:<pre>
xmipp_image_operate -i volume1.vol --minus volume2.vol -o volume3.vol
</pre>Multiply an image by 2 in every pixel:<pre>
xmipp_image_operate -i image.xmp --mult 2 -o image2.xmp
</pre>Divide 2 by the value of every pixel in the image:<pre>
xmipp_image_operate -i 2 -divide image.xmp -o image2.xmp
</pre>Rotational average<pre>
xmipp_image_operate -i image.xmp -radial_avg -o image.rad
</pre> where image.rad is an ascii file for plotting the radial_averaged profile, image.rad.img a radial_averaged image
## User's comments


