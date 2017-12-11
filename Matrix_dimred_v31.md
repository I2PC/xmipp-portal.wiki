

# !xmipp_matrix_dimred (v3.1)


## Usage

This program takes an input matrix, whose rows are individual observations and     projects each sample onto a lower dimensional space using the selected method

 __Parameters__

$``:           Input matrix with data. Each observation is a row.      $`-o &lt;output`&gt;     $`-m &lt;dimRefMethod`PCA&gt;        where &lt;dimRefMethod&gt; can be:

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
  *  $`--saveMapping &lt;fn`&gt;  $``:            Input dimension   $``:            Number of observations in the input matrix


## Examples and notes

<pre>
xmipp_matrix_dimred -i matrixIn.txt -o matrixOut.txt --din 30 --dout 2 --samples 1000
</pre>
## User's comments


