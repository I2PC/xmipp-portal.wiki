

# !xmipp_metadata_import (v3.1)


## Usage

Import metadata from plain text files.

 __See also__ [[Metadata_utilities_v3]]

 __Parameters__

$``:           Input file text file             $``:           If not provided, the resulting metadata will be printed on screen      $``:           label to be imported, you also can pass a list beetween quotes and separated by spaces      $``:           merge the imported metadata to an existing one
## Examples and notes

If you have a text file with 2 columns with real values and you want to import as 'angleRot' and 'angleTilt'<pre>
xmipp_metadata_import -i angles.txt -o angles.doc --labels "angleRot angleTilt"
</pre>
## User's comments


