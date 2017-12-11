

## Adapt for Spider
### Purpose

This program allows you to interface in an easier manner with Spider. It comprises several distinct operations.



*  __Rename__ Select those ACTIVE images in a Xmipp selfile and renumerate them using a different rootname and possibly a different extension

A copy of those images is created. There is no restriction on the input image names or the input file types



*  __Translate[[SelFile]]__ This command translates an Xmipp selfile to a Spider selfile. The translation performed is very simple. Any active image in the original selfile is translated as 1 and any inactive image in the original selfile is translated as 0





*  __Generate Count__ Generate a Document File which goes from 1 to`[countmax]`





* __Extract angles__ Extract angles of only the ACTIVE images. The output order can be chosen using the`-ang` option, by default is rot tilt ang



A comment line at the beginning of the output Document File tells you what is this file for.
### Usage


```

$ adapt_for_spider ...


```

__Parameters__

* ``
  * =
  * ``
  * ``
  * ` -oext [output ext`""] =
* ``
  * ``
  * ``
* ``
  * ``
  * ``
* ``
  * ``
  * ``
  * ` -order [ang1`"rot"] [ang2="tilt"] [ang3="psi"] =
  * `` By default, angles are taken from the image header. Use this option to take them from the metadata itself.



The angles either in the document file are numbered as`ang1`,`ang2` and`ang3`, and is the order parameter which gives sense to each angle, ie, if ang1 is`rot`, it means that`ang1` is the rotational angle, if ang2 is`psi` it means that`ang2` is the`psi` angle, and so on. The only possible angle descriptions are`rot`,`tilt` and`psi`
### Examples and notes

Let's suppose that we have the following selfile


```

g0ta00001.xmp 1
g0ta00002.xmp 1
g0ta00003.xmp -1
g0ta00004.xmp 1
g0ta00005.xmp -1
g0ta00006.xmp 1
g0ta00007.xmp 1
g0ta00008.xmp -1
g0ta00009.xmp 1


```

__Rename files__


```

$ adapt_for_spider rename -i g0t.sel -o g0t_renamed.sel -oroot g0ta_renamed


```

The output would be


```

Renaming g0ta00001.xmp as g0ta_renamed00001.xmp
Renaming g0ta00002.xmp as g0ta_renamed00002.xmp
Renaming g0ta00004.xmp as g0ta_renamed00003.xmp
Renaming g0ta00006.xmp as g0ta_renamed00004.xmp
Renaming g0ta00007.xmp as g0ta_renamed00005.xmp
Renaming g0ta00009.xmp as g0ta_renamed00006.xmp


```

And the content of the new sel file is


```

g0ta_renamed00001.xmp 1
g0ta_renamed00002.xmp 1
g0ta_renamed00003.xmp 1
g0ta_renamed00004.xmp 1
g0ta_renamed00005.xmp 1
g0ta_renamed00006.xmp 1


```

__Translate selfile__


```

$ adapt_for_spider translate_sel -i g0t.sel -o g0t_spider.xmp


```

The content of the new sel file is


```

; Translation for Spider of g0t.sel
  1 1     1.00000
  2 1     1.00000
  3 1     0.00000
  4 1     1.00000
  5 1     0.00000
  6 1     1.00000
  7 1     1.00000
  8 1     0.00000
  9 1     1.00000


```

__Generate Count__


```

$ adapt_for_spider generate_count -max 9 -o count_spider.xmp


```

The content of the new sel file is


```

; Count for Spider up to 9
   1 1     1.00000
   2 1     2.00000
   3 1     3.00000
   4 1     4.00000
   5 1     5.00000
   6 1     6.00000
   7 1     7.00000
   8 1     8.00000
   9 1     9.00000


```

__Extract angles__


```

$ adapt_for_spider extract_angles -i g0t.sel -o angles_docfile.xmp -order psi tilt rot


```

The content of the angle file is


```

; Angles for g0t.sel
;    Angle order: psi tilt rot
   1 3     2.82275    5.38772    9.40209
   2 3    -2.53268    8.11583    3.73733
   3 3    -7.39414    9.80746  103.27332
   4 3    -4.35174    6.01171  217.14607
   5 3     5.44656    4.71545  280.30759
   6 3    -1.03614   10.02285    8.42463


```

Notice that there are only 6 entries since there are only 6 ACTIVE images in the original selfile.

--[[Main.AlfredoSolano]] - 30 Jan 2007
