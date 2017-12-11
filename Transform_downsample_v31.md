

# !xmipp_transform_downsample (v3.1)


## Usage

Downsample a micrograph. For volumes use xmipp_transform_geometry.    There are several downsampling methods. The most general and recommended is Fourier.    Fourier downsampling puts a window in Fourier space. This is the best downsampling that can be performed.    Altermatively, smoothing makes color dithering which is pretty good for visualization,    but it modifies the particle spectrum. Binning with a rectangle kernel modifies the    spectrum of the micrographs and is not recommended. You may see the effects of the different    downsampling schemes at [this article](http://biocomp.cnb.csic.es/~coss/Articulos/Sorzano2009d.pdf).

The downsampling factor (--step) is the factor by which the micrograph will be reduced.    For instance, a downsampling by 2 will reduce the image size to one half. Using Fourier and smooth    you may use non-integer downsampling factors, and the image size will be reduced by 1/factor

 __See also__ [[Transform_geometry_v3]]

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            Downsampling factor. factor=2 reduces the image size to one half.  Fourier and smooth support non-integer downsampling factors.  Rectangular binning must use integer factors.   $`--method &lt;mth`fourier&gt;  where &lt;mth&gt; can be:
  * 
  * 
  * 


## Examples and notes

<pre>
xmipp_transform_downsample -i micrograph.tif -o downsampledMicrograph.tif --step 2
</pre>
## User's comments


