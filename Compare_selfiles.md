

## Compare selfiles
### Purpose

This utility allows you to compare two selfiles. It returns the images that are in selfile1 and not in selfile 2, viceversa, and the images in common. Discarded images are not considered in this comparison.
### Usage


```

$ compare_selfiles -i1 [selfile 1] -i2 [selfile 2] -o [selfile out]


```

 __Parameters__

* ``
* ``
* `` Output file


### Examples and notes

Given SELFILE1.SEL


```

img1 1
img2 1
img3 1


```

and SELFILE2.SEL


```

img3 1
img4 1
img5 -1


```

Then:


```

$ compare_selfiles -i1 selfile1.sel -i2 selfile2.sel


```

returns:


```

# Statistics of comparison
# -------------------------------------------------------------
# File 1: selfile1.sel(VALID:      3 DISCARDED:      0)
# File 2: selfile2.sel(VALID:      2 DISCARDED:      1)

# Matching Files:      1
# Only in file 1:      2
# Only in file 2:      1
# -------------------------------------------------------------

# Files in both .sel files
img3 1

# Files only in the first file
img1 1
img2 1

# Files only in the second file
img4 1


```

--[[Main.AlfredoSolano]] - 16 Jan 2007
