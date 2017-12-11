

# !xmipp_resolution_ssnr (v3.1)


## Usage

Evaluate the reconstruction quality using SSNR or its volumetric distribution VSSNR.    You must produce a reconstruction with gaussian white noise with exactly the same angles and    reconstruction parameters as the signal reconstruction. Our ART program can produce this noisy    reconstruction. If you don't use ART as reconstruction algorithm, you will have to produce the    noisy reconstruction by yourself (see our demo in order to learn how to do this). Finally, the    VSSNR can be visualized using any volume viewer.

* Do not use any mask during the reconstruction since the resolution estimate is biased
* Before applying this measure make sure that the noise images and the background in the experimental images have zero average. It is also assumed that the projection of the reconstructed volumes matches the experimental or the noisy projections (i.e., check that both projections are within the same range
* If the reconstruction algorithm linearly scales the reconstructed volume so that the reprojected images do not match the gray values of the experimental images, use adjust_volume to correct for the linear transformation before computing the SSNR images



 __See also__ [[Resolution_fsc_v3]]

 __Parameters__

 _SSNR or VSSNR Estimation_    $`` ( requires --noise ):            Signal volume      $``:            Noise volume      $``:            Metadata file with the images used for the signal reconstruction      $``:            Metadata file with the images used for the noise reconstruction      $`-o &lt;SSNR_file`&gt; =:            Output file with the SSNR estimation  If the output filename is not given, then the input filename is taken  from the -S parameter by inserting_SSNR before the extension.      $``:            perform projections in Fourier space      $`--ring &lt;w`4&gt; --sampling_rate, -s &lt;Ts=1&gt;     $`--min_power &lt;th`1e-10&gt;     $`` ( requires --signal --noise --VSSNR ):            (Allowed global options: --ring, --sampling_rate, --min_power)       $`--sym &lt;sym`c1&gt;     $`--thr &lt;n`1&gt;     $``:            Volume with the Volumetric SSNR      $`--oroot &lt;root`&gt;

_Estimation by radial averaging of the VSSNR_    $`` ( requires --VSSNR ):            Do radial averaging estimation   (Allowed global options: --ring, --sampling_rate, --min_power, -o)
## Examples and notes

SSNR Resolution of a reconstructed volume:<pre>
xmipp_resolution_ssnr -S recFourierSignal.vol -N recFourierNoise.vol -selS projections.xmd  -selN noiseProjections.xmd
</pre>VSSNR Resolution of a reconstructed volume:<pre>
xmipp_resolution_ssnr -S recFourierSignal.vol -N recFourierNoise.vol -selS projections.xmd  -selN noiseProjections.xmd --gen_VSSNR --VSSNR volumeout.vol
</pre>
## User's comments


