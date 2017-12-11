

## scale_pyramid
### Purpose

This utility allows you to build an optimal pyramid of images using the spline expand and reduce operations. Click [[Http://bigwww.epfl.ch/sage/pyramids/#ReferencesHere]] for references.
### Usage


```

$ scale_pyramid -i ... -expand ...


```

 __Parameters__

* ``__OR__`` For a single file
* ``__OR__`` If no output file is given, then the input one is rewritten





* `` For a bunch of files
* ``__OR__`` If no output extension neither root are given, then the input ones are rewritten
* `` Do not produce on screen information





* ``__OR__`` Expand or reduce the image by a factor of 2^levels
* ` -levels [l`1] = This parameter controls the number of times an image/volume is expanded reduced. For instance, if an image of 50x50 is expanded one level it will be expanded to 100x100. But if it is expanded, two levels it will be expanded to 200x200 (=50*4x50*4)


### Examples and notes

Creating a pyramid with two reductions and 1 expansion


```

$ scale_pyramid -i img.xmp         -o img_level_-1.xmp -expand
$ scale_pyramid -i img.xmp         -o img_level_1.xmp  -reduce
$ scale_pyramid -i img_level_1.xmp -o img_level_2.xmp  -reduce


```

<table>
  <tr>
    <td>
      expanded image (level -1)
    </td>
    <td>
      original image (level 0)
    </td>
    <td>
      reduced image (level 1)
    </td>
    <td>
      twice reduced image (level 2)
    </td>
  </tr>
  <tr>
    <td>
      /img_level_-1.gif
    </td>
    <td>
      /img.gif
    </td>
    <td>
      /img_level_1.gif
    </td>
    <td>
      /img_level_2.gif
    </td>
  </tr>
</table>


--[[Main.AlfredoSolano]] - 18 Jan 2007


