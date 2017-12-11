

# !xmipp_transform_add_noise (v3.0)


## Usage

Add random noise to the input images.

 __See also__ [[Phantom_create]] [[Phantom_transform]]

 __Parameters__

$``:            Input file: metadata, stack, volume or image.     $`--mode &lt;mode`overwrite&gt;                                         where &lt;mode&gt; can be:

* 
  * 
  *  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $``:            Type of noise to add  where &lt;rand_mode&gt; can be:
  * 
  * 
  *  $``:           Crop noise histogram below this value   $``:           Crop noise histogram above this value



_Common options_    $`-v, --verbose &lt;verbose_level`1&gt;     $`-h, --help &lt;param`&gt;     $``:            Show a GUI to launch the program.     $``:            Show additional options.
## Examples

Add noise to a single image, overwriting input image:<pre>
   add_noise -i g0ta0001.xmp -gaussian 0.1
</pre>Add uniform noise to a volume, writing in a different volume:<pre>
   add_noise -i g0ta.vol -uniform -0.1 0.1 -o g0taNoisy.vol
</pre>
## User's comments


