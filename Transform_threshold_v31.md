

# !xmipp_transform_threshold (v3.1)


## Usage

Threshold volumes and images

 __See also__ [[Transform_mask_v3]] [[Transform_morphology_v3]]

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            Select pixels meeting   where &lt;mode&gt; can be:
  * 
  * 
  *  $`--substitute &lt;substitutionMode`value&gt;  where &lt;substitutionMode&gt; can be:
  * 
  * 
  * 
  * 


## Examples and notes

Threshold a volume below a threshold<pre>
xmipp_transform_threshold -i volume.vol -o volumeThresholded.vol --select below 0.01 --substitute value 0
</pre>Generate a binary mask based on a threshold and apply it<pre>
xmipp_transform_threshold -i volume.vol -o mask.vol --select below 0.5 --substitute binarize
xmipp_transform_morphology -i mask.vol --dil
xmipp_transform_mask -i volume.vol -o volumeMasked.vol --mask mask.vol
</pre>
## User's comments


