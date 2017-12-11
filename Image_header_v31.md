

# !xmipp_image_header (v3.1)


## Usage

Operate with image files headers. By default in Xmipp, geometrical transformations    comming in images files headers are ignored. Instead this information is read from    the images metadata if exist. With this program geometrical transformations can be    extracted to a metadata or assigned to header, also allows print or reset image file headers.

 __See also__ [[Transform_geometry_v3]]

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $`--print, -p &lt;decompose`0&gt;  $ or`` ( requires -o ):            The output is a selfile with geometrical transformations read from image file headers.   $ or``:            Write the geometrical transformations from selfile to the image file headers.   $ or``:            Reset the geometrical transformations in image file headers.   $ or``:            Print the tree scheme from file containers as hdf5 files.   $ or`--sampling_rate, -s &lt;Ts`-1&gt;  $``:           Round shifts to integers


## Examples and notes

Print the header of the images in metadata:<pre>
xmipp_image_header -i images.sel
</pre>Extract geometrical transformations from image file headers:<pre>
xmipp_image_header -i smallStack.stk --extract -o header.doc
</pre>Assign the geometrical transformations from the metadata to header:<pre>
xmipp_image_header -i header.doc --assign
</pre>
## User's comments


