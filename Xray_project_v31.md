

# !xmipp_xray_project (v3.1)


## Usage

Generate projections as in a X-ray microscope from a 3D Xmipp volume.

 __See also__ [[Xray_psf_create_v3]] [[Xray_import_v3]] [[Phantom_create_v3]]

 __Parameters__

$``:            Volume file to be projected.      $`` ( requires --params ):            Output rootname      $ or`` ( requires --angles ):            Output image

_Generating a set of projections_    $`` ( requires --oroot ):            File containing projection parameters   Check the manual for a description of the parameters

_Generating a single projection_    $`--angles &lt;tilt&gt; &lt;axisRot`90&gt; &lt;axisTilt=90&gt;

_Global projection options_    $``:            Print angles value for each projection.      $``:            Projections are not calculated, only the angles values.

_Xray options_    $``:            Sampling rate of the volume to be projected (nm).   If empty, same value as X-Y plane sampling from PSF.      $`--psf &lt;psf_param_file`&gt;     $`--focal_shift, -f &lt;delta_z`0.0&gt;     $`--threshold &lt;thr`0.0&gt;     $``:            Save also standard projections, adding _std suffix to filenames      $`--thr &lt;threads`1&gt;
## Examples and notes

Generating a set of projections using a projection parameter file and two threads:<pre>
xmipp_xray_project -i volume.vol --oroot images --params projParams.xmd -s 10 --psf psf_560.xmd --thr 2
</pre>Generating a single projection at 45 degrees around X axis:<pre>
xmipp_xray_project -i volume.vol -o image.spi --angles 45 0 90 -s 10 --psf psf_560.xmd
</pre>Generating a single projection at 45 degrees around Y axis with default PSF:<pre>
xmipp_xray_project -i volume.vol -o image.spi --angles 45 90 90 -s 10
</pre> In the following link you can find an example of projection parameter file:

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/tomoProjection.param?format=raw">http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/tomoProjection.param?format=raw</a>

In the following link you can find an example of X-ray microscope parameters file:

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/xray_psf.xmd?format=raw">http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/xray_psf.xmd?format=raw</a>
## User's comments


