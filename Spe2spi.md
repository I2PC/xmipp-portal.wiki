

## convert_spe2spi
### Purpose

This program allows you to convert from Spe files to spider images. Spe is the file format of the Princeton X-ray CCD camera.
### Usage


```

$ convert_spe2spi ...


```

 __Parameters__

Single image mode:



* `` Name of the input file to be converted (spe)
* `` Name of the converted output file (Xmipp format)



Multiple images mode:



* `` Name of the sel file for the case in which a set of images are going to be converted
* `` Extension for the converted files. By default xmp.



General parameters



* `` Use this option to reverse the endianness of the input.



__REMARK__: This program is designed for both single and selfiles. If you are converting single files the parameters`-i` and`-o` are  mandatory. For selfiles you must specify the parameters`-sel` and, optionally,`-oext` but not the ones for single file conversion
### Examples and notes

Here you have several examples of  commands for file conversion:

1) Convert a single file


```

$ convert_spe2spi -i micrograph.spe -o micrograph.xmp


```

2) Convert a bunch of files


```

$ selfile_create "*.spe" > input.sel
$ convert_spe2spi -i input.sel


```

--[[Main.CoSS]] - 30 Sep 2009
