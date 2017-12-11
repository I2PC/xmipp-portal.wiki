

# Supported Image Formats

Ximpp supports the following image file formats/extensions:

<table>
  <tr>
  <th>
Extension  </th>
  <th>
Filetype  </th>
  <th>
Read  </th>
  <th>
Write  </th>
  <th>
Image  </th>
  <th>
Volume  </th>
  <th>
Stack  </th>
  <th>
Data types  </th>
  </tr>
  <tr>
    <td>
      raw#
    </td>
    <td>
      Raw files without header info __<sup>1</sup>__
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      All __<sup>2</sup>__
    </td>
  </tr>
  <tr>
    <td>
      spi,xmp,vol,stk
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
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      float, cfloat
    </td>
  </tr>
  <tr>
    <td>
      mrc,map,st,mrcs
    </td>
    <td>
      Medical Research Council __<sup>3,4</sup>__
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      uint8, (u)int16, float, cfloat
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
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      x
    </td>
    <td>
      uint8, int16, float
    </td>
  </tr>
  <tr>
    <td>
      inf/raw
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
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      (u)int8, (u)int16, float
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
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      x
    </td>
    <td>
      uint8, uint16, uint32, float
    </td>
  </tr>
  <tr>
    <td>
      jpg
    </td>
    <td>
      Jpeg
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      uint8
    </td>
  </tr>
  <tr>
    <td>
      dm3
    </td>
    <td>
      Digital Micrograph 3
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      x
    </td>
    <td>
      int8, (u)int16, (u)int32, float, double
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
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      x
    </td>
    <td>
      (u)int8, (u)int16, (u)int32, float, double, cfloat, cdouble
    </td>
  </tr>
  <tr>
    <td>
      spe
    </td>
    <td>
      Princeton Instrument CCD camera (Win Spec)
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      uint16
    </td>
  </tr>
  <tr>
    <td>
      em
    </td>
    <td>
      EM Software Package
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      int8, int16, int32, float, cfloat, cdouble
    </td>
  </tr>
  <tr>
    <td>
      pif
    </td>
    <td>
      Portable Image Format for EM
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      int8, int16, int32, float,  cfloat
    </td>
  </tr>
  <tr>
    <td>
      hdf,hdf5,h5
    </td>
    <td>
      Hierarchical Data Format
    </td>
    <td>
      x
    </td>
    <td>
      
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      x
    </td>
    <td>
      All __<sup>2</sup>__
    </td>
  </tr>
</table>
<strong><sup>1</sup></strong> For image files whose format is not supported or you don't have its header file, you can try to read it manually. The way to pass the header info to Xmipp is after the filename in this way:

 __image.ext#xDim,yDim,[zDim],offset,datatype,[r]__

where the parameters are: the pixel dimensions in X, Y axis and optionally Z for volumes, position in bytes where the image data starts and datatype**. By default Xmipp reads in current machine byte order or reverse if __r__ is provided at the end.

<strong><sup>2</sup></strong> The bit depth or data type can be: uint8 (uchar), int8 (char), uint16 (ushort), int16 (short), uint32, int32, long, float, double, cint16 (complex int16), cint32 (complex int32), cfloat (complex float), cdouble (complex double) and bool.

<strong><sup>3</sup></strong>The origin convention between CCP4 and MRC2000 is automaticaly detected as described in http://situs.biomachina.org/fmap.pdf. XMIPP read mrc files following the "unsigned" 8-bit convention (MODE 0) although "signed" 8-bit files can also be read as raw files. First read header info using [[Image_header_v3]], then read the file as described in<strong><sup>1</sup></strong> but using int8 as datatype.

<strong><sup>4</sup></strong>To differentiate as to whether a file represents a cube or 2D planes we use the following convention: The parameter ISPG, represents Space Group Numbers. For 3D volumes of single particle or tomogram entries, ISPG=1 and NSYMBT=0. For image planes ISPG=0 and NSYMBT=0. To manually force an image file to be read as a volume or stack, write the filename with the following suffixes, "<strong>:mrc</strong>" for volume and<strong>:mrcs</strong>" for stack. In case ISPG=401 the data is read as a stack of volumes, being the mz field in header the number of volumes in the stack.


