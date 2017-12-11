

# !xmipp_image_rotational_spectra (v3.0)


## Usage

Computes the rotational spectrum of a set of images.    This program generates a Fourier-Bessel decomposition of each image listed     in an image collection. For each one, it creates a vector with the armonic     energy percentage as a function of the radius.

The rotational spectrum is computed around the point (x0,y0), by default the center of the image.    The length of the rotational spectrum is defined by the lowest and highest harmonic.    Each harmonic is calculated by the integration of the image over a ring defined by r1 and r2.

The rotational spectrum was defined in Crowther, R.A., and Amos, L.A.     Harmonic analysis of electron microscopy images with rotational symmetry.

1. Mol. Biol.: 60, 123-130 (1971).



 __See also__ [[Classify_kerdensom_v3]] [[Image_vectorize_v3]]

 __Parameters__

$``:            Input image, selfile or stack      $``:            Output vector metadata      $`--r1 &lt;lowRadius`15&gt;     $`--r2 &lt;highRadius`80&gt;     $`--x0 &lt;xcenter`-1&gt;     $`--y0 &lt;ycenter`-1&gt;     $`--low &lt;lowerHarmonic`1&gt;     $`--high &lt;higherHarmonic`15&gt;
## Examples and notes

<pre>
xmipp_image_rotational_spectra -i images.stk -o spectra.xmd
</pre>
## User's comments


