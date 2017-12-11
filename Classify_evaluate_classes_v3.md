

# !xmipp_classify_evaluate_classes (v3.0)


## Usage

Evaluate the quality of a set of classes    The program associates to each class a number of quality measures:

FRC_05 is the digital frequency (<0.5) at which the Fourier Ring Correlation drops below 0.5     (to convert from a digital frequency to one measured in Angstrom invert the digital frequency and multiply by the sampling rate).

DPR_05 is the Differential Phase Residual at the frequency of FRC_05

 __Parameters__

$``:            Metadata with the classification (normally the output of[[CL2D]] or[[ML2D]])      $`-o &lt;outfile`&gt;
## Examples and notes

<pre>
xmipp_classify_evaluate_classes -i 2D/CL2D/run_001/results_level_00_classes.xmd
</pre>
## User's comments


