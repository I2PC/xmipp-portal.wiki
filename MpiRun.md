

#  mpi_run



This program automatizes the batch management of a set of jobs. It has been implemented following a dynamic scheme, that is, whenever an idle CPU (or working node) is available,`mpi_run` will detect it an assign the next job in a list to the node. The input is a text file with a job list (see example below). A blocking system has been implemented. If there is a line with the world`MPI_Barrier`  no more jobs are assigned until  those that are already assigned have finished. This is interesting if there are dependencies between the different jobs since it guarantees that all the jobs sent up to this line have finished before continuing. [New in xmipp 2.3] The string`MPI_NEWLINE` will be converted in a new line`\n` in this way commands that require several lines (mainly old fortran code) can be implemented. For example`/gpfs/fs1/bin/ctffind3.exe  << eof > a09253/ctffind_a09253.logMPI_NEWLINEa09253/tmp.mrcMPI_NEWLINEa09253/spectrum.mrcMPI_NEWLINE2.26,200,0.1,50000,14MPI_NEWLINE128,200.0,8.4,5000,100000,500MPI_NEWLINEeofMPI_NEWLINE` will provide the right input to the`cctfind.exe` program.

If`n` CPUs are available the best value of`-np` (see below) is`n+1` since the first node handles the administration and does not execute any job.
## Usage

<pre>
$ mpi_run -i command_text_file
    *    command_text_file     flle with a list of commands
</pre>
## Examples

To execute  5 alignments  and  visualize the results, create the following  text file and name it`al.sh`.`mpi_run` will send a new job to the node one at a time whenever they are idle. Once all the align2d instructions have been sent to the working nodes and`mpi_run` reads`MPI_Barrier` it will wait until it receives confirmation that all the align2d jobs are done and then it will continue

<pre>
xmipp_align2d -i root_class00001.sel -Ri 0 -Ro 18 -iter 1 -ref root_class00001.xmp  > /dev/null
xmipp_align2d -i root_class00002.sel -Ri 0 -Ro 18 -iter 1 -ref root_class00002.xmp  > /dev/null 
xmipp_align2d -i root_class00003.sel -Ri 0 -Ro 18 -iter 1 -ref root_class00003.xmp  > /dev/null
xmipp_align2d -i root_class00004.sel -Ri 0 -Ro 18 -iter 1 -ref root_class00004.xmp  > /dev/null 
xmipp_align2d -i root_class00005.sel -Ri 0 -Ro 18 -iter 1 -ref root_class00005.xmp  > /dev/null 
MPI_Barrier
xmipp_selfile_create "root_class*med.xmp" > align.sel

</pre>

Launch the process with the command

<pre>
 mpirun -np 10 -machinefile machines.dat /home/roberto2/trunk/Xmipp/bin/xmipp_mpi_run -i al.sh
</pre>
## Notes

This program requires at least two working nodes.

MPI programs can be run using a mixed configuration of nodes and number of processes per node. Please, refer to your MPI local implementation for further details.  You may select which nodes to run on providing the`-machinefile file.dat`, after the`-np [number of procs]` option. Here,`[[FileDat]]` is a file containing a list of those nodes you wish to run on.
## USER's COMMENTS

<table>
  <tr>
    <td>
      Do not end a line in the command_text_file with an &
    </td>
    <td>
      [[Main.RobertoMarabini]]
    </td>
    <td>
      06 Apr 2007 - 01:02
    </td>
  </tr>
  <tr>
    <td>
      If you have a queue system then use bsub to submit the mpi_run command <br />bsub -q 1day_parallel mpi_run ...
    </td>
    <td>
      [[Main.RobertoMarabini]]
    </td>
    <td>
      17 May 2007 - 16:06
    </td>
  </tr>
</table>


--[[Main.RobertoMarabini]] - 04 Apr 2007
