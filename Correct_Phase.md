

## ctf_correct_phase
### Purpose

This utility allows you to correct the phase of a CTF. The CTF must be supplied as a CTF description file (`.ctfparam`). The phase correction is needed for a correct CTF removal with IDR and most of the programs dealing with CTFs assume that the phase has already been corrected.

This program rewrites the input images. If you want to preserve them, please, make a copy of them before calling this program.
### Usage


```

$ ctf_correct_phase


```

__Parameters__

* `` The ctfdat file is a two column file whose first column is the name of the particle (it is rewritten) and the second column is the name of the corresponding CTF to correct as given in the`.ctfparam` format.


### Examples and notes

Correcting the phase of a single image


```

$ ctf_correct_phase -ctfdat CTFdat.txt


```

__A more involved example__

The following example shows how to simulate the effect of the CTF on a projection image. First, we need a clear image without any aberration. For doing so, we will use Project and we will use a sphere as phantom,[[/phantom.descrHere]] it is:


```

$ project -i project.param


```

This will produce an image called`g1ta00001.xmp`. To simulate the effect of the CTF you can use two programs: Fourierfilter or Microscope. The first one cannot take into account the effect of the background noise while the second can. However, you obtain the same image if you apply the microscope program as (Notice that this time you cannot get the CTF as a Fourier image.)


```

$ phantom_simulate_microscope -i g1ta00001.xmp -o corrupt.xmp -ctf ctf.ctfparam


```

Get the parameter file[[/project.paramHere]]. You can also apply coloured noise while simulating the CTF:


```

$ phantom_simulate_microscope -i g1ta00001.xmp -o corrupt.xmp -ctf ctf.ctfparam -noise 1 -after_ctf ctf.ctfparam


```

Finally, you can correct for the phase shift of the simulated image:


```

$ echo "corrupt.xmp ctf.ctfparam" > ctfdat.txt
$ ctf_correct_phase -ctfdat ctfdat.txt


```

--[[Main.AlfredoSolano]] - 17 Jan 2007


