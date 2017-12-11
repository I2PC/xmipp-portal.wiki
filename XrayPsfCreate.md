

# !xmipp_xray_psf_create (v3.0)


## Usage

Create a volume with the 3D PSF of an X-ray microscope.

 __Parameters__

$``:            XRay-Microscope parameters file.     $``:            PSF Image file.     $`-lambda &lt;v`2.43&gt;     $`-out_width &lt;deltaR`40&gt;     $`-zones &lt;N`560&gt;     $`-mag &lt;Ms`2304&gt;     $`-sampling &lt;dxy`10&gt; &lt;dz=dxy&gt;     $`-zshift &lt;deltaZ`0&gt;     $`-size &lt;x&gt; &lt;y`x&gt; &lt;z=x&gt;

_Common options_    $`-v, --verbose &lt;verbose_level`1&gt;     $`-h, --help &lt;param`&gt;     $``:            Show a GUI to launch the program.     $``:            Show additional options.
## Examples

The parameters are in a file<pre>   xmipp_xray_psf_create -i psf560.xmd -o psf560.vol</pre><pre>   xmipp_xray_psf_create -o psf900.vol -lambda 2.5 -zones 900</pre>
## User's comments



--[[Main.CoSS]] - 27 Jan 2011
