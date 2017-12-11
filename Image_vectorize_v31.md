

# !xmipp_image_vectorize (v3.1)


## Usage

Convert an image/volume to data and viceversa.    Data is the file format used by [[KerDenSOM]] and other classification programs

 __Parameters__

$``:            If Image->Vector: Input Single image/volume/stack or selfile   If Vector->Image: Input Vector metadata      $``:            If Image->Vector: Output vector metadata   If Vector->Image: Output stack      $`--mask &lt;mask_type`circular&gt;        where &lt;mask_type&gt; can be:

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

Produce vectors from images or volumes<pre>
xmipp_image_vectorize -i projections.sel -o vectors.xmd
</pre>Produce images from vectors<pre>
xmipp_image_vectorize -i vectors.xmd -o images.stk
</pre>Produce vectors from images or volumes with a mask<pre>
xmipp_image_vectorize -i projections.sel -o vectors.xmd --mask circular -16
</pre>Produce images from vectors that were defined using a mask<pre>
xmipp_image_vectorize -i vectors.xmd -o images.stk --mask circular -16
</pre>
## User's comments


