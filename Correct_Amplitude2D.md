

## ctf_correct_amplitude2d
### Purpose

This utility allows you to correct the amplitude of a CTF on projections. The CTF must be supplied as a CTF description file (`.ctfparam`). The algorithm used is Van Cittert's iterative restoration (See Biemond, J., Lagendijk, R. L. & Mersereau, R. M. Iterative methods for image deblurring Proc. of the IEEE, 1990, 78, 856-882; ) For applying this algorithm, the images must not be previously corrected for the phase.

This program rewrites the input images. If you want to preserve them, please, make a copy of them before calling this program.
### Usage


```

$ ctf_correct_phase


```

__Parameters__

* `` The ctfdat file is a two column file whose first column is the name of the particle (it is rewritten) and the second column is the name of the corresponding CTF to correct as given in the`.ctfparam` format.
* ` -relax [beta`1] = Relaxation factor
* ` -iterations [iter`300] = Number of iterations


### Examples and notes

Correcting the amplitude of a single image


```

$ ctf_correct_amplitude2d -ctfdat CTFdat.txt


```

--[[Main.CoSS]] - 19 Aug 2008

* Ideal projections (CTF corrected images should look like these ones): <br /><img src="images/Correct_Amplitude2D/ideal_projections.gif"/>





* CTF affected projections: <br /><img src="images/Correct_Amplitude2D/CTF_affected_projections.gif"/>





* CTF corrected projections: <br /><img src="images/Correct_Amplitude2D/CTF_corrected_projections.gif"/>




