

# !xmipp_tomo_align_tilt_series (v3.1)


## Usage

Align a single-axis tilt series without any marker.

 __See also__ [[Tomo_align_dual_tilt_series_v3]]

 __Parameters__

 _General Options_    $``:            Input images   The selfile must contain the list of micrographs   and its tilt angles      $`--iorig &lt;metadatafile`&gt;     $`--oroot &lt;fn_out`&gt;     $`--thr &lt;num`1&gt;     $`--lastStep &lt;step`-1&gt;

_Step 0 (Affine alignment) Options_    $`--maxShiftPercentage &lt;p`0.2&gt;     $`--thresholdAffine &lt;th`0.85&gt;     $``:            Look globally for affine transformations      $``:            Apply some filters before affine alignment      $`--maxIterDE &lt;n`30&gt;     $``:            Show affine transformations as PPP*      $`--identifyOutliers &lt;z`5&gt;     $``:            Do not identify outliers      $`--pyramid &lt;level`1&gt;

_Step 1 (Landmark chain) Options_    $`--seqLength &lt;n`5&gt;     $`--localSize &lt;size`0.04&gt;     $`--useCriticalPoints &lt;n`0&gt;     $`--threshold &lt;th`-1&gt;     $`--blindSeqLength &lt;n`-1&gt;     $`--maxStep &lt;step`4&gt;     $`--gridSamples &lt;n`40&gt;     $``:            Set this flag if the tilt series is of a capillar

_Step 2 (Determination of alignment parameters) Options_    $`--psiMax &lt;psi`-1&gt;     $`--deltaRot &lt;rot`5&gt;     $``:            Optimize tilt angle

_Step 3 (Produce aligned images) Options_    $``:            Don't normalize the output images
## Examples and notes

Typical run<pre>
xmipp_tomo_align_tilt_series -i tiltseries.sel --thr 8
</pre>If there are image with large shifts<pre>
xmipp_tomo_align_tilt_series -i tiltseries.sel --thr 8 --globalAffine
</pre>If there are clear landmarks that can be tracked<pre>
xmipp_tomo_align_tilt_series -i tiltseries.sel --thr 8 --criticalPoints
</pre>
## User's comments


