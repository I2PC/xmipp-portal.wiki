

# !xmipp_phantom_project (v3.1)


## Usage

This program is able to generate a set of projections from a volume.    The projection is done using the information directly or from a file.

 __See also__ [[Tomo_project_v3]] [[Xray_project_v3]] [[Phantom_create_v3]]

 __Parameters__

$``:            Voxel volume, PDB or description file      $``:            Output stack or image      $`--sampling_rate &lt;Ts`1&gt;     $`--method &lt;method`real_space&gt;        where &lt;method&gt; can be:

* 
  * 
  * 
  * 



_Generating a set of projections_    $``:            File containing projection parameters   Check the manual for a description of the parameters      $``:            It is used for computing the assymetric unit      $``:            Do not create projections

_Generating a single projection_    $``:            Angles for a single projection      $`--xdim &lt;size`-1&gt;
## Examples and notes

Generating a set of projections using fourier method<pre>
xmipp_phantom_project -i volume.vol -o images.stk --method fourier 3 0.25 bspline --params uniformProjection_xmd.param
</pre>Generating a set of projections using shears method<pre>
xmipp_phantom_project -i volume.vol -o images.stk --method shears --params uniformProjection_xmd.param
</pre>Generating a top view from Z<pre>
xmipp_phantom_project -i volume.vol -o image.xmp --angles 0 0 0
</pre>Generating a side view from Y<pre>
xmipp_phantom_project -i volume.vol -o image.xmp --angles 90 90 0
</pre>Generating a side view from X<pre>
xmipp_phantom_project -i volume.vol -o image.xmp --angles 0 90 0
</pre> In the following links you can find some examples of projection parameter files

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/phantomProject.param?format=raw">http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/phantomProject.param?format=raw</a>

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/uniformProjection_xmd.param?format=raw">http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/uniformProjection_xmd.param?format=raw</a>

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/clusterProjection_xmd.param?format=raw">http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/clusterProjection_xmd.param?format=raw</a>

Creating a 2D crystal In order to create a 2D crystal, you can pass --params as a projection file with a second block for crystal projection.:<pre>
xmipp_phantom_project   -i cylinder_with_axis.descr --oroot MRCproj --params[[MRCCrystalProj]]_xmd.param
</pre> In the following links you can find some examples of projection parameter files

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/Crystal/MRCCrystalProj_xmd.param?format=raw">http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/Crystal/MRCCrystalProj_xmd.param?format=raw</a>

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/Crystal/cylinder_with_axis.descr?format=raw">http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/Crystal/cylinder_with_axis.descr?format=raw</a>

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/Crystal/MRC_crystal_projection_xmd.param?format=raw">http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/Crystal/MRC_crystal_projection_xmd.param?format=raw</a>

Figures (a) and (b) show the achievable resolution for different methods of projection.

<pre>
<img src="images/Phantom_project_v31/Test_Resolution_Small.jpg"/>
</pre>

(a) The achievable resolution for different methods for a volume of size 64*64

<pre>
<img src="images/Phantom_project_v31/Test_Resolution_Big.jpg"/>
</pre>

(b) The achievable resolution for different methods for a volume of size 400*400

As it can be seen in these two figures, Fourier method with cubic B-Spline interpolation for both padding two and padding one provides the best resolution. However, there is a preference on padding one because of less memory and time complexity.
## User's comments




