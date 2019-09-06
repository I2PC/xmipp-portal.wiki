

# xmipp_transform_normalize (v3.1)


## Usage

Change the range of intensity values of pixels.    In general, most of the methods requires a background to separate particles from noise

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            for 2D-images: do not apply transformation stored in metadata   $`--method &lt;mth`[[NewXmipp]]&gt;  where &lt;mth&gt; can be:
  * [[OldXmipp]]  I=(I-m(I))/stddev(I)   Avg(I)`0, Stddev(I)`1, does not need background
  * 
  * [[NewXmipp]]  I=(I-m(bg))/stddev(bg)   Avg(bg)`0, Stddev(I)`1   Positivity constraints can be added in reconstruction
  *  I=(I-mean(I))/(stddev(I)*cos(tilt))   does not need background, it assumes the tilt series is vertically aligned   Similar to[[OldXmipp]] but with an extra division by the cos(tilt)
  * 
  * [[NewXmipp2]]
  * 
  * 
  * 
  *  Subtract ramp and then [[NewXmipp]]
  *  $``:            Invert contrast.   $`--thr_black_dust &lt;sblack`-3.5&gt;  $`--thr_white_dust &lt;swhite`3.5&gt;  $`--thr_neigh &lt;value`1.2&gt;  $``:            Requires --method Random. I=aI+b.   $``:            Apply a mask depending on the tilt   requires --method Tomography or Tomography0   $``:

       where &lt;mode&gt; can be:

* 
  * 
  *  $ or`--mask &lt;mask_type`circular&gt;  where &lt;mask_type&gt; can be:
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

Normalize using [[OldXmipp]] method<pre>
xmipp_transform_normalize -i images.sel --method [[OldXmipp]]
</pre>Normalize 64x64 images using [[NewXmipp]] method<pre>
xmipp_transform_normalize -i images.sel --method [[NewXmipp]] --background circle 29
</pre>Normalize 64x64 images using [[NewXmipp]] method and a crown mask<pre>
xmipp_transform_normalize -i images.sel --method [[NewXmipp]] --mask crown 29 32
</pre>Normalize a volume to have zero mean and unit variance<pre>
xmipp_transform_normalize -i volume.vol --method [[OldXmipp]]
</pre>Normalize a volume so that the noise outside a sphere of radius 29 has zero mean and unit variance<pre>
xmipp_transform_normalize -i volume.vol --background circle 29
</pre>
## User's comments


