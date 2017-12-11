

# !xmipp_volume_reslice (v3.0)


## Usage

Reslice a volume aligning any X or Y direction with Z axis.    The output volume also has the dimensions rotated, so all the information in the volume is kept.

 __See also__ [[Transform_geometry_v3]]

 __Parameters__

$``:            Input volume file      $``:            Output volume file      $``:            Face to be brought to front.         where &lt;new_front_face&gt; can be:

* 
  * 
  * 
  * 
  *  $``:            Flip the slices along Z axis after reslice


## Examples and notes

Reslice a volume showing left face as new front face:<pre>
xmipp_volume_reslice -i original.vol -o resliced.vol --face left 
</pre>
## User's comments


