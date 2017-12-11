

# !xmipp_transform_geometry (v3.0)


## Usage

Apply geometric transformations to images. You can shift, rotate and scale                                                                   a group of images/volumes. By default the geometric transformations will be                                                                  read from a metadata, if provided. Also, the original images will be preserved                                                               if possible, trying to write out transformations to the output metadata.                                                                     If output is not specified, the original images will be overwritten.

 __Parameters__

$``:            Input file: metadata, stack, volume or image.       $`-o, --output &lt;output_file`&gt;                      $`--oroot &lt;root`&gt;

_Transformations_    $``:           Perform rotation         where &lt;rotation_type&gt; can be:

* 
  * 
  * 
  * 
  *  $``:           Perform scaling   All types of scaling produces a resize of images, except`factor`   where &lt;scale_type&gt; can be:
  * 
  * 
  * 
  *  $`--shift &lt;x&gt; &lt;y`0&gt; &lt;z=0&gt;  $``:            Flip images, only valid for 2D



_Other options_    $`--interp &lt;interpolation_type`spline&gt;        where &lt;interpolation_type&gt; can be:

* 
  * 
  *  $``:            Apply inverse transformations   $``:            By default, the original images are preserved   and the alignment information is stored in metadata   $``:            By default, the image/volume is wrapped   $``:            Print transformation matrix to screen


## Examples

To simply apply the transformations in a metadata to the images:<pre>
   xmipp_transform_geometry -i mD1.doc --apply_transform
</pre>Shift a volume by 10, 5 and -10 in x,y and z and dont wrapping<pre>
   xmipp_transform_geometry -i a.vol --shift 10 5 -10 -o b.vol --dont_wrap
</pre>Scale a group of images to half size, not modifying image dimensions neither original image files<pre>
   xmipp_transform_geometry -i images.doc --scale factor 0.5 --oroot halvedOriginal
</pre>Scaling (from 128 to 64) using Fourier (this will apply tranformations)<pre>
   xmipp_transform_geometry -i images.doc --scale dim 128 --oroot halvedFourierDim
</pre>For pyramid scaling(reducing image size 4 times):<pre>
   xmipp_transform_geometry -i images.doc --scale pyramid -2 --oroot halvedPyramidDim
</pre>
## User's comments


