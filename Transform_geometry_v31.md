

# !xmipp_transform_geometry (v3.1)


## Usage

Apply geometric transformations to images. You can shift, rotate and scale a group of images/volumes.     By default the geometric transformations will be read from a metadata, if provided. Also,     the original images will be preserved if possible, trying to write out transformations to     the output metadata. If output is not specified, the original files will be overwritten.     When output param -o is a stack file, associated metadata file is also generated using same rootname.     If geometrical transformation are applied, involved labels are reset in output metadata.

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            for 2D-images: do not apply transformation stored in metadata



_Transformations_    $`--rotate &lt;ang`0&gt;     $``:            Rotation of volumes.         where &lt;rotation_type&gt; can be:

* 
  * 
  * 
  * 
  *  $`--scale, -s &lt;factor`1&gt;  $`--shift &lt;x`0&gt; &lt;y=0&gt; &lt;z=0&gt;  $``:            Flip images, only valid for 2D



_Other options_    $`--interp &lt;interpolation_type`spline&gt;        where &lt;interpolation_type&gt; can be:

* 
  * 
  *  $``:            Apply inverse transformations   $``:            By default, the original images are preserved   and the alignment information is stored in metadata   $``:            By default, the image/volume is wrapped   $``:            Print transformation matrix to screen


## Examples and notes

Write a metadata with geometrical transformations keeping the reference to original images:<pre>
xmipp_transform_geometry -i mD1.xmd --shift 2 3 4 --scale 1.2 --rotate 23 -o newGeo.xmd
</pre>Write a metadata with geometrical transformations copying original images to new stack file:<pre>
xmipp_transform_geometry -i mD1.xmd --shift 2 3 4 --scale 1.2 --rotate 23 -o newGeo.stk
</pre>Apply geometrical transformations to images ,reset involved labels and save in new metadata and stack files:<pre>
xmipp_transform_geometry -i mD1.xmd --shift 2 3 4 --scale 1.2 --rotate 23 -o newGeo.xmd --apply_transform
</pre>To simply apply the transformations in a metadata to the images:<pre>
xmipp_transform_geometry -i mD1.xmd --apply_transform
</pre>Shift a volume by 10, 5 and -10 in x,y and z and dont wrapping<pre>
xmipp_transform_geometry -i a.vol --shift 10 5 -10 -o b.vol --dont_wrap
</pre>Scale a group of images to half size, not modifying image dimensions neither original image files<pre>
xmipp_transform_geometry -i images.xmd --scale 0.5 -o halvedOriginal.xmd
</pre>
## User's comments


