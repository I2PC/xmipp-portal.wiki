

#  Crystal_idft


#### Purpose

This  program converts volumes from MRC format into Xmipp format. The input APH file (prepmklcf.log) is obtained by executing the MRC program`prepmklcf.com` ( the file`prepmklcf.log` contains the information needed to perform the 3D Fourier Transform). The output file (volume.spi) is a Xmipp volume.
#### Usage

*``

__Parameters__

* ``



__Parameter file__

* `` File from the MRC program prepmklcf.com
* `` volume in Xmipp format
* `` number of unit cell (1 by default) (x_direc,y_direc, z_direc)
* ` Phase Shift`0 0 0 = format x_shift, y_shift and z_shift
* ` Keep Contrast`1 = if contrast must be inverted set this to zero (default 1)
* ` Cell Size`64 64 64 = volume size in real space (format x_dim, y_dim,z_dym)
* ` Space Group`90 = Symmetry Group (75->P4, 90->P4212, 1->P1)

An example of the command line, along with examples of the input and output files are shown below:
#### Command line

crystal_idft -i
#### Notes

In the parameter file the following fields are normally adjust:  APH file, Output file, Phase Shift, Cell Size and Space Group. The following fields are normally set to constant values: Output cells no (1 1 1), Keep Contrast (1).

--[[Main.JavierRodriguez]] - 25 Sep 2007
