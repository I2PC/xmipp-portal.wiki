

# !xmipp_xray_import (v3.1)


## Usage

Preprocess X-ray micrograph to be used in tomographic reconstruction software

This program converts a single-axis tilt series coming from X-ray    microscopy into a stack. Several corrections are applied    during this conversion including correction by the beam current,    the exposure time, and the slitwidth. The flatfield and a possible    darkfield are also corrected. The exact formula applied is

<pre>                       (I-darkfield)/(expTime*beamCurrent*slitWidth)</pre><pre>Inormalized =  -----------------------------------------------------------</pre><pre>                 Avg{(Iflatfield-darkfield)/(expTime*beamCurrent*slitWidth)}</pre>

Because the intrinsic self-attenuation, X-ray projections are not optimal to be used    with EM 3D reconstruction algorithm. To fix that, use --log flag:

log = log10(Inormalized)

In addition to log correction, to apply a contrast inversion, which allows 3DEM    reconstruction algorithms returning volume coefficients close to the real expected    absorption values, use --correct flag:

Icorrected = -log10(Inormalized)

If darkfield/flatfield are not available, then they are not used for the correction.

Specific flags to import tomo series from Mistral microscope (Alba synchrotron) and    U41-TXM (Bessy).

In the general case, the flatfields and the the tilt series may be in any directory.     If the darkfield are available, they must be within the flatfield and the tilt    series under a directory named darkfields (in small letters). For each    SPE file there must be a positions file. For instance, the file myfile.spe    must have in the same directory the file myfile-positions.txt. The    exposure time, the beam current and the slit width are taken from this file.

The exposure time is the parameter xm:ccd:exp_time, the beam current    is sr:current, and the slit width is xm:mono:slitwidth. The tilt angle    xm:sample:rx.

 __Parameters__

$``:            Directory with tomograms, position files and, optionally,     darkfields (in a directory called darkfields)      $`--flat &lt;ff_rootname`&gt;     $``:             Rootname for output files. If empty, input filename is taken.   The following files are created:   rootname.mrc: MRC stack with tilt series fully corrected as described above   rootname_darkfield.xmp: darkfield for the tilt series   rootname_flatfields_darkfield.xmp: darkfield of the flatfields   rootname_flatfields_avg.xmp: average flatfield corrected by its darkfield   rootname.xmd: selfile with the images in the stack   rootname.tlt: list of angles      $`--crop &lt;size`0&gt;     $`--thr &lt;N`1&gt;

_Specific microscopes_    $``:            Directory with raw SPE images and position files acquired in    Bessy X-ray microscope:   t_ini and t_end denotes the range of the tomogram images, and   f_ini and f_end denotes the range of the flatfield images stored in the same directory      $``:            hdf5 Nexus file acquired in Mistral microscope at Alba, which contains all data

_Filters_    $`--bad_pixels &lt;type`factor&gt;        where &lt;type&gt; can be:

* 
  * 
  * 
  *  $``:            Apply log to pixel values   $``:            Correct for the self-attenuation of X-ray projections applying    log and multiplying by -1


## Examples and notes

Standard call for spe files classified in folders is:<pre>
xmipp_xray_import --data 10s --flat flatfields --oroot[[ProcessedData]]/img --crop 7
</pre>Importing data from Alba synchrotron:<pre>
xmipp_xray_import --mistral tomogram.hdf5 --oroot imported_tomogram
</pre>Correcting for self-áttenuation and cropping:<pre>
xmipp_xray_import --mistral tomogram.hdf5 --oroot imported_tomogram --correct --crop 10
</pre>
## User's comments


