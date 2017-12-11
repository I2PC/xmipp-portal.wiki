

## micrograph_scissor
### Purpose

This utility allows you to cut particles from a marked micrograph. However, you can do the same interactively directly from the micrograph_mark program.
### Usage


```

$ micrograph_scissor -i [input] -root [root filename] -Xdim [x dim]  ...


```

 __Parameters for single images__

* `` Input micrograph from which the particles will be cut. Although you give a "-orig" parameter this file is needed to make a conversion between the position given by the ".pos" file and the original image. The file [input_micrograph].sel is also generated with all particles
* `` If you supply this parameter, particles will be selected from this second micrograph. The window size is defined then in this micrograph, i.e., there is no scaling of the window size
* `` Root name for the cut particles
* `` A text file with two columns indicating the (X,Y) position inside the micrograph where the centre of the selected particles are
* `` Transform all coordinates according to this 3x3 transformation matrix. This file is produced by the[[Mark]] utility
* `` Angle from the Y axis to the tilt axis. It is used only for micrograph pairs and both (tilted and untilted) must be cut with its corresponding angle. Cut images are rotated so that the tilt axis is parallel to Y axis. This angle is produced by the[[Mark]] utility



__Parameters for image pairs__

* `` The file`[untilted_micrograph].sel` is also generated with all particles
* `` Root name for the cut particles
* `` The file`[tilted_micrograph].sel` is also generated with all particles
* `` Root name for the tilted cut particles



__Common parameters__

* `` X dimension for the output particles
* `` If not given, same as Xdim
* ` -start [N`1] = First number to be given to the output images
* `` Reverse endian of the input micrographs
* `` Invert contrast
* `` Compute optical density


### Examples and notes



* If the size of the original image is not a multiple of the downsampling factor, then you will experience problems when marking particles in the downsampled image and cutting from the original. The particles will be moved by [xstep]*([Xdim] mod [xstep]). See micrograph_window for a solution.
* For the image pairs, this program assumes that the particles have been selected by xmipp_mark. Thus, the following files are needed (if you have used xmipp_mark you don't need to care about them):
  * `[untilted_micrograph].Common.pos`
  * `[tilted_micrograph].Common.pos`
  * `[untilted_micrograph root].ang`



Cut a set of particles from a single image


```

$ micrograph_scissor -i bc4680.raw.down -pos particle_set.Common.pos -root g0ta -Xdim 64


```

Cut a set of particles from an image pair


```

$ micrograph_scissor -i untilted.raw -root g0ua -tilted tilted.raw -root_tilted g0ta -Xdim 64


```

--[[Main.AlfredoSolano]] - 16 Jan 2007
