

# !xmipp_volume_find_symmetry (v3.1)


## Usage

Find a symmetry rotational axis.    The output is of the form<pre>Symmetry axis (rot,tilt)= 10 20 -->    0.33682   0.059391    0.93969</pre>    The angles represent the rot and tilt angles of the symmetry axis    see [the note on Euler angles](http://xmipp.cnb.csic.es/twiki/bin/view/Xmipp/Conventions#Euler_Angles)    convention in Xmipp). The rest of the numbers is the axis itself in X, Y, Z    coordinates. In this way, the symmetry axis is a line that passes through the    center of the volume and whose direction is this vector.    It is important that the volume is correctly centered.

 __See also__ [[Volume_center_v3]] [[Transform_geometry_v3]]

 __Parameters__

$``:            Volume to process      $`-o &lt;file`&gt;     $`--thr &lt;N`1&gt;     $``:            Symmetry mode         where &lt;mode&gt; can be:

* 
  * 
  * 



_Locate rotational axis_    $`--rot &lt;rot0`0&gt; &lt;rotF=355&gt; &lt;step=5&gt;     $`--tilt &lt;tilt0`0&gt; &lt;tiltF=90&gt; &lt;step=5&gt;     $``:            Perform a local search around this angle      $``:            Use cubic B-Splines for the interpolations

_Locate helical parameters_    $`-z &lt;z0`1&gt; &lt;zF=10&gt; &lt;zstep=0.5&gt;     $`--rotHelical &lt;rot0`0&gt; &lt;rotF=357&gt; &lt;step=3&gt;     $``:            Perform a local search around this angle and shift      $`--mask &lt;mask_type`circular&gt;        where &lt;mask_type&gt; can be:

* 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  *  $`--center &lt;x0`0&gt; &lt;y0=0&gt; &lt;z0=0&gt;


## Examples and notes

A typical application for a rotational symmetry axis is<pre>
xmipp_volume_center -i volume.vol
xmipp_volume_find_symmetry -i volume.vol --sym rot 3
</pre>Presume the symmetry axis is in rot=20, tilt=10. To align vertically the axis use<pre>
xmipp_transform_geometry -i volume.vol --rotate euler 20 10 0
</pre>For locating the helical parameters use<pre>
xmipp_volume_find_symmetry -i volume --sym helical -z 0 6 1 --mask circular -32 --thr 2 -o parameters.xmd
</pre>
## User's comments


