

# !xmipp_xray_psf_create (v3.0)


## Usage

Create a volume with the 3D PSF of an X-ray microscope.    A param file can be passed or directly setting the microscope parameters.    The program generates a PSF volume file and its associated info file.

 __See also__ [[Xray_project_v3]]

 __Parameters__

$``:            XRay-Microscope parameters file.      $``:            Name for output files. It creates a PSF volume file and a PSF parameters file.      $`--lambda &lt;v`2.43&gt;     $`--out_width &lt;deltaR`40&gt;     $`--zones &lt;N`560&gt;     $`--mag &lt;Ms`2304&gt;     $`--sampling &lt;dxy`10&gt; &lt;dz=dxy&gt;     $`--zshift &lt;deltaZ`0&gt;     $`--size &lt;x&gt; &lt;y`x&gt; &lt;z=x&gt;     $`--type &lt;lens_type`ideal&gt;        where &lt;lens_type&gt; can be:

* 
  * 
  * 


## Examples and notes

The parameters are in a file<pre>
xmipp_xray_psf_create -i psf560.xmd -o psf560.vol
</pre>The parameters are given in the command line<pre>
xmipp_xray_psf_create -o psf900.vol -lambda 2.5 -zones 900
</pre> In the following link you can find an example of X-ray microscope parameters file:

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/3.0/tree/input/xray_psf.xmd">http://sourceforge.net/p/testxmipp/code/ci/3.0/tree/input/xray_psf.xmd</a>
## User's comments




