


Finally I have removed the mpi stuff that maherit did not like. So the following instruction do not apply any longer. Nevertheless I keep them because they may be usefull in the future

Problem: For some unkown  reason  xmipp will not create dynamic libraries that involve mpi functions

Solution: use openmpi instead of mpich (the default mpi library)

Openmpi have been compiled in the $HOME/mylocal (user u25...) so to configure xmipp you need to run

<pre>
./scons.configure MPI_CC='/home/AB0001/u25959269/mylocal/bin/mpicc' \
MPI_CXX='/home/AB0001/u25959269/mylocal/bin/mpiCC' \
MPI_INCLUDE='/home/AB0001/u25959269/mylocal/include/' \
MPI_LIBDIR='/home/AB0001/u25959269/mylocal/lib' \
MPI_LIB='mpi'
</pre>

set the right PATH and LD_LIBRARY_PATHS<pre>
export LD_LIBRARY_PATH=$HOME/mylocal/lib/$LD_LIBRARY_PATH
export PATH=$HOME/mylocal/bin:$PATH
</pre>

-- [[Main.SjorsScheres]] - 28 Nov 2007
