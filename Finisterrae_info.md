


qsub -l num_proc=nproc, s_rt=hh:mm:ss, s_vmem=memoria, h_fsize=disco &#8211;pe mpi slots job.sh

En donde:

&#190; slots indica el número de procesos MPI a utilizar. En caso de no especificar la opción &#8211;pe mpi slots, sólo se utilizará un nodo. Éste es el único parámetro opcional, el resto de parámetros son obligatorios para todos los trabajos. Los procesos MPI podrán ir a un mismo nodo o a nodos distintos. La política de ocupación intentará llenar el máximo número de procesos MPI por nodo. &#190; num_proc indica el número mínimo de procesadores por nodo. El número de procesadores total del trabajo será num_proc*slots (sólo deberá ser mayor que 1 en el caso de aplicaciones de memoria compartida como [[OpenMP]]) &#190; s_rt: es el tiempo máximo de ejecución del trabajo &#190; s_vmem la memoria máxima del trabajo (por nodo) &#190; h_fsize: la ocupación máxima en disco scratch (por nodo)

-- [[Main.RobertoMarabini]] - 29 Apr 2008
