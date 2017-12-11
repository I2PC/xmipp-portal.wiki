

# Protocol paralellization (for Xmipp 2.3 version or better, this page is NOT backwards compatible)

Several protocols may be run in parallel on a wide range of multi-processor environments. In theory, only the number of parallel jobs and a list with the CPUs is needed to execute the programs, but unfortunately the way this information is required by different clusters varies dramatically. Therefore, two steps have to be performed:
## Fill in the fields related to parallelization in the protocol GUI

<table>
  <tr>
    <td>
      /mpi.jpg
    </td>
  </tr>
  <tr>
    <td>
      Figure 1: Paralelization issues: MPI related questions
    </td>
  </tr>
</table>
One has to fill these fields as follows:



* Set`Number of threads` to 1 unless you know what is a thread, and which programs use them. Note that threaded programs may be run in parallel on a shared-memory multi-core machine without using distributed-memory parallelization.
* Set`Distributed-memory parallelization (MPI)?` to`Yes` (Otherwise what follows will be ignored!)
* Set`Number of MPI processes` to the`number of CPUs you want to use` /`Number of threads`
* Set`System Flavour` depending on your queueing system and MPI-implementation. The following values are available:
  * `SLURM-MPICH`: SLURM queue with MPICH-implementation
  * `TORQUE-OPENMPI`: Torque (PBS) queue with openMPI-implementation
  * `SGE-OPENMPI`: Sun Grid Engine with openMPI-implementation
  * `PBS`: Basic PBS queue
  * `XMIPP_MACHINEFILE`: Environment variable $XMIPP_MACHINEFILE points to machinefile
  * `HOME_MACHINEFILE`: machinefile is called $HOME/machinefile.dat
  * `Leave it black`: Run locally (for most personal computers)

If you are in doubt about the`System Flavour`, ask the person who installed Xmipp on your cluster, or read the&nbsp;<a href="http://newxmipp.svn.sourceforge.net/viewvc/newxmipp/trunk/xmipp/applications/scripts/protocols/launch_job.py?view=log">source code of launch_job.py</a> which is the class that launches parallel jobs in the protocols.
## Submit your protocol to your queuing system

Apart from filling in the protocol GUI fields, if your cluster uses a queueing system it may be necessary to write a dedicated job submission script (we call this script`qsub.py`, and generally place it in a position in the $PATH of the user). When submitting the job by pressing the`Save & Execute` button on the protocol GUI, one has to answer`Yes` to the question whether one wants to use a job queueing system, and use this`qsub.py` command in the pop-up window (see Figure 2).

If you don't know how to write such a script, ask the person who installed Xmipp for you, or have a look at the examples below (e.g. Crunchy,MareNostrum).

<table>
  <tr>
    <td>
      /submit.jpg
    </td>
  </tr>
  <tr>
    <td>
      Figure 2: Parallel job submission using a queueing system
    </td>
  </tr>
</table>

# Examples for our clusters


## Unix system without queue system

The following three options are available:



* `XMIPP_MACHINEFILE`:environment variable $XMIPP_MACHINEFILE points to machinefile
* `HOME_MACHINEFILE`: machinefile is called $HOME/machines.dat
* nothing, all mpi jobs run in localhost


## Unix system with simple queue system
### Jumilla



* Define`XMIPP_MACHINEFILE` as`~biologia/machines.dat` (`export XMIPP_MACHINEFILE`~biologia/machines.dat=)
* Set`system flavour` to`XMIPP_MACHINEFILE`
* In queue submit pop-up window, type:`bsub -q 1week_parallel`


## Supercomputers

Mainframes are very picky regarding how to send jobs. In the more popular ones we have installed a launching script called`qsub.py`. This script is different in the different machines but present the same syntax to the user.
### Crunchy

Crunchy is our new (IBM) cluster. It has 28 nodes, each with 8 cores and at least 2Gb per core (some nodes have 4Gb/core). Xmipp is running using openMPI and there is a Torque/Moab resource managing system.

* Set`system flavour` to`TORQUE-OPENMPI`
* Place the following[[QsubPyCrunchy]] in the $PATH of the user, and execute the job as given in Figure 2.

If you want to modify the default values see more details at[[RunningXmippOnCrunchy]].
### MareNostrum



* Set`system flavour` to`SLURM-MPICH`
* Use this[[QsubPyBsc]]


### Vermeer



* The graphic interface is not suported in this computer, therefore you must edit the python scripts manually and execute them form the command line. For example, to execute the`Projection Matching` protocol you must edit the`protocol_projmatch.py` file.
* Set`system flavour` to`PBS`
* As the GUI is not installed yet, edit your own PBS script. For an example see[[PbsScript]]. If you need more memory you may ask for a node but only use one of the two available cpu[[Example2PBS]]
* Submit this script from the command line, using:`qsub example.pbs`

More expert tips regarding[[TipsVermeer]].
### trueno.csic.es



* Set`system flavour` to`PBS` .
* The graphic interface is not supported in this computer, therefore you must edit the python scripts manually and execute them form the command line. For example, to execute the Projection Matching protocol you must edit the protocol_projmatch.py file.
* Available queues
  * exe-x86_64 4 cpus per node and 16G memory. Example of pbs file[[PbsTrueno]] for x86_64
  * exe-ia64 20? cpus in 1 node and 64G memory. Example of pbs file[[PbsTruenoIa64]] for ia64

NOTE x86_64 and ia64 uses different binaries.

[[PbsTips]][[MoreInfo]]
### finis terrae



* Set`system flavour` to`PBS`
* Available queues: No idea, default one seems to be OK (check&nbsp;<a href="http://www.cesga.es/File/Computacion/DO-SIS-Guia-uso-FT.pdf">http://www.cesga.es/File/Computacion/DO-SIS-Guia-uso-FT.pdf</a> for details)

If you want to modify the deault parameter check



* example of PBS file is available[[FinisterraePbs]]
* examplpe of qsub is available[[FinisterraeQsub]]
* Example of qsub.py file[[FinisterraeQsub.py]]
* [[TerraeCommand]]

Finisterrae only accepts connections from the academic network and not from home. To overcome this problem you may tunnel your ssh connections.

(16 cpus per node and 142 nodes, nax memory per node up to 112)

See a description&nbsp;<a href="https://nbcr.net/pub/wiki/index.php?title=SSH%2C_SCP_Tunneling">here</a>.

[[PBsTipsFinisterrae]]


```

ssh -N -f -L 2123:ft.cesga.es:22 USERNAMEJUMILLA@jumilla.cnb.csic.es
scp  -P 2123 USERNAME_FINISTERRAE@localhost:/home/csic/eda/msp/Adeno/*py .


```

A couple of links related with finisterrae



* &nbsp;<a href="http://www.cesga.es">http://www.cesga.es</a>
* &nbsp;<a href="http://portalhpc.csic.es/Plone/sistemas-de-calculo">http://portalhpc.csic.es/Plone/sistemas-de-calculo</a>


### BlueGene in Martinsried (genius1)

See[[RunningXmippOnBlueGeneMartinsried]]
## Computer comparison

We have done a limited comparison of speed of some of our clusters. The summary of the results is available[[ComputerComparison]]
## USER's COMMENTS

<table>
  <tr>
    <td>
      if you want to define an environmental variable with your machinefile for mpi use <br />export OMPI_MCA_orte_default_hostfile=/home/roberto/machinefile.dat
    </td>
    <td>
      [[Main.RobertoMarabini]]
    </td>
    <td>
      2012-10-09 - 15:41
    </td>
  </tr>
</table>


--[[Main.RobertoMarabini]] - 08 Oct 2007


