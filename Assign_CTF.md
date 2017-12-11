

## ctf_estimate_from_micrograph
### Purpose

This program allows you to estimate the CTF for each single particle projection. The estimation of the CTF is performed in two steps:

1 the power spectrum density (PSD) must be estimated    1 a theoretical model of the CTF is adjusted to the PSD.

This second step is performed by xmipp_ctf_estimate_from_psd but this program is seldom called directly by the user. Instead, this program is in charge of calling it with the right parameters. The estimation of the PSD can be performed either by periodogram averaging or by ARMA models (the size of the piece  on which the ARMA model is computed should be at least 10 times the order of the ARMA model). Periodogram averaging is a fast technique to estimate PSD. Its drawback is its noisy nature. On the other hand, ARMA models suffer less from noise, although they are much slower to compute.

The algorithmic details of the program can be seen at [http://biocomp.cnb.uam.es/~coss/Articulos/Sorzano2007a.pdf](http://biocomp.cnb.uam.es/~coss/Articulos/Sorzano2007a.pdf)

Depending on where the PSD is estimated we distinguish four working modes:

 __I. Micrograph based__

The micrograph is divided into overlapping pieces (with an overlapping factor of 50%, if the size of the micrograph is not a multiple of half the size of the piece, the last two pieces will overlap a few pixels more). A typical size of this pieces are 512x512 pixels. The PSD is estimated for each piece (this estimation in turn can be performed by averaging in subpieces). The PSD estimates of all pieces are averaged and, then, a CTF model is fitted. This results in a unique CTF for the whole micrograph. Use this working mode if the assumption of unique CTF is valid.

Assuming that the micrograph is named`[micrograph].raw`, this working mode will produce the following outputs:



* `[micrograph]_[PSDmode]avg.psd` PSD estimate for the whole micrograph
* `[micrograph]_[PSDmode]avg.ctfmodel` Image for easy comparison of the PSD estimate and the CTF model
* `[micrograph]_[PSDmode]avg.ctfparam` Parametric model of the CTF



`PSDmode` can be either`Periodogram` or`ARMA` depending on which PSD estimator is used.

__II. Region based__

The micrograph is divided into non-overlapping pieces (except for the last two which might have to overlap if the micrograph size is not a multiple of the piece size). A typical piece size is 512x512 pixels. The PSD is estimated for each piece and the corresponding CTF model fitted. This results in as many CTF models as pieces. Each particle is assigned the CTF model of the piece where it was located within the micrograph. This option is a compromise between speed to compute the CTF models and the accuracy of having a precise CTF model for each particle.

Assuming that the micrograph is named`[micrograph.raw]`, this working mode will produce the following outputs:



* `[micrograph]_[PSDmode][n].psd` PSD estimate for piece [n]
* `[micrograph]_[PSDmode][n].ctfmodel` Image for easy comparison of the PSD estimate and the CTF model
* `[micrograph]_[PSDmode][n].ctfparam` Parametric model of the CTF



[PSDmode] can be either`Periodogram` or`ARMA` depending on which PSD estimator is used. [n] is a number that goes from 1 to the total number of pieces in the micrograph.

__III. Particle based__

A piece (of typical size 512x512) is centered at the location of each particle. The PSD and CTF are estimated for each one of these pieces resulting in as many CTF models as particles. This working mode provides a precise knowledge of the CTF of each particle, at the cost of a high computational price.

Assuming that the particles are named`[particle_name].xmp`, for each particle the following files are produced:



* `[particle_name].psd` PSD estimate for the given particle
* `[particle_name].ctfmodel` Image for easy comparison of the PSD estimate and the CTF model
* `[particle_name].ctfparam` Parametric model of the CTF



__IV. Selfile based__

If you don't have a micrograph, but a set of images (in a selfile) coming from that micrograph. You can compute the PSD and the CTF as if you were working with the micrograph itself (that is, "micrograph based" mode). A single CTF will be produced for all images in the selfile.

Assuming that the selfile is called`[selfile].sel`, the following files will be produced:



* `[selfile].ctfdat` ctfdat file with the CTF for each particle (since there is a single CTF per micrograph, all lines in this file are the same)
* `[selfile]_[PSDmode]avg.psd` PSD estimate for the whole micrograph
* `[selfile]_[PSDmode]avg.ctfmodel` Image for easy comparison of the PSD estimate and the CTF model
* `[selfile]_[PSDmode]avg.ctfparam` Parametric model of the CTF



__For all working modes__

For all working modes, if a selfile with the particles of the micrograph and the corresponding positions within the micrograph are provided, a selfile of corresponding CTF models`.ctfparam` is returned. This file takes into account the working mode and produce the CTF list accordingly. Assuming that the particle selfile is named`[selfile].sel`, then the name of the output CTF selfile is`[selfile`].ctfdat.
### CTF correction

The correction of the CTF must be first done by[[CorrectPhase]] for correcting the phase. Then, the amplitude can be corrected using either IDR_ART or an unbalanced version of ART.
### Connection to [[Mark]] and [[Show]]

When the estimation of the CTF is done by regions, it can be nicely coupled to[[Mark]] in order to know from which regions particles should be picked. For doing so, you must provide the parameter file used for assign_CTF. Then, the micrograph as well as another window with the same micrograph shape showing the region-based CTFs will be shown. In this way, particles from regions where the CTF is too astigmatic, or badly defocused can be avoided. See the examples below to learn how to invoke it.

Show is also prepared to show`.ctfmodel` and`.psd` files (as well as selfiles of these types). Showing the CTF assignment is particularly useful to check whether we are satisfied with the assignment or not. Moreover, Show allows to recompute the CTF at those regions where the CTF fitting (second step of the CTF detection) failed. Show will visually allow you to better constraint the problem so that the CTF can be successfully be carried out.
### Recomputing the CTF

If the CTF estimation process went wrong you can recompute the CTF providing some manual information about the location of the Thon rings. This can be done by launching[[Mark]]ForMarkingTheMicrographWithASpecialParameterTelling[[Mark]] which is the CTF of that micrograph.

$ xmipp_mark -i micrograph.raw -ctf assign_CTF.prm

Note that assign_CTF.prm is the input file to ctf_estimate_from_micrograph, not its output.

You can find more information at[[EstimateTheCTF]]
### Usage


```

$ ctf_estimate_from_micrograph -i [parameters file]


```

__Parameters__

* `` File containing the real parameters to the program



__Parameters file__



* `` Any of the[[SpARMA]] parameters
* `` Any of the[[Adjust_CTF]] parameters
* `` Any of the CTF and CTFnoise parameters (see[[FourierFilter]], used as a starting point)
* ` reverse_endian`yes = Reverse the endian of the input micrograph.
  * Use this flag if you receive a message with`No convergence in 30 SVDCMP iterations`
* ` N_horizontal`[Xdim] = Size of the pieces into which the micrograph is split
* ` N_vertical`[ydim=xdim] = Size of the pieces into which the micrograph is split
* ` particle_horizontal`[Xdim=N_horizontal] = Size of the projection images for which the CTF is to be computed. The output .ctfmodel will be of this size.
* ` particle_vertical`[Ydim=N_vertical] = Size of the projection images for which the CTF is to be computed
* ` image`[micrograph filename] = Filename of the micrograph for which the CTF will be estimated. The micrograph must be in RAW format
* ` selfile`[selfile] = Selfile with the projection filenames coming from this micrograph. The projections themselves will not be used. An output selfile with the corresponding CTF of each particle will be returned.
* ` picked`[posfile] = This is the file with the positions of the centers of the corresponding projections as given by[[Mark]]. It is very important that there are as many positions as projection filenames in the selfile.
* ` compute_at_particle`yes = Estimate each CTF in a window centered on the selected particles . Positions are read from the`.pos` file. If this option is active the selfile of the`selfile` option must have the same number of entries as the`.pos` file
* ` micrograph_averaging`yes = The micrograph is always divided into pieces (either overlapping or not, depending on the working mode). Use this option to average all the PSD estimations of all pieces from the micrograph
* ` piece_averaging`yes
* ` Nside_piece`[N=5] = Defines the number of subpieces inside each piece
* ` periodogram`yes = Use this option to perform a periodogram estimation of the PSD instead of the ARMA
* ` dont_adjust_CTF`yes = Use this option to compute only the power spectra and not fitting the theoretical CTF. If this option is given, then the Adjust_CTF parameters are not needed
* ` bootstrapN`[N=-1] = Defines the number of bootstrap samples for estimating the CTF variance. Recommended number: 1000.


### Examples and notes

__I. Micrograph based__

The following command allows you to estimate the CTF in this mode


```

$ ctf_estimate_from_micrograph -i 1691_assign_CTF.prm


```

where`1691_assign_CTF.prm` is


```

# Assign CTF parameters
image=1691.raw
selfile=1691.raw.Common.sel
picked=1691.raw.Common.pos

N_horizontal=512
particle_horizontal=150
micrograph_averaging=yes
periodogram=yes

# CTF parameters
voltage=200
spherical_aberration=2
sampling_rate=3.27
defocusU=-5000


```

The key parameter in the previous file is`micrograph_averaging`yes=. Pieces will not be subdivided into subpieces since there will be enough data to average for the full micrograph. To look (and possibly recompute) the assignment you might use


```

$ xmipp_mark -i 1691.raw -ctf 1691_assign_CTF.prm


```

__II. Region based__

The following command allows you to estimate the CTF in this mode


```

$ ctf_estimate_from_micrograph -i 1691_assign_CTF.prm


```

where`1691_assign_CTF.prm` is


```

# Assign CTF parameters
image=1691.raw
selfile=1691.raw.Common.sel
picked=1691.raw.Common.pos

N_horizontal=512
particle_horizontal=150
piece_averaging=yes
periodogram=yes

# CTF parameters
voltage=200
spherical_aberration=2
sampling_rate=3.27
defocusU=-5000


```

Since, for each piece, a single PSD estimate will be too noisy, we will average 5x5 (Nside_piece x Nside_piece) overlapping pieces of size 205x205 (2*YSIZE(piece)/Nside_piece x 2*XSIZE(piece)/Nside_piece). To look (and possibly recompute) the assignment you might use


```

$ xmipp_mark -i 1691.raw -ctf 1691_assign_CTF.prm


```

__III. Particle based__

The following command allows you to estimate the CTF in this mode


```

$ ctf_estimate_from_micrograph -i 1691_assign_CTF.prm


```

where`1691_assign_CTF.prm` is


```

# Assign CTF parameters
image=1691.raw
selfile=1691.raw.Common.sel
picked=1691.raw.Common.pos

N_horizontal=512
particle_horizontal=150
piece_averaging=yes
compute_at_particle=yes
periodogram=yes

# CTF parameters
voltage=200
spherical_aberration=2
sampling_rate=3.27
defocusU=-5000


```

The key parameter this time is`compute_at_particle`yes=. Again, since for each piece a single PSD estimate will be too noisy, we will average 5x5 (Nside_piece x Nside_piece) overlapping pieces of size 205x205 (2*YSIZE(piece)/Nside_piece x 2*XSIZE(piece)/Nside_piece). To look (and possibly recompute) the assignment you might use


```

$ xmipp_show -ctfsel 1691.raw.Common.ctf.sel -assign 1691_assign_CTF.prm


```

__IV. Selfile based__

The following command allows you to estimate the CTF in this mode


```

$ ctf_estimate_from_micrograph -i 1691_assign_CTF.prm


```

where`1691_assign_CTF.prm` is


```

# Assign CTF parameters
selfile=1691.sel

N_horizontal=256
periodogram=yes

# CTF parameters
voltage=200
spherical_aberration=2
sampling_rate=3.27
defocusU=-5000


```

The key parameter this time is`selfile`1691.sel= without any`image`[micrograph]=. Again, since for each piece a single PSD estimate will be too noisy, we will average 5x5 (Nside_piece x Nside_piece) overlapping pieces of size 102x102 (2*YSIZE(piece)/Nside_piece x 2*XSIZE(piece)/Nside_piece). To look (and possibly recompute) the assignment you might use


```

$ xmipp_show -ctf 1691_Periodogramavg.ctfmodel -assign 1691_assign_CTF.prm


```

--[[Main.AlfredoSolano]] - 16 Jan 2007
