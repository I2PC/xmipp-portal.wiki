

## Boxer to Mark

To convert .box-Files from EMAN's boxer (i.e. a list of x/y coordinates + box_xdim + box_ydim) to a .pos-File. The python script [[BoxerToMark]] converts box-files (EMAN) to pos files (XMIPP). The command line looks like:<blockquote><tt>    Boxer2mark.py 64 9447.box 9447.pos</tt></blockquote>

where<tt> 64</tt>is the box size,<tt> 9447.box</tt>is the input EMAN boxer file and<tt>9447.pos</tt> is the output XMIPP mark file.

Finally, to see the new coordinates in xmipp_mark you can run:<blockquote><tt> xmipp_mark -i 9447.raw -pos 9447.pos</tt></blockquote>

If you want to apply Boxer2mark.py on a set of micrographs and generate the corresponding posfile in the Preprocessing directories of xmipp_protocols, you may use the following script:


```
 
#!/usr/bin/tcsh
foreach i ( *.box )
set fn=`basename $i .box`
echo $fn 
BoxerToMark.py 140 0 $i "..//Preprocessing/"$fn"/down1_"$fn".raw.inf" "..//Preprocessing/"$fn"/down1_"$fn".raw.Common.pos"
end


```

This applies the Boxer2mark to all the micrographs called *.box, and then creates the file ../Xmipp/Spi_format/Preprocessing/"$fn"/down2_"$fn".raw.Common.pos" in which the downsampling factor (in this case 2) has been considered so that xmipp_protocols can "see" the picked particles.

-- [[Main.RafaelNunezRamirez]] - 05 Jan 2007
