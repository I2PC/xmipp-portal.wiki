

# !xmipp_image_convert (v3.1)


## Usage

Convert among stacks, volumes and images, and change the file format.    Conversion to a lower bit_depth automatically adjusts the gray level range. If it is between same bit    depths and different sign, then only a histogram shift is done. If parameter --depth is not passed, then    bit_depth is automatically chosen equal to or higher than input bit_depth. For stack output format,    a selection file with the images in the stack is optionally created, replicating the labels of the input sel file.    If output file extension is not set when --oroot is used (neither setting --oext nor :ext), then input format is chosen.

 __Parameters__

$``:           Input file: metadata, stack, volume or image.   Supported read formats are:   dm3 : Digital Micrograph 3   em  : Electron Microscopy   jpg : JEPG   img : Imagic   inf,raw : RAW file with header INF file   mrc, map : CCP4   pif  : Portable Image Format   ser : Tecnai Imaging and Analysis   spe : Princeton Instruments CCD camera   spi, xmp : Spider   tif : TIFF   raw#xDim,yDim,[zDim],offset,datatype,[r] : RAW image file without header file   where datatype can be: uint8,int8,uint16,int16,uint32,int32,long,float,double,                          cint16,cint32,cfloat,cdouble,bool      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $`--oext &lt;extension`&gt;  where &lt;extension&gt; can be:
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  *  $`--type, -t &lt;output_type`auto&gt;  where &lt;output_type&gt; can be:
  * 
  * 
  * 
  * 



_Bit options_    $`--depth, -d &lt;bit_depth`default&gt;        where &lt;bit_depth&gt; can be:

* 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  *  $``:            Swap the endianess of the image file   $``:            Adjust the histogram to fill the gray level range   $ or``:            Do not apply any conversion to gray levels when writing   in a lower bit depth or changing the sign



_Stack options_    $``:            Append the input to the output stack instead of overwriting it
## Examples and notes

Put a selection file into a stack:<pre>
xmipp_image_convert -i list.sel -o images.stk
</pre>Convert a Spider volume to a MRC stack:<pre>
xmipp_image_convert -i spider.vol -o stack.mrcs -t stk
</pre>Create a stack of volumes with a Spider volume :<pre>
xmipp_image_convert -i spider.vol -o vol_stack.stk -t vol
</pre>Append a volume to a volume stack:<pre>
xmipp_image_convert -i spider.vol -o vol_stack.stk -a
</pre>Substitute a volume in a volume stack:<pre>
xmipp_image_convert -i spider.vol -o 3@vol_stack.stk
</pre>Save images in a stack as independent TIFF files in image directory with "newimage" basename in 8bit format:<pre>
xmipp_image_convert -i stackFile.stk -o tiffImages.sel --oroot images/newimage:tif -d uint8
</pre>Convert a selection file of 16bit TIFF images to 8bit and overwrites files and sel file:<pre>
xmipp_image_convert -i tiff16.sel -d uint8
</pre>Append a single image to a stack:<pre>
xmipp_image_convert -i img.spi -o stackFile.stk --append
</pre>Append a selection file to a stack:<pre>
xmipp_image_convert -i selFile.sel -o stackFile.stk --append
</pre>Replace a single image into a stack:<pre>
xmipp_image_convert -i img.spi -o 3@stackFile.stk
</pre>Convert a MRC stack to a MRC volume:<pre>
xmipp_image_convert -i stack.mrc -o volume.mrc -t vol
</pre>
## User's comments


