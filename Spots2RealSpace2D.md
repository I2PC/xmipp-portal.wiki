

## Spots2RealSpace2D
### Purpose

This  program  converts APH files as produced by the MRC's program mmbox to real space images. It performs a DISCRETE but NOT FAST Fourier transform. In particular produce images as the program ART likes. There are a few options: you can invert the contrast, create several unit cells, decide the sampling in real space ...

From the data in the reference and APH input files`spots2realspace` calculates two triplets of Euler angles and ask the user which one is the correct. The selected one is stored in the header
### Usage


```

$ Spots2RealSpace2D ...


```

__Parameters__

* ``



__Parameter file__

* `` Input file name
* ` APH Ref file`dummy.aph = Reference file (the value of =a*= and =b*= will be used for computing the Euler angles)
* ` Output file`spi0001.xmp = Outfile name
* ` maxIQ`11 = Maximum IQ. if ==0= all IQ
* ` Output cells no`1 1 = Number of repetitions, number of times the unit cell is repeated`(X,Y)`
* ` Phase Shift`180.0  0.0 = Phase shift`(X,Y)` (degrees)
* ` Keep Contrast`1 = Reverse constrast
* ` Cell Size`129 129 = Number samples per unit cell in real space`(X,Y)`
* ` Scale Factor`1.0 = Scale Factor (from`origtilt`)


### Examples and notes



* The reference file is an APH. Only the first line is important. It should look like : <verbatim>

0000 16.0 0 0 16.0 1024 1024 2.5    </verbatim>    That is: a label, the two crystal vectors (in Fourier Space), the crystal dimensions and the sampling rate

--[[Main.AlfredoSolano]] - 30 Jan 2007
