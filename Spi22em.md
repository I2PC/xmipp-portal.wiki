

# convert_spi22em


## Purpose

This program converts XMIPP files from/to the EM V-format (only 3D), which is used in the TOM toolbox.

The following fields are filled when converting from XMIPP to EM

<ul><li>machine coding (<tt>Machine</tt>)</li><li>data type coding (<tt>Image type</tt>)</li><li>map dimensions (<tt>nx</tt>,<tt>ny</tt>and<tt>nz</tt>)</li></ul>
## Usage

<pre>
$ convert_spi22em -i file_in -o file_out  [-reverse_endian] 
    *    file_in        input EM/Xmipp file (only 3D)
    *    file_out       output Xmipp/EM file
    *      by default, output has the same endiannes as input
                                   use this option to change endianness
</pre>
## Examples and notes

In order to convert a xmipp volume called img.vol to a EM volume file, type:

<pre>
convert_spi22em -i img.vol -o img.em
</pre>
## USER's COMMENTS



-- [[Main.SjorsScheres]] - 14 Mar 2007
