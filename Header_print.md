

## header_print
### Purpose

This utility shows some information stored in the Spider header of the selected image/volume or set of images/volumes (there can be both types in the same selfile).
### Usage


```

$ header_print [input] ...


```

 __Parameters__

* `` Input file, may be a selfile, or an individual image or volume
* `` Shows the field old rotational angle for images


### Examples and notes

Ask for information of a single image


```

$ header_print -i g0ta0001.xmp


```

Ask for information of a sel file:


```

$ header_print -i g0ta.sel


```

--[[Main.SjorsScheres]] - 24 Apr 2007
