

# !xmipp_transform_morphology (v3.0)


## Usage

Apply morphological operations to binary or gray images/volumes.    You may learn about morphological operations in general from [here](http://en.wikipedia.org/wiki/Mathematical_morphology).

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $``:            Morphological operation on binary images   where &lt;op&gt; can be:
  * 
  * 
  * 
  *  $ or``:            Morphological operation on gray images   where &lt;op&gt; can be:
  *  $`--neigh2D &lt;n`Neigh8&gt;  where &lt;n&gt; can be:
  * 
  *  $`--neigh3D &lt;n`Neigh18&gt;  where &lt;n&gt; can be:
  * 
  * 
  *  $`--size &lt;s`1&gt;  $`--count &lt;c`0&gt;


## Examples and notes

<pre>
xmipp_transform_morphology -i binaryVolume.vol --binaryOperation dilation
</pre>
## User's comments


