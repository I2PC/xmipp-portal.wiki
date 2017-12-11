

## resolution_ssnr
### Purpose

This program allows you to evaluate the reconstruction quality using SSNR or its volumetric distribution VSSNR. You must produce a reconstruction with gaussian white noise with exactly the same angles and reconstruction parameters as the signal reconstruction. Our ART program can produce this noisy reconstruction. If you don't use ART as reconstruction algorithm, you will have to produce the noisy reconstruction by yourself (see our demo in order to learn how to do this). Finally, the VSSNR can be visualized using any volume viewer.
### Usage


```

$ resolution_ssnr ...


```

 _SSNR or VSSNR operation_



* ``__OR__`` Volume with the reconstruction of the experimental images of the macromolecule under study. Alternatively, a selfile with the theoretical projections of this volume in the same directions as the experimental projections and in the same order. This can be useful to compute the SSNR of crystal reconstructions
* ``__OR__``  Volume with the reconstruction of the white-noise images. his reconstruction must be performed with exactly the same parameters as the signal one. Alternatively, a selfile with the theoretical projections of this volume in the same directions as the noise projections and in the same order. This can be useful to compute the SSNR of crystal reconstructions
* `` Selfile with the images used for the signal reconstruction
* `` Selfile with the images used for the noise reconstruction
* `` If`generate_images` is given, then this is the root filename for the individual SSNR estimations. In this case, the output rootname is compulsory. If`generate_images` is not given, then this file contains the output of the SSNR estimation. If the output filename is not given, then the output filename is taken from the`-S` parameter by inserting =_SSNR= before the extension. If the`-S` extension is`.vol`, it is substituted by`.txt`. The columns of the output file are as follows:

```
 Column 1: Fourier pixel number Column 2: Corresponding frequency (1/Angstroms) Column 3: 10*log10(SSNR-1)  (SSNR=ISSNR/alpha) Column 4: ISSNR    (Input SSNR=Sexp/Nexp) Column 5: 10*log10(Sexp) Column 6: 10*log10(Nexp) Column 7: alpha       (alpha=Snoise/Nnoise) Column 8: 10*log10(Snoise) Column 9: 10*log10(Nnoise) 
```
 The two most interesting columns are #2 and #3. One is the frequency (x-axis) at which each of the SSNR values (y-values, in decibels) are obtained. The resolution may be defined as the frequency at which the SSNR falls below 0dB (`SNR`1)
* ` -ring [ring_width`4] = Size of the ring for the SSNR averaging. This width is measured in Fourier pixels
* ` -sampling_rate [Tm`1] = Sampling rate of the volumes (supposed to be the same) in Angstroms/pixel
* `` This option generates the individual estimations of the SSNR for each particle and builds an interpolation volume (VSSNR) that is compatible with the individual SSNRs. In fact, the VSSNR is stored as`10*log10(1+SSNR)`. Thus, after interpolating the threshold at SSNR=1 must be shown as the threshold of the output interpolated volume at 3.01 (`10*log10(1+1)`). The threshold at SSNR=4 must be shown as the threhold of the output interpolated volume at 6.99 (`10*log10(1+4)`). The 1D SSNR is also generated as a side-product
* `` You must supply this option if the VSSNR is generated



_Radial average of the VSSNR_



* `` This flag indicates that the radial average of the VSSNR is going to be computed
* `` Volume with the VSSNR
* ``Name of the output file. The columns of the output file are as follows:

```
 Column 1: Fourier pixel number Column 2: Corresponding frequency (1/Angstroms) Column 3: 10*log10(VSSNR_radial_avg-1) 
```

* ` -ring [ring_width`4] = Size of the ring for the SSNR averaging. This width is measured in Fourier pixels.
* ` -sampling_rate [Tm`1] = Sampling rate of the volumes (supposed to be the same) in Angstroms/pixel
* ` -min_power [th`1e-10] = Minimum power in Fourier space. If at any moment, the SSNR must divide by something smaller than this value, then the SSNR at that frequency is assumed to be 0. High values of this threshold result on speckled images. If this is thee case, lower this threshold (it must always be positive)


### Examples and notes



* Do not use any mask during the reconstruction since the resolution estimate is biased
* Before applying this measure make sure that the noise images and the background in the experimental images have zero average. It is also assumed that the projection of the reconstructed volumes matches the experimental or the noisy projections (i.e., check that both projections are within the same range
* The VSSNR is stored in the file as 10*log10(1+VSSNR). Thus, if you want a threshold of VSSNR=1, the threshold in the visualizer must be set to`10*log10(1+1)`3=
* If the reconstruction algorithm linearly scales the reconstructed volume so that the reprojected images do not match the gray values of the experimental images, use adjust_volume to correct for the linear transformation before computing the SSNR images



Compute the SSNR of a volume. Let's assume that you have a set of experimental images collected in some`experimental.sel` file

A. Evaluate the SSNR

1. Perform the reconstruction of the signal and noise


```

$ reconstruction_art -i experimental.sel -o reconstruction -l 0.05 -noisy_reconstruction
$ resolution_ssnr -S reconstruction.vol -selS reconstruction_signal_proj.sel -N reconstruction_noise.vol -selN reconstruction_noise_proj.sel \
-sampling_rate 3.27 -o SSNR1D.txt


```

2. Plot the SSNR in dB


```

$ gnuplot
$ gnuplot> set xrange [0:0.07]
$ gnuplot> set xlabel "Frequency (1/Angstroms)"
$ gnuplot> set ylabel "SSNR (dB)"
$ gnuplot> plot "SSNR1D.txt" using 2:3 notitle with line


```

3. Plot the SSNR in both, normal and dB units


```

$gnuplot
$ gnuplot> set xrange [0:0.07]
$ gnuplot> set xlabel "Frequency (1/Angstroms)"
$ gnuplot> set ylabel "SSNR (dB)"
$ gnuplot> set ytics 10
$ gnuplot> set yrange [-10:40]

$ gnuplot> set y2label "SSNR"
$ gnuplot> set y2range [0:5]
$ gnuplot> set ytics nomirror
$ gnuplot> set y2tics 1

$ gnuplot> plot "SSNR1D.txt" using 2:3 title "SSNR (dB)" with line, \
"SSNR1D.txt" using 2:(10**($3/10)) axes x1y2 title "SSNR" with line


```

B. Evaluate the VSSNR

1. Perform the reconstruction of the signal and noise


```

$ reconstruction_art -i experimental.sel -o reconstruction -l 0.05 -noisy_reconstruction
$ resolution_ssnr -S reconstruction.vol  -selS reconstruction_signal_proj.sel -N reconstruction_noise.vol \
-selN reconstruction_noise_proj.sel -sampling_rate 3.27 -generate_VSSNR -VSSNR VSSNR -o SSNR1D.txt
$ show -vol VSSNR.vol &


```

2. Plot the SSNR in dB


```

$ gnuplot
$ gnuplot> set xrange [0:0.07]
$ gnuplot> set xlabel "Frequency (1/Angstroms)"
$ gnuplot> set ylabel "SSNR (dB)"
$ gnuplot> plot "SSNR1D.txt" using 2:3 notitle with line


```

C. Compute the radial average of the VSSNR

1. First you have to compute the VSSNR as shown above


```

$ resolution_ssnr -radial_avg -VSSNR VSSNR.vol -o VSSNR_radial_avg.txt -sampling_rate 3.27


```

2. Plot the SSNR


```

$ gnuplot

$ gnuplot> set xrange [0:0.07]
$ gnuplot> set xlabel "Frequency (1/Angstroms)"
$ gnuplot> set ylabel "VSSNR radial average (dB)"
$ gnuplot> plot "VSSNR_radial_avg.txt" using 2:3 notitle with line



```

--[[Main.AlfredoSolano]] - 18 Jan 2007
