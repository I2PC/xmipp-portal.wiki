

## Correct Coordinates

When you extract your particles some of them are lost because they are too near to the border of the micrograph. The python script [[CorrectBorderForMark]] allows you to correct your coordinate file .pos. It moves the coordinates that are too near to the border and generates a new coordinate file in which no particles will be eliminated.

<blockquote><tt> [[CorrectBorderForMark]] 80 micrograph.raw.inf micrograph.raw.Common.pos micrograph.raw.Common_corrected.pos</tt></blockquote>

where<tt> 80</tt>is the box size,<tt> micrograph.raw.inf</tt>is the .raw.inf file,<tt>micrograph.raw.Common.pos</tt>in the input .pos file and<tt> micrograph.raw.Common_corrected.pos</tt> is the output .pos file.

If you have used the  xmipp_preprocess_A.csh and xmipp_preprocess_B.csh scripts you will have a file system in which each micrograph is in a separate folder with its .pos file. In this case you can do the coordinate correction in a automatic way with the shell script [[CorrectAllCoordinates]]

-- [[Main.RafaelNunezRamirez]] - 05 Jan 2007
