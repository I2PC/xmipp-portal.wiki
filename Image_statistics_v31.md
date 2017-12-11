

# !xmipp_image_statistics (v3.1)


## Usage

Display statistics of 2D/3Dimages. A mask can be applied. Average Images may be computed    All images must have same size               Mask is ignored  for this operation    NOTE: Geometry will NOT be applied to volumes even if apply_geo flag is on

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            for 2D-images: do not apply transformation stored in metadata   $``:            Save the statistics in this metadata file.   $``:            Do not show labels for statistics.   $``:            Also show angles in the image header.   $``:            Save 2D and 3D masks.   $`--save_image_stats &lt;stats_root`&gt;  $`--mask &lt;mask_type`circular&gt;  where &lt;mask_type&gt; can be:
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  *  $`--center &lt;x0`0&gt; &lt;y0=0&gt; &lt;z0=0&gt;


## User's comments


