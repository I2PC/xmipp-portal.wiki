

# !xmipp_tomo_align_refinement (v3.0)


## Usage

Realign a tilt series    A tilt series is realigned with respect to a volume following a    single particles approach (the volume is reprojected and the alignment    parameters are reoptimized

 __Parameters__

$``:            Reference volume      $``:            Images to align      $``:            rootname for the output   rootname.doc contains a selfile with the   images realigned   rootname.stk contains the aligned and   adjusted images in case --adjustGray or   --generateAligned are given      $`--max_rot_change &lt;ang`2&gt;     $`--max_tilt_change &lt;ang`2&gt;     $`--max_psi_change &lt;ang`2&gt;     $`--max_shift_change &lt;r`10&gt;     $`--rot_step &lt;ang`0.25&gt;     $`--tilt_step &lt;ang`0.25&gt;     $`--psi_step &lt;ang`0.25&gt;     $`--shift_step &lt;r`2&gt;     $``:            Adjust also gray values      $``:            Generate aligned images
## User's comments


