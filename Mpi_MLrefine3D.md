

## mpi_ml_refine3d
### Usage

MPI programs can be run using a mixed configuration of nodes and number of processes per node. Please, refer to your MPI local implementation for further details.


```

$ mpirun -np [number_of_processes] /xmipp/install/dir/bin/xmipp_mpi_ml_refine3d ...


```

The parameters used are those of the sequential version, therefore see the ml_refine3d manual page for more information.

Parallelization is performed by splitting the input selfile of experimental images in np equally-sized subsets. Each of the processors will calculate the probability-weighted integrals for one of these subsets. Once all processors have processed their subset, the results are combined and a wlsART-reconstruction is performed for each of the reference volumes. This reconstruction step is NOT split over all processors, but the various reference volumes are reconstructed independently on one processor each. This implies that the number of processors to be used should be at least as high as the number of reference volumes (usually you use many more processors than reference volumes, so that's fine). After all reconstructions have terminated, the next iteration is started where all processors start working again on their subset of the selfile. You may select which nodes to run on providing`-machinefile file.dat`, after the`-np [number_of_procs]` option. Here,`[[FileDat]]` is a file containing a list of those nodes you wish to run on.

--[[Main.AlfredoSolano]] - 25 Jan 2007
