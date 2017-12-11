

## selfile_split
### Purpose

This program allows you to randomly split a selfile in any number of equally sized output selfiles.  Only active entries in the input file will be written to the output files.
### Usage


```

$ selfile_split ...


```

 __Parameters__

* `` Input selfile to be split in parts
* ` -n [int`2] = Number of selfiles in which to split the input one
* ` -o [rootname`inputroot] = Output rootname. Output selfiles will be called`rootname_[n].sel`
* `` Do not randomize the output selfiles but produce contiguous chunks


### Examples and notes

A common use of this program may be to randomly divide a data set in 2 equal parts in order to subsequently calculate the resolution of the two corresponding reconstructions or average images (using resolution). In that case, the syntax would simply be:


```

$ selfile_split -i filename.sel


```

And the program would output 2 equally big selfiles called`filename_1.sel` and`filename_2.sel`, together containing all active images in the input selfile.

--[[Main.AlfredoSolano]] - 16 Jan 2007
