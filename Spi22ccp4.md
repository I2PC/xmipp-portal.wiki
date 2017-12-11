
<h1 align="center">convert_spi22ccp4</h1>


## Purpose

This program converts XMIPP files from/to CCP4 map format (works with both 2D and 3D data). You can also import MRC tilt series into Xmipp using this command.

The following fields are filled when converting from XMIPP to CCP4

<ul> <li> map dimensions (<tt>nc</tt>, <tt>nr</tt> and <tt>ns</tt>)</li> <li> data type (<tt>mode</tt>) </li> <li> index starting values (<tt>ncstart</tt>, <tt>nystart</tt>,<tt>nsstart</tt>)</li> <li> unit cell size (<tt>x_length</tt>, <tt>y_length</tt>,<tt>z_length</tt>). By default <tt>x_length=nc</tt>, <tt>y_length=nr</tt>, <tt>z_length=ns</tt> </li> <li> the correspondence between the x, y and z axes and the fastest, medium and slowest varying dimensions (<tt>mapc</tt>, <tt>mapr</tt> and <tt>maps</tt>). We, follow the EM  standard, that is, the 3D data must be stored with the x axis (columns) fastest  changing, followed by the y axis (rows) and the z-axis (sections)  slowest changing.</li> <li> In order to help programs that work with many formats the <tt>map</tt> and <tt>machst</tt> fields in the header should also be filled.<ul><li> <tt>map</tt> field should contain the string "MAP" and is a "magic"    word that identifies CCP4 MAP files<li><tt>machst</tt> field describes the way the computer            architecture stores the data (machine endianess)</li></ul>

</il> </ul>
## Usage

<pre>
$ convert_spi22ccp4 -i file_in -o file_out  [-reverse_endian] 
    *    input CCP4/Xmipp file (2D or 3D)
    *   output Xmipp/CCP4 file. In the case of importing a MRC tilt series, this parameter should be a rootname
    * : The format of this file should be the corresponding tilt angle for each image in the series given in -i, with one angle in each line.
    *      by default, output has the same endiannes as input
                                   use this option to change endianness
    *  Cell Dimensions (Angstroms) for x-axis. By default x_length=xdim_image
    *  Cell Dimensions (Angstroms) for y-axis. By default y_length=x_length
    *  Cell Dimensions (Angstroms) for z-axis. By default z_length=1
</pre>
## Examples and notes

In order to convert a xmipp image called img.spi to a ccp4 image type

<pre>
convert_spi22ccp4 -i img.spi -o img.map
</pre>

In order to convert a xmipp image called proj00012.spi to a ccp4 image called proj00012.mrc with unit cell dimensions 27x52x2 (in angstroms) type

<pre>
convert_spi22ccp4  -i proj00012.spi -o proj00012.mrc -x_length 27 -y_length 52 -z_length 2
</pre>

Converting a MRC tilt series into Xmipp

<pre>
convert_spi22ccp4  -i tiltSeries.mrc -o rootnam -tilt_angles angles.txt
</pre>

where angles.txt has the format

<pre>
-60
-59
-58
...
59
60
</pre>

Converting a Xmipp selfile into a MRC stack

<pre>
convert_spi22ccp4  -i tiltSeries.sel -o tiltSeries.mrc -tilt_angles angles.txt
</pre>

The input is the Selfile with all the images belonging to the tilt series. The output is the MRC stack and the angular file needed by some IMOD programs in the format of one tilt angle per row (see above).
## USER's COMMENTS


