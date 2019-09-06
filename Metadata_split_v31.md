

# !xmipp_metadata_split (v3.1)


## Usage

Split a metadata (randomly by default) in any number of equally sized output metadata.    By default, only enabled entries in the input file will be written to the output files.

 __Parameters__

$``:            Input[[MetaData]] File      $`-n &lt;parts`2&gt; =:            Number of output[[MetaDatas]]      $`--oroot &lt;rootname`&gt; =:            Rootname for output[[MetaDatas]]   output will be rootname_<n>.xmd      $``:            Do not generate random groups      $``:            Do not sort the outputs[[MetaData]]      $``:            Do not remove disabled images from [[MetaData]]      $`-l &lt;label`image&gt;
## Examples and notes

Splits input.sel in two parts:<pre>
  xmipp_metadata_split -i input.sel --oroot output_part
</pre>Splits input.sel in 4 output files without randomizing input metdata:<pre>
  xmipp_metadata_split -i input.sel -n 4 --dont_randomize
</pre>Splits input.sel in two parts with sel extension:<pre>
  xmipp_metadata_split -i input.sel --oroot output_part:sel
</pre>
## User's comments


