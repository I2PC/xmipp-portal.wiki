

# Running Xmipp on Crunchy

Crunchy has an openSuse10 oprating system. It has openMPI installed, and there is a Torque/MOAB queueing system. Jobs should only be sent through this system. The commands to do so and to follow your jobs afterwards are below.


## Submitting (command line) jobs manually



1. Make a script for the Torque queue. An illustrative example in given below.




```

#!/bin/bash
### Inherit all current environment variables
#PBS -V
### Job name
#PBS -N ml2d_test_thr4
### Standard output and standard error messages
#PBS -o ${HOME}/test_sjors/OUTPUT/${PBS_JOBNAME}.out
#PBS -e ${HOME}/test_sjors/OUTPUT/${PBS_JOBNAME}.err
### Specify the number of nodes and thread (ppn) for your job.
#PBS -l nodes=2:ppn=8
### Tell PBS how much memory you expect to use. Use units of 'b','kb', 'mb' or 'gb'.
#PBS -l mem=16g
### Tell PBS the anticipated run-time for your job, where walltime=HH:MM:SS
#PBS -l walltime=1:00:00
#################################
# Calculate the number of processors allocated to this run.
NPROCS=`wc -l < $PBS_NODEFILE`
# Calculate the number of nodes allocated.
NNODES=`uniq $PBS_NODEFILE | wc -l`
### Display the job context
echo Running on host `hostname`
echo Time is `date`
echo Directory is `pwd`
echo Using ${NPROCS} processors across ${NNODES} nodes
#################################
### Switch to the working directory;
cd ${HOME}/test_sjors
echo Working directory is $PWD
### The actual Xmipp command
mpirun -np 16 `which xmipp_mpi_ml_align2d` -i all_images.sel -ref seeds.sel -o test/ml2d  -fast


```

Note that the`-np 16` argument of the`mpirun` command is not necessary and could have been omitted, because openMPI talks directly with the Torque queue, so that it knows about`-np` (it will use`nodes times ppn`) and about`-machinefile` (it will use the`$PBS_NODEFILE$` internally).

Note that a hybrid parallelization scheme (mpi+pthreads) could have been launched by replacing the last line in this script with:


```

mpirun --bynode -np 2 `which xmipp_mpi_ml_align2d` -i all_images.sel -ref seeds.sel -o test/ml2d  -fast -thr 8


```

Save your script as`script.pbs`, and submit the job to the queue by:


```

qsub script.pbs


```
## Submitting Xmipp protocols

The protocols have an automated manner of handling the Torque scripts. Just answer`yes` when upon executing the script, the system asks you to submit via a queueing system. Then use the following command in the pop-up window:


```

qsub.py


```

Where[[QsubPyCrunchy]] is a tailored script for the PBS queue of crunchy and should be in the path.

This will request 32 processors with a maximum of 16Gb of shared memory during a period of 72 hours wall-clock time. Type`qsub.py` without any arguments to see more detailed descriptions of its arguments.
## View/change the status of your job

Use&nbsp;<a href="http://www.clusterresources.com/products/mwm/docs/commands/showq.shtml">showq</a> to get an overview of your scheduled jobs

Use&nbsp;<a href="http://www.clusterresources.com/products/mwm/docs/commands/checkjob.shtml">checkjob</a>`<JOBID>` to get more detailed information about your job

Use&nbsp;<a href="http://www.clusterresources.com/products/mwm/docs/commands/showstart.shtml">showstart</a>`<JOBID>` to get an estimation on how much time your job will still be in waiting

Use`qdel` to cancel your job

--[[Main.SjorsScheres]] - 24 Feb 2009
