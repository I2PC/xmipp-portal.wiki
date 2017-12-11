

# !xmipp_transform_dimred (v3.1)


## Usage

This program takes an input metadata and projects each image onto a lower dimensional space using the selected method

 __Parameters__

$``:           Input metadata      $`-o &lt;output`&gt;     $`-m &lt;dimRefMethod`PCA&gt;        where &lt;dimRefMethod&gt; can be:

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
  *  $`--dout &lt;d`2&gt; &lt;method=CorrDim&gt;  where &lt;method&gt; can be:
  * [[CorrDim]]
  *  $`--saveMapping &lt;fn`&gt;  $`--distance &lt;d`Correlation&gt;  where &lt;d&gt; can be:
  * 
  *  $`--randomSample &lt;file&gt; &lt;num`3&gt;


## Examples and notes

<pre>
xmipp_transform_dimred -i images.xmd --randomSample randomSample.xmd
</pre>
## User's comments


