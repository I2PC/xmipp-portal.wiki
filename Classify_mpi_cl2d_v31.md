

# !xmipp_mpi_classify_CL2D (v3.1)


## Usage

Divide a selfile into the desired number of classes.    Vector quantization with correntropy and a probabilistic criterion is used for creating the subdivisions.    Correlation and the standard maximum correlation criterion can also be used and normally produce good results.    Correntropy and the probabilistic clustering criterion are recommended for images with very low SNR or cases in which the correlation have clear difficulties to converge.

The algorithm is fully described in [this article](http://www.ncbi.nlm.nih.gov/pubmed/20362059).

An interesting convergence criterion is the number of images changing classes between iterations. If a low percentage of the image change class, then the clustering is rather stable and clear.    If many images change class, it is likely that there is not enough SNR to determine so many classes. It is recommended to reduce the number of classes

 __See also__ [[Mpi_image_sort_v3]]

 __Parameters__

$``:            Selfile with the input images      $`--odir &lt;dir`.&gt;     $`--oroot &lt;root`class&gt;     $`--iter &lt;N`20&gt;     $`--nref0 &lt;N`2&gt;     $ or`--ref0 &lt;selfile`&gt;     $`--nref &lt;N`16&gt;     $`--neigh &lt;N`4&gt;     $`--minsize &lt;N`20&gt;     is calculated now on 250 (`1000/4).  --distance &lt;type`correntropy&gt;        where &lt;type&gt; can be:

* 
  * 
  *  See [[CL2D]] paper for the definition of correntropy   $``:            Instead of enhanced clustering   $`--maxShift &lt;d`10&gt;  $``:            By default, some images may not be classified. Use this option to classify them all.   $``:            By default, input images are normalized to have 0 mean and standard deviation 1   $``:            By default, input images are studied unmirrored and mirrored


## Examples and notes

<pre>
mpirun -np 3 `which xmipp_mpi_classify_CL2D` -i images.stk --nref 256 --oroot class --odir CL2Dresults --iter 10
</pre>
## User's comments


