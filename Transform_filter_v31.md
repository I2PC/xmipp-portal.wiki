

# !xmipp_transform_filter (v3.1)


## Usage

Apply different type of filters to images or volumes.

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.



_Fourier_    $``:            Filter in Fourier space         where &lt;filter_type&gt; can be:

* 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  *  $`` ( requires --fourier ):            If provided pass frequencies are taken in Ang    $`--save &lt;filename`&gt;



_Wavelet_    $`--wavelet, -w &lt;DWT_type`DAUB12&gt; &lt;mode=remove_scale&gt;        where &lt;DWT_type&gt; can be:

* 
  * 
  * 
  *  where &lt;mode&gt; can be:
  * 
  * 
  * 
  * 
  *  $`--scale &lt;s`0&gt;  $`--output_scale &lt;s`0&gt;  $`--th &lt;th`50&gt;  $`-R &lt;r`-1&gt;  $``:            Select if the noise is white. Used by Bayesian filter.



_Bad pixels_    $``:            Applied filters on bad pixels of the image.         where &lt;type&gt; can be:

* 
  * 
  * 
  * 



_Anisotropic diffusion_    $``:            Use anisotropic diffusion filter.      $`--shah_iter &lt;outer`10&gt; &lt;inner=1&gt; &lt;refinement=1&gt;     $`--shah_weight &lt;w0`0&gt; &lt;w1=50&gt; &lt;w2=50&gt; &lt;w3=0.02&gt; = ( requires --diffusion ):           Diffusion weights    w0` data matching     w1 = 1st derivative smooth     w2 = edge strength     w3 = edge smoothness` ( requires --diffusion ):            Produce the edge image of the diffusion

_Mean shift_    $`--mean_shift, -t &lt;hr&gt; &lt;hs&gt; &lt;iter`1&gt;     $`--thr &lt;n`1&gt;     $``:            Use faster processing (avoid gaussian calculations)      $``:            Save result image/volume for each iteration

_Background removal_    $`--background, -g &lt;type`plane&gt;        where &lt;type&gt; can be:

* 
  * 
  * 



_Median_    $``:            Use median filter.

_Basis filter_    $`--basis &lt;file&gt; &lt;N`-1&gt;

_Log filter (for scanners) uses equation fa-fb*log(x+fc)_    $``:               $``:               $``:               $``:
## Examples and notes

Filter a volume using a mask`volumeMask.vol`to remove bad pixels:<pre>
xmipp_transform_filter -i volume.vol -o volumeFiltered1.vol --bad_pixels mask volumeMask.vol
</pre>Remove extreme pixels:<pre>
xmipp_transform_filter -i volume.vol  -o volumeFiltered2.vol --bad_pixels outliers 0.5
</pre>Apply a Fourier filter on a volume:<pre>
xmipp_transform_filter -i volume.vol -o volumeFiltered.vol --fourier low_pass 0.05
xmipp_transform_filter  -i volume.vol -o volumeFiltered.vol -f band_pass 0.1 0.3
xmipp_transform_filter  -i image.ser  -o imageFiltered.xmp --background plane
xmipp_transform_filter  -i smallStack.stk -o smallFiltered.stk -w DAUB12 difussion
</pre>Filter a volume using a wedge mask rotated 10 degress<pre>
xmipp_transform_filter  --fourier wedge  -60 60 0 0 10 -i ico.spi -o kk0.spi --verbose
</pre>Save filtering mask (do not filter)<pre>
xmipp_transform_filter  --fourier wedge  -60 60 0 0 10 -i ico.spi -o kk0.spi --verbose --save mask.spi
</pre>Preprocess image optained in the nikon coolscan<pre>
xmipp_transform_filter  --log  -i ico.spi -o kk0.spi --fa 4.431 --fb 0.4018 --fc 336.6
</pre>
## User's comments


