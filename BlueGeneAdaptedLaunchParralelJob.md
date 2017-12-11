



```

def launch_job(DoParallel,
               programname,
               mpiprogramname,
               params,
               log,
               MyNumberOfCPUs,
               MyMachineFile,
               RunInBackground):

    #MyNumberOfCPUs = -1 for systems that create
    #the machine file on the fly
    #if DoParallel and MyNumberOfCPUs>1:
    if DoParallel:
        launch_parallel_job(mpiprogramname,
                            params,
                            log,
                            MyNumberOfCPUs,
                            MyMachineFile,
                            RunInBackground)
    else:
        launch_sequential_job(programname,
                              params,
                              log,
                              RunInBackground)

def launch_sequential_job(programname,
                          params,
                          log,
                          RunInBackground):

    import os

    #only for Bluegene:
    command = 'mpirun -mode SMP -np 1 `which '+ str(programname) +'` ' + params
    # for rest of computers:
    ##command=programname+' '+params
    if RunInBackground==True:
        command += ' &'
    print '* ',command,'\n'
    log.info(command)
    os.system(command)


def launch_parallel_job(mpiprogramname,
                        params,
                        log,
                        MyNumberOfCPUs,
                        MyMachineFile,
                        RunInBackground):

    import os
    if (MyMachineFile.find('USE_SLURM') > -1):
        command = 'srun `which '+ str(mpiprogramname) +'` ' + params
    elif (MyMachineFile.find('USE_BG_SMP') > -1):
        command = 'mpirun -mode SMP `which '+ str(mpiprogramname) +'` ' + params
    elif (MyMachineFile.find('USE_BG_DUAL') > -1):
        command = 'mpirun -mode DUAL `which '+ str(mpiprogramname) +'` ' + params
    elif (MyMachineFile.find('USE_BG_VN') > -1):
        command = 'mpirun -mode VN `which '+ str(mpiprogramname) +'` ' + params
    else:
        if (len(MyMachineFile)==0):
            machineParam=""
            nr_cpus=MyNumberOfCPUs
        else:
            if (MyMachineFile[0]=="$"):
                machinefile= os.environ.get(MyMachineFile[1:])
            else:
                machinefile= MyMachineFile
            machinefile_flag = str(os.environ.get('XMIPP_MACHINEFILE_FLAG','machinefile'))
            machineParam=' -' + machinefile_flag + ' ' +  machinefile
            #machineParam=' -machinefile ' +  machinefile

            if (MyNumberOfCPUs<0):
                # use the number of entries in the machinefile
                fh = open(machinefile)
                lines = fh.readlines()
                fh.close()
                nr_cpus=len(lines)
            else:
                nr_cpus=MyNumberOfCPUs

        command='mpirun -np ' + str(nr_cpus)+machineParam
        command+=' `which '+ str(mpiprogramname) +'` ' + params

    if (RunInBackground==True):
        command = command + ' &'

    print '* ',command,'\n'
    log.info(command)
    os.system(command)




```

-- [[Main.SjorsScheres]] - 13 Feb 2009
