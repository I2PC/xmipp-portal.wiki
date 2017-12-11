

# xmipp_phantom_project (v3.0)


## Usage

This program is able to generate a set of projections from a volume. The projection is done using the information directly or from a file.

 __See also__ [[Tomo_project_v3]] [[Xray_project_v3]] [[Phantom_create_v3]]

 __Parameters__

$`--method &lt;method`real_space&gt;=: Projection method  where &lt;method&gt; can be:

* 
  * 
  * 
  * 



:

_Generating a set of projections_    $`--only_create_angles`: Do not create projections :

_Generating a single projection_    $`--xdim &lt;size`-1&gt;=: Size of the projection For geometric descriptions and voxel volumes this parameter is not necessary :
## Examples and notes

Generating a set of projections using fourier method<pre>xmipp_phantom_project -i volume.vol -o images.stk --method fourier 3 0.25 bspline --params uniformProjection_xmd.param
</pre>

Generating a set of projections using shears method<pre>xmipp_phantom_project -i volume.vol -o images.stk --method shears --params uniformProjection_xmd.param
</pre>

Generating a top view from Z<pre>xmipp_phantom_project -i volume.vol -o image.xmp --angles 0 0 0
</pre>

Generating a side view from Y<pre>xmipp_phantom_project -i volume.vol -o image.xmp --angles 90 90 0
</pre>

Generating a side view from X<pre>xmipp_phantom_project -i volume.vol -o image.xmp --angles 0 90 0
</pre>

In the following links you can find some examples of projection parameter files

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/3.1/tree/input/phantomProject.param">http://sourceforge.net/p/testxmipp/code/ci/3.1/tree/input/phantomProject.param</a>

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/3.1/tree/input/uniformProjection_xmd.param">http://sourceforge.net/p/testxmipp/code/ci/3.1/tree/input/uniformProjection_xmd.param</a>

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/3.1/tree/input/clusterProjection_xmd.param">http://sourceforge.net/p/testxmipp/code/ci/3.1/tree/input/clusterProjection_xmd.param</a>

Creating a 2D crystal In order to create a 2D crystal, you can pass --params as a projection file with a second block for crystal projection.:<pre>xmipp_phantom_project -i input/Crystal/cylinder_with_axis.descr --params input/Crystal/MRC_projection_xmd.param  -o out.stk
</pre>

In the following links you can find some examples of projection parameter files

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/3.1/tree/input/Crystal/cylinder_with_axis.descr">http://sourceforge.net/p/testxmipp/code/ci/3.1/tree/input/Crystal/cylinder_with_axis.descr</a>

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/3.1/tree/input/Crystal/angles.doc">http://sourceforge.net/p/testxmipp/code/ci/3.1/tree/input/Crystal/angles.doc</a>

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/3.1/tree/input/Crystal/MRC_projection_xmd.param">http://sourceforge.net/p/testxmipp/code/ci/3.1/tree/input/Crystal/MRC_projection_xmd.param</a>

Figures (a) and (b) show the achievable resolution for different methods of projection.

<pre><img src="/twiki/pub/Xmipp/Phantom_project_v3/Test_Resolution_Small.jpg"/>
</pre>

(a) The achievable resolution for different methods for a volume of size 64*64

<pre><img src="/twiki/pub/Xmipp/Phantom_project_v3/Test_Resolution_Big.jpg"/>
</pre>

(b) The achievable resolution for different methods for a volume of size 400*400

As it can be seen in these two figures, Fourier method with cubic B-Spline interpolation for both padding two and padding one provides the best resolution. However, there is a preference on padding one because of less memory and time complexity.
## User's comments




