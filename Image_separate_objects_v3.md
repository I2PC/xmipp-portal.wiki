

# !xmipp_image_separate_objects (v3.0)


## Usage

Separate different disconnected objects in a binary volume.     In this way, small objects can be separated from large ones in     reconstructions. This is very useful for reconstructions. Objects     are written in separate files as binary volumes, too. Output volume     number 1 is the background, number 2 corresponds to object 1, number 3     to object 2 ... This program also tells you the number of voxels on     each object.

 __See also__ [[Transform_morphology_v3]] [[Transform_threshold_v3]] [[Transform_mask_v3]] [[Volume_segment_v3]]

 __Parameters__

$``:            Input image or volume      $`--oroot &lt;fn_root`&gt;     $``:            Produce inverse masks      $`--min_size &lt;size`0&gt;
## User's comments


