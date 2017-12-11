

## mpi_reconstruct_fourier


### Purpose

This program allows you to generate 3D reconstructions from projections using direct Fourier interpolation with arbitrary geometry. Kaisser-windows are used for interpolation in Fourier space. It adds MPI parallelism to the sequential version (reconstruct_fourier)
### Usage


```

$ mpirun -np [processes] mpi_reconstruct_fourier ...


```

 __Parameters__



* `` This parameter takes a selection file name which includes the projections to process
* `` This is the output filename for the volume. Default value: "rec_fourier.vol"
* `` compute two extra volumes for fsc computation. First volume is compute from first half of the sel file
* `` This is the projection padding factor. Default value: 2.0
* `` This is the volume padding factor. Default value: 2.0
* `` Ignore headers and get angles from this file.
* `` Enforce symmetry in projections
* `` Enforce symmetry in volume
* `` Use "value" concurrent threads for processing. Default value: 1
* `` Number of image rows processed at a time by a thread: Default value: blob_radius
* `` Use weights stored in the image headers or doc file
* ``         Sampling rate (Angstroms/pixel)
* ``    Max resolution in pixels^-1 (max_frequency = 0.5)





* Interpolation Function
  * ` -r blrad`1.9 = blob radius in pixels
  * ` -m blord`0 = order of Bessel function in blob
  * ` -a blalpha`15 = blob parameter alpha


### Examples and notes


```

mpirun -np 4 xmipp_mpi_reconstruct_fourier -i proj.sel -doc proj.doc -sym i3 -o result.vol


```

Using threads:


```

mpirun -np 3 xmipp_mpi_reconstruct_fourier -i proj.sel -doc proj.doc -sym i3 -o result.vol -thr 8 -max_resolution 0.25


```
## USER's COMMENTS



--[[Main.JoseRomanBilbaoCastro]] - 16 Dec 2008
