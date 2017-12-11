

# !xmipp_reconstruct_wbp (v3.0)


## Usage

Generate 3D reconstruction from projections using the Weighted [[BackProjection]] algorithm.    This program allows you to generate 3D reconstructions from projections     using the Weighted [[BackProjection]] algorithm with arbitrary geometry as     described by Radermacher, M. (1992) Weighted back-projection methods.     Electron Tomography, ed. by J. Frank, Plenum Press.

 __See also__ [[Angular_projection_matching_v3]] [[Angular_discrete_assign_v3]] [[Angular_continuous_assign_v3]]

 __Parameters__

$``:            selection file with input images and Euler angles      $`-o &lt;name`wbp.vol&gt;     $`--doc &lt;docfile`&gt;     $`--radius &lt;int`-1&gt;     $`--sym &lt;sym`&gt; =:            Enforce symmetry   A symmetry file or point-group description.  Valid point-group descriptions are: C1, Ci, Cs, Cn   (from here on n must be an integer number with no   more than 2 digits) Cnv, Cnh, Sn, Dn, Dnv, Dnh, T,   Td, Th, O, Oh I, I1, I2, I3, I4, I5, Ih. For a full   description of symmetries look at&nbsp;<a href="http://xmipp.cnb.csic.es/twiki/bin/view/Xmipp/Symmetry">http://xmipp.cnb.csic.es/twiki/bin/view/Xmipp/Symmetry</a>      $`--threshold &lt;float`0.005&gt;     $`--filsam &lt;float`5&gt;     $``:            Use each image instead of sampled representatives for filter   If this option is given, all experimental images will be used   in the summation to calculate the arbitrary geometry filter. For   large datasets this may be considerably slower than the default   option of using representative projection directions      $``:            Use weights stored in image headers or the input metadata
## Examples and notes

<pre>
xmipp_reconstruct_wbp -i images.sel -o reconstruction.vol
</pre>
## User's comments


