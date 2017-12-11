




* Make sure the background values of your volume are (roughly) zero. Usually this will be the case, but you never know... You may use the operate program to add/subtract a constant value (e.g. 4.3) to your volume: <verbatim>

$ operate -i bad_background.vol -plus 4.3 -o good_background.vol    </verbatim>



* Make some projections in different directions of this volume. You may use the project program for this: <verbatim>

$ project -i project.param -o projections.sel    </verbatim>



* Make several, relatively clean averages of (some of) your experimental images. You may use any combination of classification/alignment programs for this. We prefer the [[MLalign2D]] program, which you may run as follows: (Note that for this purpose we do need full convergence, so that most probably 10 iterations will do) <verbatim>

$ ml_align2d -i experimental_images.sel -nref 10 -fast -iter 10 -o ML10ref    </verbatim>



* Compare the standard deviation values of the projections of your (zero-background) volume with the standard deviations of your experimental averages. You may use the following commands: <verbatim>

$ header_print ML10ref_it00010.sel -stats $ header_print projections.sel -stats    </verbatim>    Now, the aim is to get a single scale-factor for your volume. Some of your experimental averages will probably resemble certain projections of the volume. So find a single scale factor, such that the standard deviation of projections of the scaled volume will be roughly the same as the standard deviation of the corresponding experimental averages. You may then apply this scale factor (e.g. 0.001) to the volume as follows:


```

$ operate -i good_background.vol -mult 0.001 -o good_scale.vol
   

```

After low-pass filtering, this volume may be used as a starting reference volume for the [[MLrefine3D]] program.

-- [[Main.SjorsScheres]] - 29 Nov 2007
