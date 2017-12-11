

# !xmipp_image_histogram (v3.1)


## Usage

Calculate histogram from a list of images/volumes

 __See also__ [[Metadata_histogram_v3]]

 __Parameters__

$``:            input metadata, image, volume or stack      $``:            output text file with histogram      $``:            range for the histogram, automatic calculated if not provided      $`--steps &lt;N`100&gt;     $``:            normalize histogram       $`--mask &lt;mask_type`circular&gt;        where &lt;mask_type&gt; can be:

* 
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

Create the histogram from an stack setting number of steps to 20<pre>
xmipp_histogram -i input/images_some.stk -o hist.txt --steps 20
</pre> You can use the`hist.txt` file with`gnuplot` to produce graphical histogram After you enter`gnuplot`terminal you can use:<pre>
gnuplot> plot "kk.txt" using 1:2 title "Histogram" with steps
</pre>
## User's comments


