

# !xmipp_tomo_project (v3.1)


## Usage

Generate projections as if it were a single axis tomographic series.

 __See also__ [[Phantom_create_v3]] [[Phantom_project_v3]] [[Xray_project_v3]]

 __Parameters__

$``:            Volume file to be projected.      $`` ( requires --params ):            Output rootname      $ or`` ( requires --angles ):            Output image

_Generating a set of projections_    $`` ( requires --oroot ):            File containing projection parameters   Check the manual for a description of the parameters

_Generating a single projection_    $`--angles &lt;tilt&gt; &lt;axisRot`90&gt; &lt;axisTilt=90&gt;

_Global projection options_    $``:            Print angles value for each projection.      $``:            Projections are not calculated, only the angles values.
## Examples and notes

Generating a set of projections using a projection parameter:<pre>
xmipp_xray_project -i volume.vol --oroot images --params projParams.xmd
</pre>Generating a single projection at 45 degrees around X axis:<pre>
xmipp_xray_project -i volume.vol -o image.spi --angles 45 0 90
</pre>Generating a single projection at 45 degrees around Y axis:<pre>
xmipp_xray_project -i volume.vol -o image.spi --angles 45 90 90
</pre> In the following link you can find an example of projection parameter file:

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/tomoProjection.param?format=raw">http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/tomoProjection.param?format=raw</a>
## User's comments


