

# !xmipp_metadata_operate (xmipp version 3.0)


## Usage

Perform operations on [[MetaData]] columns. See examples below.

 __Parameters__

$``:[[MetaData]] input file name            $`-o, --output &lt;outputMetadata`/dev/stdout&gt; =:[[MetaData]] output file name, by default print to screen     $``:           any valid operation in SQLite (expression must be between quotes)

_Common options_    $`-v, --verbose &lt;verbose_level`1&gt;     $`-h, --help &lt;param`&gt;     $``:            Show a GUI to launch the program.     $``:            Show additional options.
## Examples

<pre>
     xmipp_metadata_operate  -i a.doc -o b.doc -e  "angleRot=(angleRot*3.1416/180.)" 
     xmipp_metadata_operate  -i a.doc -o b.doc -e  "image=replace(image, 'xmp','spi')"  
</pre>
## User's comments


