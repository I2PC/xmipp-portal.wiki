

## mean_shift
### Purpose

This program filters noise present on an image or volume (is intended for big images, i.e. those used in tomography). It is based on the Mean Shift procedure.
### Usage


```

$ mean_shift ...


```

 __Parameters__

* ``__OR__`` Input image or volume to be filtered
* ``__OR__`` Where the result is written





* `` Maximum distance between neigbour pixels to be taken into account
* `` Maximum color distance between adjacent pixels to be taken into account
* ``  Number of threads to use. If not provided, one (sequential algorithm) is used
* `` If this flag is not set the algorithm will perform using Gaussian function which is much slower (but more precise)
* `` Number of iterations to be performed
* `` Save resulting filtered volume after each iteration. If not provided, just an output volume is created at the end of the process


### Examples and Notes

Slow (using Gaussian interpolation) execution with two threads. 10 pixels around the centered pixel will be used at a maximum color distance of 0.1 (suppose image values being between 0 and 1). Just one iteration is performed.


```

$ mean_shift -i g0ta00001.xmp -o g0ta00001_filtered.xmp -hs 10 -hr 0.1 -thr 2


```

Fast mode, with 10 threads, a distance color of 20 (for an image values between 0 and 255) and 10 pixels distance. Ten iters are performed and volumes are stored for each iteration.


```

$ fourier_transform -i g0ta00001.xmp -o g0ta00001_filtered.xmp -hs 10 -hr 20 -thr 10 -fast -iters 10 -save_iters


```

--[[Main.JoseRomanBilbaoCastro]] - 19 May 2010
