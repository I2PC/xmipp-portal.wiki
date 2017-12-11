

## MakeSpectra
### Purpose

This program generates a Fourier-Bessel decomposition of each image listed in a =*.sel=. Then creates a report ASCII file for each image, with the armonic energy percentage as a function of the radius, with extension`.SPT`.

It can be used to calculate the rotational power spectra of a set of images that can be later use for classification purposes.

For more details, take a look at the following paper:


```

Harmonic analysis of electron microscopy images with rotational symmetry.
Crowther, R.A., and Amos, L.A.
J. Mol. Biol (1971)., 60, 123-130.


```
### Usage


```

$ makespectra -sel [selfile in] -out [file out] -x0 [X center] -y0 [Y center] -r1 [lower radius] -r2 [higher radius] ...


```

__Parameters__

* `` The input selection file name
* `` The output file name
* `` Do not produce on screen information
* `` The X coordinate of the center of symmetry of the image
* `` The Y coordinate of the center of symmetry of the image
* `` Indicates the lower integration radius
* `` Indicates the higher integration radius
* `` Indicates the integration increment. 1 by default
* `` Indicates the lowest harmonic to be extracted
* `` Indicates the highest harmonic to be extracted



This program has not yet been ported to the[[NewXmipp]] style. Therefore this program does NOT read the alignment parameters as stored in the headers of the images. If you have aligned your particles prior to using this program, use the applygeo program to actually perform the rotation and translation as stored in the header of the images!
### Examples and notes


```

xmipp_makespectra -sel all.sel -out all.sim -x0 24.750 -y0 24.750 -r1 5 -r2 18


```

In this example, the rotational power spectra of the images contained in the`all.sel` file will be calculated and saved in the`all.sim` file. The center of symmetry to be used was calculated for the average image by using the xmipp_findcenter program. This center of symmetry is set by using`-x0` and`-y0` paramters. Integration radii (zone of interest for the symmetry) is set to 5 and 18 by using`-r1` and`-r2` parameters. Integration increment is set to 1 by default.

In this example, the lowest and highest harmonics to be extracted are set to 1 and 15 by default. The program will produce the following output file:


```

15 2558
12.75 11.58 15.38 14.29 4.99 7.79 6.68 2.30 6.36 3.09 4.54 5.78 1.68 2.21 0.60 g0uA0000.tra
13.85 5.63 14.56 10.96 10.44 7.70 5.58 6.57 3.46 4.00 4.48 1.48 5.11 3.63 2.56 g0uA0001.tra
9.11 12.41 10.34 10.11 8.93 7.98 7.71 5.70 2.98 2.48 9.61 2.87 6.50 2.64 0.62 g0uA0002.tra
3.60 13.13 13.53 10.02 8.98 16.11 5.11 4.23 11.27 5.98 2.49 2.71 0.72 1.68 0.44 g0uA0003.tra
18.81 9.75 8.71 9.19 9.17 7.72 7.54 3.63 3.10 5.28 3.09 4.77 1.39 5.88 1.96 g0uA0004.tra
12.58 4.26 8.47 14.67 16.09 21.52 3.93 5.28 2.15 4.97 1.56 1.50 0.82 1.11 1.09 g0uA0005.tra
16.64 22.52 9.24 14.48 6.58 3.28 7.72 5.97 4.71 1.64 2.00 1.96 0.60 1.60 1.06 g0uA0006.tra
6.39 12.88 11.02 14.73 14.19 7.99 4.14 9.97 5.38 2.51 2.66 2.31 2.87 2.39 0.56 g0uA0007.tra
22.56 10.24 6.74 8.39 8.62 8.66 6.98 8.45 6.91 1.94 2.40 5.43 0.49 1.72 0.47 g0uA0008.tra
14.98 7.12 15.61 6.52 7.48 12.08 5.17 4.29 7.49 4.57 2.94 4.68 1.62 2.19 3.27 g0uA0009.tra
..........


```

The first line indicates the dimension of the vectors (in this case 15 because we have 15 harmonics) and the number of vectors (in this case 2558 because we have that number of images). The format of this output file is fully compatible with all classification purposes ncluded in Xmipp package and can also be visualized by using the xmipp_showspectra program.


```

$ xmipp_makespectra -sel all.sel -out all.sim -x0 24.750 -y0 24.750 -r1 5 -r2 18 -low 1 -high 9


```

This example is identical to the one described above except that only the first 9 harmonics will be extracted.

--[[Main.AlfredoSolano]] - 18 Jan 2007
