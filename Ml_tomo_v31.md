

# !xmipp_ml_tomo (v3.1)


## Usage

Align and classify 3D images with missing data regions in Fourier space,

1. g. subtomograms or RCT reconstructions, by a 3D multi-reference refinement based on a maximum-likelihood (ML) target function. For several cases, this method has been shown to be able to both align and classify in a completely __reference-free__manner, by starting from random assignments of the orientations and classes. The mathematical details behind this approach are explained in detail in<pre>Scheres et al. (2009) Structure, 17, 1563-1572</pre>
1. Please cite this paper if this program is of use to you!*  There also exists a standardized python script [xmipp_protocol__mltomo.py](http://newxmipp.svn.sourceforge.net/viewvc/newxmipp/trunk/xmipp/applications/scripts/protocols/protocol__mltomo.py) for this program. Thereby, rather than executing the command line options explained below, the user can submit his jobs through a convenient GUI in the [[GettingStartedWithProtocols]], although we still recommend reading this page carefully in order to fully understand the options given in the protocol. Note that this protocol is available from the main xmipp_protocols setup window by pressing the _Additional protocols_ button.) See [http://xmipp.cnb.csic.es/twiki/bin/view/Xmipp/Ml_tomo_v3](http://xmipp.cnb.csic.es/twiki/bin/view/Xmipp/Ml_tomo_v3) for further documentation



 __Parameters__

$``:            Metadata file with input images (and angles)       $`--nref &lt;int`0&gt;     $ or`--ref &lt;file`&gt;     $`--oroot, -o &lt;rootname`mltomo&gt;     $`--sym &lt;symgroup`c1&gt;     $`--missing &lt;metadata`&gt;

_Angular sampling_    $`--ang &lt;float`10.&gt;     $`--ang_search &lt;float`-1.&gt;     $``:            Exhaustive psi searches when using -ang_search (only for c1 symmetry)      $`--limit_trans &lt;float`-1.&gt;     $`--tilt0 &lt;float`-91.&gt;     $`--tiltF &lt;float`91.&gt;     $`--psi_sampling &lt;float`-1.&gt;

_Regularization_    $`--reg0 &lt;float`0.&gt;     $`--regF &lt;float`0.&gt;     $`--reg_steps &lt;int`5&gt;

_Others_    $``:            Keep orientations from Metadata fixed, only translate and classify       $``:            Keep orientations and tran Metadata (otherwise start from random)      $``:            Keep orientations and classes from docfile, only output weighted averages       $``:            Apply random perturbations to angular sampling in each iteration      $`--dim &lt;int`-1&gt;     $`--maxres &lt;float`0.5&gt;     $`--thr &lt;int`1&gt;

_Additional options:_    $`--impute_iter &lt;int`1&gt;     $`--iter &lt;int`25&gt;     $`--istart &lt;int`1&gt;     $`--noise &lt;float`1.&gt;     $`--offset &lt;float`3.&gt;     $`--frac &lt;metadata`&gt;     $``:            restart a run with all parameters as in the logfile       $``:            Do not re-estimate the standard deviation in the pixel noise       $``:            Do not re-estimate the standard deviation in the origin offsets       $``:            Do not re-estimate the model fractions       $`--eps &lt;float`5e-5&gt;     $`--pixel_size &lt;float`1&gt;     $`--mask &lt;maskfile`&gt;     $``:            Use constrained cross-correlation and weighted averaging instead of ML       $``:            Use weighted averaging, rather than imputation       $`--noimp_threshold &lt;float`1.&gt;
## Examples and notes
### Input images file

The input metadata should contain the`image` column` and =missingRegionNumber`, indicating the subtomogran filename and the missing region number, respectively. It canalso contains columns with angles and shift information. The output will be a metadatawith the same format. Follow is an example: <pre>
 # XMIPP_STAR_1 *
 #
 data_
 loop_
_image
  _missingRegionNumber
  _angleRot
  _angleTilt
  _anglePsi
  _shiftX
  _shiftY
  _shiftZ
  _ref
  _logLikelihood
   32_000001.scl  0.00 0.000000 0.000  0.000  0.000000     0.000000  0    0.000000 1
   32_000002.scl  0.00 0.000000 0.000  0.000  0.000000     0.000000  0    0.000000 1
</pre>
### Input missing regions file

<pre>
 # XMIPP_STAR_1 *
 # Wedgeinfo
 data_
 loop_
_missingRegionNumber
  _missingRegionType
  _missingRegionThetaY0
  _missingRegionThetaYF
   1  wedge_y  -64  64
</pre>  The first column`missingRegionNumber` (starting at 1) is required for each type of missing region, this number should appears in the input images metadata   Here`missingRegionType` can be one of the following:

* `wedge_y` for a missing wedge where the tilt axis is along Y, colums`missingRegionThetaY0` and`missingRegionThetaYF` are used
* `wedge_x` for a missing wedge where the tilt axis is along X, colums`missingRegionThetaX0` and`missingRegionThetaXF` are used
* `pyramid` for a missing pyramid where the tilt axes are along Y and X, same columns as`wedge_y` and`wedge_x` are used
* `cone` for a missing cone (pointing along Z) column`missingRegionThetaY0` is used


## User's comments


