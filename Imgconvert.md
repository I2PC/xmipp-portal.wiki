

## convert_image
### Purpose

This program converts between several image file formats. So far the following format/extensions are understood:

<table>
  <tr>
    <td>
      extension
    </td>
    <td>
      filetype
    </td>
    <td>
      read
    </td>
    <td>
      write
    </td>
  </tr>
  <tr>
    <td>
      hed/img
    </td>
    <td>
      Imagic
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
  </tr>
  <tr>
    <td>
      inf,raw
    </td>
    <td>
      Xmipp raw format
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
  </tr>
  <tr>
    <td>
      raw#
    </td>
    <td>
      Raw files
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      mrc
    </td>
    <td>
      Medical Research Council
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
  </tr>
  <tr>
    <td>
      spi,xmp,vol
    </td>
    <td>
      Spider
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
  </tr>
  <tr>
    <td>
      tiff
    </td>
    <td>
      TIFF
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
  </tr>
  <tr>
    <td>
      dm3
    </td>
    <td>
      Digital micrograph
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      ser
    </td>
    <td>
      TIA (Tecnai imaging and analysis)
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      spe
    </td>
    <td>
       [[WinSpec]] CCD Capture File
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
  </tr>
</table>

### Usage


```

   xmipp_convert_image ...


```

 __Parameters__

* `` Input file (metadata, stack, volume or image)
* `` Output file (metadata, stack, volume or image)
* `` extension  (output extension when inputfile is a metadata)
* `` rootname  (output rootname when inputfile is a metadata)
* `` type   (possible values are img,vol,stk; force the output type)
* `` bit_depth   (possible values are 8 uchar,16 ushort,32 float, only for tif)
* `` show additional options.


### Examples and notes



* convert from spider to mrc

<pre>
      xmipp_convert_image -i myfile.spi -o myfile.mrc
</pre>

* convert from spider to tiff 32 bits

<pre>
      xmipp_convert_image -i myfile.spi -o myfile.tiff --bits 32
</pre>

* convert from raw to spider. Raw file size is 321x456 pixels, datatype float, headersize=1024 and ieee float numbers are in littleendiam (machine is bigendiam)

<pre>
      xmipp_convert_image -i myfile.raw#321,456,1024,float,r -o 
</pre> In general raw format follows the convention <raw>            raw#xDim,yDim,[zDim],offset,datatype,[r]  <raw>

--[[Main.AlfredoSolano]] - 16 Jan 2007

--[[Main.RobertoMarabini]] - 01 Oct 2010
