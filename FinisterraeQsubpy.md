


<pre>
#!/usr/bin/env python
"""This is a script to isolate each qsub implementation from 
the user. It needs to be modified for each cluster:

std_file is a template pbs file The command line options and replace are machine dependend  """ import os, string import sys import optparse

#check command line def main():     std_file="""

source /home/csic/eda/msp/.bashrc #either load hp-mpi or use openmpi module load hp-mpi #export LD_LIBRARY_PATH=/home/csic/eda/msp/OpenMPI/lib/:$LD_LIBRARY_PATH #export PATH=/home/csic/eda/msp/OpenMPI/bin:$PATH cd XXXinidirXXX

export PBS_NODEFILE=$TMPDIR/machines export XMIPP_MACHINEFILE_FLAG=hostfile

python [[XXXinidirXXX]]/XXXscriptXXX

""".strip()#note strip removes first newline

#check command line     ####Finisterrae####     #qsub -l num_proc=nproc, s_rt=hh:mm:ss, s_vmem=memoria, h_fsize=disco -pe mpi slots job.sh     parser` optparse.OptionParser("usage: %prog [options] protocols_file.py")     parser.add_option("-n", "--np", dest`"sLots",                       default="-1", type="int",                       help="Number of MPI processes, default number available in protocols_file.py")     parser.add_option("-p", "--num_proc", dest="numProc", default='1',                       type="int", help="Number of process per node (for threading, default 1)")     parser.add_option("-t", "--s_rt", dest="mTime", default='24:00:00',                       type="string", help="Maximum execution time (default 24:00:00)")     parser.add_option("-m", "--s_vmem", dest="sVmem", default='32G',                       type="string", help="Memory per mpi process (default 32G)")     parser.add_option("-s", "--h_fsize", dest="hFSize", default='1G',                       type="string", help="size of local scratch disk (default 1G)")

#options are the options ;-)     #arg the values that do not requiere '-flags', that is, the python script     (options, args) = parser.parse_args()     if len(args) < 1:        parser.print_help()         return     sLots    = options.sLots     numProc  = options.numProc     mTime    = options.mTime     sVmem    = options.sVmem     hFSize   = options.hFSize

inFileName` args[0]     currentDirectory = str(os.environ.get('PWD'))     #get numberofCPUs     if(sLots<1):         pyFile = open(inFileName,"r")         while 1:             line = pyFile.readline()             if (line.find("NumberOfCPUs") == 0):                 print line                 myline`line.split("=")                 sLots` int(myline[1])                 break             if not line:                  print "python file does not have the key word[[NumberOfCPUs]]"                 print "submission aborted"                 return     #Program to replace an old word with a new one     outFileName`inFileName.replace(".py",".pbs");     o` open(outFileName,"w")     std_file = std_file.replace("XXXinidirXXX",currentDirectory)     std_file = std_file.replace("XXXscriptXXX",inFileName)     #create command and add it (as a comment) to the pbs file     command = "qsub "     command = command + "-l num_proc`"    + str(numProc)     command` command + ",s_rt`"    + mTime     command` command + ",s_vmem`"  + sVmem     command` command + ",h_fsize`" + hFSize + " "     command = command + "-pe mpi "  + str(sLots) + " "     command = command + outFileName     std_file = std_file + "\n##Command used to send the job\n##"     std_file = std_file + command + "\n"     o.write(std_file)     o.close()     os.system(command)     #print the command so the user have some feedback     print command

if___name___ == '__main__':            main()

</pre>

--[[Main.RobertoMarabini]] - 19 Jan 2009
