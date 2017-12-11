

# !xmipp_image_find_center (v3.0)


## Usage

Find the best symmetry of rotation of an image or collection of images    It is very useful when you want to calculate the rotational symmetry of     a set of images (in fact it computes the center of the average image).     Image dimensions must be less than 512x512.

 __See also__ [[Xmipp_image_rotational_spectrum_v3]]

 __Parameters__

$``:            Image, image stack or image selfile      $``:            Rootname for output files   <rootname>_center.xmd contains the image center   <rootname>_analyzed_image.xmp (if verbose>=2) contains the image that was actually analyzed      $`--r1 &lt;radius`15&gt;     $`--r2 &lt;radius`80&gt;     $`--r3 &lt;radius`90&gt;     $`--r4 &lt;radius`100&gt;     $``:            Initial center of rotation      $``:            Initial center of rotation      $`--harm &lt;n`1&gt;     $`--opt &lt;opt`-1&gt;
## Examples and notes

<pre>
xmipp_image_find_center -i image.xmp
</pre>
## User's comments


