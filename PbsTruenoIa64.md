
 <pre>
#!/bin/sh
#PBS -q exe-ia64
#PBS -l ppn=8
#PBS -l walltime=144:00:00
#PBS -o /home/cnb/mcsan/test_project/OUTPUT/ProjMatcha.OUT
#PBS -e /home/cnb/mcsan/test_project/OUTPUT/ProjMatcha.err

cd /home/cnb/mcsan/test_project/ export LD_LIBRARY_PATH=$HOME/xmipp_ia64/lib:$LD_LIBRARY_PATH export PATH=$HOME/xmipp_ia64/bin:$HOME/bin:$PATH

rm OUT????[0-1].xmp;rm OUT????[2-3].xmp; rm OUT????[4-5].xmp;rm OUT????[6-7].xmp ;rm OUT????[8-9].xmp time /opt/mpich-ch_shmem-icc-1.2.7/bin/mpirun  -np  4  /home/cnb/mcsan/xmipp_ia64/bin/xmipp_mpi_angular_projection_matching_project  -i 512.vol -o OUT -symmetry cn -sym_order 1 -sampling_rate 2 -mpi_job_size  10 ls -1 OUT????[0-1].xmp | wc  > 512_04; ls -1 OUT????[2-3].xmp  | wc >> 512_04; ls -1 OUT????[4-5].xmp  | wc >> 512_04; ls -1 OUT????[6-7].xmp  | wc >> 512_04; ls -1 OUT????[8-9].xmp  | wc >> 512_04

</pre>

-- [[Main.RobertoMarabini]] - 05 Nov 2007
