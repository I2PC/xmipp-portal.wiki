

# !xmipp_transform_mask (v3.0)


## Usage

Create or Apply a mask. Count pixels/voxels within a mask

You do not need to give the dimensions of the mask but you simply provide     an example of image/volume you are going to apply the mask to, then the dimensions     are taken from this file and the mask is created. In the creation of the mask,     a file with the mask is written to disk but it is not applied to the input file.

You can generate blank images/volumes with the size of the sample one if you do not     supply any mask type.You may also apply masks without having to generate the corresponding    files (but you also can save them)

This utility also allows you to count the number of pixels/voxels in an image/volume    which are inside a given mask and whose value is below|above or both some threshold.

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--mask &lt;mask_type`circular&gt;

       where &lt;mask_type&gt; can be:

* 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  *  2D or 3D sincs    if w > 0`> outside sinc    if w < 0 => inside sinc  -m &lt;blob_order`2&gt;  $`-a &lt;blob_alpha`10.4&gt;  $`--center &lt;x0`0&gt; &lt;y0=0&gt; &lt;z0=0&gt;  $``:            Don't apply and save mask   $``:            Voxels within mask >= th   $``:            Voxels within mask <= th   $`--substitute &lt;val`0&gt;


## Examples and notes

Sample at circular mask inside radius 72:<pre>
xmipp_transform_mask  -i reference.vol -o output_volume.vol --mask circular -72
</pre>As above but save mask:<pre>
xmipp_transform_mask  -i reference.vol --create_mask  output_mask.vol --mask circular -25
</pre>Mask and overwrite a selection file:<pre>
xmipp_transform_mask  -i t7_10.sel --mask circular -72
</pre>Mask using rectangular mask:<pre>
xmipp_transform_mask -i singleImage.spi -o salida20.spi --mask rectangular -10 -10
</pre>
## Creating a mask

Most of the masks are valid in 2D and 3D. If a mask is nonsense in some space (2D or 3D) then no mask is generated, for instance, an image with all 1's would be generated if a mask is nonsense in 2D

<table>
  <tr>
    <td>
      
    </td>
  <th>
Inner  </th>
  <th>
Outer  </th>
  </tr>
  <tr>
  <th>
Circular  </th>
    <td>
      /circular_inner.gif
    </td>
    <td>
      /circular_outer.gif
    </td>
  </tr>
  <tr>
  <th>
Rectangular  </th>
    <td>
      /rectangular_inner.gif
    </td>
    <td>
      /rectangular_outer.gif
    </td>
  </tr>
  <tr>
  <th>
Crown  </th>
    <td>
      /crown_inner.gif
    </td>
    <td>
      /crown_outer.gif
    </td>
  </tr>
  <tr>
  <th>
Gaussian  </th>
    <td>
      /gaussian_inner.gif
    </td>
    <td>
      /gaussian_outer.gif
    </td>
  </tr>
  <tr>
  <th>
Raised Cosine  </th>
    <td>
      /raised_cosine_inner.gif
    </td>
    <td>
      /raised_cosine_outer.gif
    </td>
  </tr>
  <tr>
  <th>
Raised Crown  </th>
    <td>
      /raised_crown_inner.jpg
    </td>
    <td>
      /raised_crown_outer.jpg
    </td>
  </tr>
</table>
_Circular (2D) and Spherical (3D) masks_



* `` A binary mask (0 or 1) is generated |  If`R>0` then the exterior of the circle/sphere is 1 and the interior is 0  |  /circular_outer.gif  | |  If`R<0` then the interior of the circle/sphere is 1 and the exterior is 0  |  /circular_inner.gif  |



_Rectangular (2D) and Box (3D) masks_



* `` A binary mask (0 or 1) is generated. If`Zrect` is not given you cannot apply this mask to volumes |  If`X,Y,Z>0` then the exterior of the rectangle/box is 1 and the interior is 0  |  /rectangular_outer.gif  | |  If`X,Y,Z<0` then the interior of the rectangle/box is 1 and the exterior is 0  |  /rectangular_inner.gif  |



_Circular (2D) and Spherical (3D) crowns_



* `` A binary mask (0 or 1) is generated |  If`R1,R2>0` then the exterior of the circular/spherical crown is 1 and the interior is 0  |  /crown_outer.gif  | |  If`R1,R2<0` then the interior of the circular/spherical crown is 1 and the exterior is 0  |  /crown_inner.gif  |



_3D cylinders_



* `` A binary mask (0 or 1) is generated |  If`R,H>0` then the exterior of the cylinder is 1 and the interior is 0  |    | |  If`R,H<0` then the interior of the cylinder is 1 and the exterior is 0  |    |



_3D cones_



* `` A binary cone-shaped mask (0 or 1) is generated. The cone has an aperture angle of theta degrees and is parallel to the Z-axis |  If`theta>0` then the exterior of the cone is 0 and the inside is 1  |    | |  If`theta<0` then the interior of the cone is 0 and the exterior is 1  |    |



_3D wedges_



* `` A binary mask is created corresponding to a missing wedge in Fourier-Space, for data that is collected between tilting angles`theta0`[-90,0]= and`thetaF`[0,90]=. The Y-axis is supposed to be the tilting axis.



_2D and 3D Gaussians_



* `` A continuous mask [0,1] is generated |  If`sigma>0` then the exterior of the gaussian is 1 and the interior is 0  |  /gaussian_outer.gif  | |  If`sigma<0` then the interior of the gaussian is 1 and the exterior is 0  |  /gaussian_inner.gif  |



_2D and 3D raised cosines_



* `` A continuous mask [0,1] is generated. For R1<R<R2 the mask performs a smooth adaptation from 0 to 1 |  If`R1,R2>0` then the exterior of the circle/sphere crown is 1 and the interior is 0  |  /raised_cosine_outer.gif  | |  If`R1,R2<0` then the interior of the circle/sphere crown is 1 and the exterior is 0  |  /raised_cosine_inner.gif  |



_2D and 3D raised crowns_



* `` A continuous mask`[0,1]` is generated. For`R1-pix_width<R<R1+pix_width` the mask performs a smooth adaptation from 0 to 1, in`R1+pix_width<R<R2-pix_width` is constant and`R2-pix_width<R<R2+pix_width` it is also smooth |  If`R1,R2>0` then the exterior of the circle/sphere crown is 1 and the interior is 0  |  /raised_crown_outer.jpg  | |  If`R1,R2<0` then the interior of the circle/sphere crown is 1 and the exterior is 0  |  /raised_crown_inner.jpg  |



_Masks from files_

* `` A binary file is read from the selected file. It can be a 2D or a 3D binary mask


## User's comments




