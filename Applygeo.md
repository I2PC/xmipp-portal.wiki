

## header_apply
### Purpose

This utility allows you to apply the geometric transformation stored in the 2D-image header, only images (or sel files containing images) are allowed as input.

Shift offsets and psi angle stored in the header are set to zero. rot angle is set to zero iif tilt angle is equal to zero.
### Usage


```

$ header_apply -i ...


```

 __Parameters__

* ``__OR__``
* ``__OR__`` If no output file is given, then the input one is rewritten





* ``
* ``__OR__`` If no output extension neither root are given, then the input ones are rewritten.
* `` Do not produce on screen information


### Examples and Notes

Applying the geometric transformation to  a single image, overwriting the input image


```

$ header_apply -i g0ta00001.xmp


```

Applying the geometric transformation to  a sel file, a new extension is given to output images, ie, if input images are named`g0ta????.xmp`, then the output ones will be`g0ta????.shf`.


```

$ header_apply -i g0ta.sel -oext shf


```

Applying the geometric transformation to  a sel file, a new seed number is given to output images, ie, if input images are named`g0ta????.xmp`, then the output ones will be`toca????.xmp`.


```

$ header_apply -i g0ta.sel -oroot xmp


```

--[[Main.AlfredoSolano]] - 17 Jan 2007
