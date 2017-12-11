

## convert_tia2raw (Release 2.4)


### Purpose

This program allows you to convert Tecnai Imaging and Analysis images to their raw versions (i.e. without header). The use of selfiles is provided as well as single file conversion.
### Usage


```

$ convert_tia2raw ...


```

 __Parameters__

* `` Name of the input file to be converted (Tecnai Imaging and Analysis format)
* `` Name of the converted output file (Raw format). If no output file is declared, input file name with`.raw` extension is used
* `` Name of the sel file for the case in which a set of images are going to be converted
* `` Extension for the converted files
* `` Cut values above (below) dStddev standard deviation (default = 5)


### Examples

Here you have several examples of  commands for file conversion:

1) Convert a TIA image to raw format.


```

$ convert_tia2raw -i img.ser -o img.raw


```

Two files are written,`img.raw` and its info file`img.raw.inf`.

2) Here it is an example with sel file.  Given the sel file`images.sel` whose content is the following:


```

image1.ser  1
image2.ser  1
image3.ser  1


```

The command to type should be more or less like:


```

$ convert_tia2raw -sel images.sel -oext raw


```

Seven files are written,`images_raw.sel` whose content is:


```

image1.raw  1
image2.raw  1
image3.raw  1


```

the files`image1.raw` ,`image2.raw`,`image3.raw`, and their info files,`image1.raw.inf`,`image2.raw.inf` and`image3.raw.inf`.
## USER's COMMENTS



--[[Main.JoaquinOton]] - 18 Jan 2010
