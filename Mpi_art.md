

## mpi_reconstruct_art
### Purpose

This program allows you to generate 3D reconstructions from projections using various parallel algorithms.
### Usage

This program has been tested using MPICH, LAM, SUN MPI and OPEN-MPI implementations. Nevertheless, some MPI implementations behave  better than others when running on big volumes. OPEN-MPI has shown to be quite stable under those conditions. Therefore, we recommend to use OPEN-MPI.

MPI programs can be run using a mixed configuration of number of nodes and number of processes per node. Please, refer to your MPI local implementation for further details.


```

$ mpirun -c [number_of_processes] mpi_reconstruct_art [Parameters]


```

 __Parameters__

 Note that parameters that generate outputs to files or screen may decrease the overall performance and outputs could not be legible due to the possibility of simultaneous printing of the different proccesses. The parameters found here are exclusive for the use with MPI_art. For parameters which are common for sequential art and MPI_art see normal ART.



* `` By default the algorithm applied is ART but you can also specify to apply SIRT using this option
* `` This is a Simultaneous ART using blocks, please refer to`-block_size` parameter
* `` This is a pseudo-Parallel ART algorithm
* `` By default the algorithm applied is ART but you can also specify to apply CAV using this option
* `` Block-iterative CAV Algorithm, please refer to`-block_size` parameter
* `` Number of projections that will be processed before updating the volume, just for SART andBiCAV. Note that during parallel execution this value must be at least equal to the number of processes.


### Examples and notes

Here you have several examples of reconstructing commands:

SART Algorithm running in 10 processors at once. Each node will process 30/10 projections at each step


```

$ mpirun -c 10 mpi_reconstruct_art -i g1t.sel -o MPIart0001 -SART 30


```

Just one processor runs using the most simple mode. It is a secuential method.


```

$ mpirun -c 1 mpi_reconstruct_art -i g1t.sel -o MPIart0001


```

You may select which nodes to run on providing`-machinefile file.dat`, after the`-np [number_of_procs]` option. Here,`[[FileDat]]` is a file containing a list of those nodes you wish to run on.

--[[Main.AlfredoSolano]] - 22 Jan 2007
