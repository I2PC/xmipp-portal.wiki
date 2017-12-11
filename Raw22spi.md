

## convert_raw22spi
### Purpose

This program allows you to convert from/to Xmipp volumes or images to/from their raw (i.e: without header) version s. The use of selfiles is provided as well as single file conversion. Byte and Float raw files are both supported.  However Byte raw files are used as default (add the`-f` flag to the command line in order to read/write Float raw files).
### Usage


```

$ convert_raw22spi ...


```

__Parameters__

* `` Name of the input file to be converted (raw or Xmipp format)
* `` Name of the converted output file (raw or Xmipp format)
* `` If the output is a raw image, use this option to generate the corresponding`.inf` file automatically
* `` Name of the sel file for the case in which a set of images are going to be converted
* `` Extension for the converted files
* `` Each of the values of the raw file is assumed to be of Byte type. Use this option in case the values are of Float type
* `` Use this option to generate 8-bit raw files from Spider images
* `` Use this option in case the values are of unsigned short type (16-bits)
* `` In Xmipp->Raw conversions, the output usually has the same endianness as the input. Use this option to specifically reverse the endianness of the output. In Raw->Xmipp conversions, use this flag to produce an output file with the endianness opposite to the one of the machine the program is running
* `` Dimensions (along`Z`,`Y`,`X` axis) for the raw file. Only needed if the raw file is the input one. For input raw 2D images the parameter`Zdim` must be set to 1
* `` If this flag is provided for micrograph --> Spider conversions, then the`-s` flag is not needed since the micrograph dimensions are taken from the corresponding`.inf` file
* ` -header_size [h`0]= From version 1.2, this parameter allows to read raw images with a header.



__REMARK__: This program is designed for both single and selfiles. If you are converting single files the parameters`-i` and`-o` are  mandatory. For selfiles you must specify the parameters`-sel` and`-oext` but not the ones for single file conversion
### Examples and notes

Here you have several examples of  commands for file conversion:

1) Convert a Xmipp volume to Byte raw format.


```

$ convert_raw22spi -i vol.spi -o vol.raw


```

2) Convert a Xmipp image to Byte raw format.


```

$ convert_raw22spi -i img.spi -o img.raw


```

3) Convert a Xmipp volume to Float raw format.


```

$ convert_raw22spi -i vol.spi -o vol.raw -f


```

4) Convert a Raw Float volume to Xmipp format.


```

$ convert_raw22spi -i vol.raw -o vol.spi -f -s 50 50 50


```

5) Convert a Raw Float image to Xmipp format.


```

$ convert_raw22spi -i img.raw -o img.spi -f -s 1 50 50


```

6) Here it is an example with sel file.  Given the sel file`images.sel` whose content is the following:


```

image1.raw   1
image2.raw  -1
image3.raw  1


```

where the images are in float raw format.

The command to type should be more or less like:


```

$ convert_raw22spi -sel imges.sel -oext spi -f -s 1 50 50


```

Four files are written,`out_images.sel` whose content is:


```

image1.spi   1
image2.spi  -1
image3.spi   1


```

and the files`image1.spi` ,`image2.spi`,`image3.spi`.

7) This program may be used to convert from Xmipp images to any other type. For doing this, you first convert it to 8-bit raw images and then use Imagemagick to translate it into any other format. Some problems have been found using 16-bits images within Imagemagick, and 32-bits images are not considered at all.

An example to convert a bunch of files to jpeg is for instance


```

foreach i (g0ta*.xmp)
   set fn=`basename $i xmp`
   convert_raw22spi -i $i -o inter.raw
   convert -size 64x64 -depth 8 gray:inter.raw jpeg:$fn".jpg"
end
rm inter.raw


```

--[[Main.AlfredoSolano]] - 31 Jan 2007
