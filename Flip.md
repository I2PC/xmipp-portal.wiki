

## mirror
### Purpose

This utility allows you to flip images, volumes and selfiles with images and volumes. By flipping a mirror operation is meant.

You can supply several flips in the same command, and they will be performed as X,Y,Z (whichever are active, i.e., if you ask for a flip on Z and Y, then the program tries to flip on X, as it is not allowed it doesn't, then tries to flip on Y and it does, and finally it flips on Z).
### Usage


```

$ mirror -i ...


```

 __Parameters__

* ``__OR__`` Flip a single file.
* ``__OR__`` If no output file is given, then the input one is rewritten





* `` Flip a bunch of files
* ``__OR__`` If no output extension neither root are given, then the input ones are rewritten





* `` Flip a volume/image around X axis
* `` Flip a volume/image around Y axis
* `` Flip a volume/image around Z axis


### Examples and Notes

Flipping of a single image, overwriting input images


```

$ mirror -i g0ta00001.xmp -flipX


```

Flipping of a sel file, a new extension is given to output images, ie, if input images are of the like of`g0ta0001.xmp`, then the output ones will be`g0ta0001.flp`. Two flips are performed, and remind that first the volume is flipped on Y and then on Z.


```

$ mirror -i g0ta.sel -oext flp -flipZ -flipY


```

If you want specifically the reversed order for flipping (Z and Y) you must split the command in two


```

$ mirror -i g0ta.sel -oext flp -flipZ
$ mirror -i g0ta.sel -oext flp -flipY


```

--[[Main.AlfredoSolano]] - 17 Jan 2007
