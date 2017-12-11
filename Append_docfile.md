

## Append Docfile
### Purpose

This utility allows you to concatenate multiple docfiles.

 __Parameters__

* `` Two docfiles to append

Or:

* `` Selile containing multiple docfiles to append

Common:

* `` Output file
* `` Remove all comment lines that contain this string except for the first one. This may be useful to remove multiple instances of the Header


### Examples and notes


```

$ docfile_append -i1 first.doc -i2 second.doc -o cat.doc


```

Or with a selfile and removing multiple copies of the header:


```

$ docfile_append -sel mydocs.sel -o cat.doc -remove_multiple Headerinfo


```

--[[Main.AlfredoSolano]] - 16 Jan 2007
