

# !xmipp_transform_symmetrize (v3.1)


## Usage

Symmetrize volumes and images

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            For 2D images: a number   For 3D volumes: a symmetry file or point-group description   Valid point-group descriptions are:   C1, Ci, Cs, Cn (from here on n must be an integer number with no more than 2 digits)   Cnv, Cnh, Sn, Dn, Dnv, Dnh, T, Td, Th, O, Oh   I, I1, I2, I3, I4, I5, Ih, helical   For a full description of symmetries look at&nbsp;<a href="http://xmipp.cnb.csic.es/twiki/bin/view/Xmipp/Symmetry">http://xmipp.cnb.csic.es/twiki/bin/view/Xmipp/Symmetry</a>   $`--helixParams &lt;z&gt; &lt;rot&gt; &lt;rotPhase`0&gt; =:            Helical parameters z(pixels), rot(degrees), rotPhase(degrees)   V(r,theta,z)`V(r,theta+rotHelix+rotPhase,z+zHelix)`:            For 3D volumes: do not generate symmetry subgroup   $``:            by default, the image/volume is wrapped   $``:            compute the sum of the images/volumes instead of the average. This is useful for symmetrizing pieces


## Examples and notes

Symmetrize a list of images with 6 fold symmetry<pre>
   xmipp_symmetrize -i input.sel --sym 6
</pre>Symmetrize with i3 symmetry and the volume is not wrapped<pre>
   xmipp_symmetrize -i input.vol --sym i3 --dont_wrap
</pre>
## User's comments


