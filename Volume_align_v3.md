

# !xmipp_volume_align (v3.0)


## Usage

Align two volumes varying orientation, position and scale

 __Parameters__

$``:            the first volume to align      $``:            the second one      $`--rot &lt;rot0`0&gt; &lt;rotF=0&gt; &lt;step_rot=1&gt;     $`--tilt &lt;tilt0`0&gt; &lt;tiltF=0&gt; &lt;step_tilt=1&gt;     $`--psi &lt;psi0`0&gt; &lt;psiF=0&gt; &lt;step_psi=1&gt;     $`--scale &lt;sc0`1&gt; &lt;scF=1&gt; &lt;step_sc=1&gt;     $`--grey_scale &lt;sc0`1&gt; &lt;scF=1&gt; &lt;step_sc=1&gt;     $`--grey_shift &lt;sh0`0&gt; &lt;shF=0&gt; &lt;step_sh=1&gt;     $`-z &lt;z0`0&gt; &lt;zF=0&gt; &lt;step_z=1&gt;     $`-y &lt;y0`0&gt; &lt;yF=0&gt; &lt;step_y=1&gt;     $`-x &lt;x0`0&gt; &lt;xF=0&gt; &lt;step_x=1&gt;     $``:            Show fitness values      $`--apply &lt;file`&gt;     $``:            Use the means within the mask      $``:            Covariance fitness criterion      $``:            LS fitness criterion      $``:            Use local optimizer instead of exhaustive search      $``:            Only shift

_Mask Options_    $`--mask &lt;mask_type`circular&gt;        where &lt;mask_type&gt; can be:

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
  *  2D or 3D sincs    if w > 0`> outside sinc    if w < 0 => inside sinc  -m &lt;blob_order`2&gt;  $`-a &lt;blob_alpha`10.4&gt;  $`--center &lt;x0`0&gt; &lt;y0=0&gt; &lt;z0=0&gt;


## Examples and notes

Typically you first look for a rough approximation of the alignment using exhaustive search. For instance, for a global rotational alignment use<pre>
xmipp_volume_align --i1 volume1.vol --i2 volume2.vol --rot 0 360 15 --tilt 0 180 15 --psi 0 360 15
</pre>Then, assume the best alignment is obtained for rot=45, tilt=60, psi=90 Now you perform a local search to refine the estimation and apply<pre>
xmipp_volume_align --i1 volume1.vol --i2 volume2.vol --rot 45 --tilt 60 --psi 90 --local --apply volume2aligned.vol
</pre>
## User's comments


