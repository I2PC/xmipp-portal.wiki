

# !xmipp_mpi_classify_CL2D_core_analysis (v3.0)


## Usage

Compute the core of a [[CL2D]] clustering

 __Parameters__

$``:            Rootname of the[[CL2D]]      $`--computeCore &lt;thZscore`3&gt; &lt;thPCAZscore=3&gt;     $ or`--computeStableCore &lt;tolerance`1&gt;
## Examples and notes

<pre>
mpirun -np 4 `which xmipp_mpi_classify_CL2D_core_analysis` -i 2D/CL2D/run_001/results --computeCore
mpirun -np 4 `which xmipp_mpi_classify_CL2D_core_analysis` -i 2D/CL2D/run_001/results --computeStableCore
</pre>
## User's comments


