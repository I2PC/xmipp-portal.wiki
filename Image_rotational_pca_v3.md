

# !xmipp_mpi_image_rotational_pca (v3.0)


## Usage

Makes a rotational invariant representation of the image collection

 __Parameters__

$``:            Selfile with experimental images      $``:            Rootname for output      $`--eigenvectors &lt;N`200&gt;     $`--iterations &lt;N`2&gt;     $`--max_shift_change &lt;r`0&gt;     $`--psi_step &lt;ang`1&gt;     $`--shift_step &lt;r`1&gt;     $`--maxImages &lt;N`-1&gt;     $`--thr &lt;N`1&gt;
## Examples and notes

Typical use (4 nodes with 4 processors):<pre>
mpirun -np 4 `which xmipp_mpi_image_rotational_pca` -i images.stk --oroot images_eigen --thr 4
</pre>
## User's comments


