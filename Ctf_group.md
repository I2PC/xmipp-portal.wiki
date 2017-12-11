

## ctf_group
### Purpose

This utility allows you to generate CTF (or defocus) groups from a single CTFdat file. (See [[Ctf_create_ctfdat]] on how to create such a file if you come from outside Xmipp). This program was designed to be used inside the automated protocol for projection matching refinement (see xmipp_protocols). The automated mode groups all images with absolute difference in CTF-values up to a given resolution below a given threshold (e.g. group al images together with absolute CTF differences smaller than 0.5 up to 15 Angstroms resolution). A complementary manual mode allows the use to then combine different groups or to split groups up even further.
### Usage


```

$ ctf_group


```

 __Parameters__

* `` The input selfile, containing all experimental images.
* `` The input CTFdat file with CTFparam files for each image in the input selfile. Note that this CTFdat file may contain more images than in the input selfile, but that every image in the input selfile should be present in the CTFdat file.
* ` [-o rootname"`ctf"] = Rootname for output files.
* `` Exclude anisotropic CTFs from groups
* `` Also output Wiener filter images
* ` [-pad <float`1>] = Padding factor for CTF and Wiener filter images
* ` [-wc <float`-1>]  = Wiener-filter constant (if < 0: use FREALIGN default)
* `` Use this option if the data were phase-flipped. in order to output Wiener filters for phase-flipped data



For the automated mode:

* ` [-error <float`0.5> ]  = Maximum allowed error
* ``  Resol. (in Ang) for error calculation (default=Nyquist)

For the manual mode:

* ``  1-column docfile with defocus values where to split the data. Note that the automated mode of this programs outputs a file like this for the automated grouping (called rootname+_group_split.doc), Edit this file to regroup in manual mode.


### Examples and notes

Using automated mode:


```

$ ctf_group -i my_images.sel -ctfdat my_ctfs.ctfdat -pad 1.5 -wiener  -phase_flipped -resol 15


```

Using manual mode (after manual editing of ctf_group_split.doc):


```

$ ctf_group  -i my_images.sel -ctfdat my_ctfs.ctfdat -pad 1.5 -wiener  -phase_flipped -split ctf_group_split.doc


```

--[[Main.SjorsScheres]] - 30 Jun 2008
