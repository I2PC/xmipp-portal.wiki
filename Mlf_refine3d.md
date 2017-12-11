

## mlf_refine3d
### Purpose

This utility allows to separate structurally heterogeneous data sets into homogeneous classes by a multi-reference 3D angular refinement, using a maximum-likelihood target function in Fourier Space (MLF). The mathematical details behind this approach are explained in detail in


```

Scheres et al. (2007) Structure, 15, 1167-1177


```

 __Please cite this paper if this program is of use to you!__

This program is run in a very similar way as the ml_refine3d program. Please refer to the [[MLrefine3D]] help page for a listing of all their common options and a description of the output files. A parallel version of this program has been implemented in [[mpi_mlf_refine3d]], which is similar to the [[Mpi_MLrefine3D]] program.
### Important Notes

Before using this program, please read the very important [[NoteOnCtfGroups]] and [[NoteOnMlfConvergenceBehaviour]].
### Usage


```

$ mlf_refine3d ...


```

 __ml_refine3d parameters__ (follow [[MLrefine3D]] for a listing of all ml_refine3d parameters)

 __MLF-specific parameters__

* `` A two-column ASCII file with the image names as in the input selfile and the corresponding CTF-parameter filenames of each image. Note that the input selfile may be a subset of the images in the CTFdat file, but that the CTFdat file should contain all images in the input selfile, and their names should be exactly the same. Also read the important[[NoteOnCtfGroups]]
* OR:`` Instead of giving the CTF parameters via the`-ctfdat` option, one may choose to ignore CTFs by giving this option.
* ` -search_shift [double`3] = The integrations over the origin offsets are limited to + or - this value in the X and Y directions.
* `` Use this flag to multiply all estimated spectral SNRs by a factor (between 0 and 1!). This may be useful in cases with few or very noisy images, in order to prevent over-estimation if the SNR at higher frequencies.
* `` By default, the images are assumed to be phase-flipped. Use this flag for unflipped images.
* `` If providing references using the -ref option, they are assumed to be CTF-corrected. Use this flag if they are not CTF-corrected.
* ` -low [Ang`999] = Exclude the lowest resolution Fourier pixels from the probability calculations.
* ` -high [Ang`0] = Exclude the highest resolution Fourier pixels from the probability calculations in any iteration.
* ` -ini_high [Ang`0] = Exclude the highest resolution Fourier pixels from the probability calculations in the first iteration.
* ` -pixel_size [Ang`1] = Only for the`-no_ctf` option, give the pixel size in Angstroms.


### Examples and notes
#### Separate a data set into 3 classes



1. Correct the absolute greyscale of the initial reference volume (if necessary, see the[[MLrefine3D]] page):<br>`xmipp_angular_projection_matching -vol bad_greyscale.vol -i experimental_images.sel -sam 15` <br>`xmipp_reconstruct_wbp -i  experimental_images.sel -threshold 0.02 -o good_greyscale.vol` <br> Note that the angular sampling (`-sam 15` degrees) can be quite coarse, as we will typically low-pass filter the resulting map anyway.<br><br>
1. Low-pass filter the greyscale-corrected initial reference:<br>`xmipp_fourier_filter -i good_greyscale.vol -o filtered_reference.vol -low_pass 80 -sampling 5.6` <br> Here we low-pass filter at 80 Angstroms (`-low_pass 80`), and the pixel size (`-sampling`) is 5.6 Angstroms.<br><br>
1. create three random subsets:<br>`selfile_split -i experimental_all.sel -n 3 -o experimental_subset` <br><br>
1. perform a single iteration of mlf_refine3d for each of the three subsets, using the low-pass filtered map as a single reference:<br>`mlf_refine3d -i experimental_subset_1.sel -vol filtered_reference.vol -iter 1 -o split1 -ctfdat all_images.ctfdat -high 80 -ctf_affected_refs` <br>`mlf_refine3d -i experimental_subset_2.sel -vol filtered_reference.vol -iter 1 -o split2 -ctfdat all_images.ctfdat -high 80 -ctf_affected_refs` <br>`mlf_refine3d -i experimental_subset_3.sel -vol filtered_reference.vol -iter 1 -o split3 -ctfdat all_images.ctfdat -high 80 -ctf_affected_refs` <br> Here`all_images.ctfdat` is a CTFdat file as explained above, and`-high 80` means that all frequencies above 80 Angstroms will be ignored. They were filtered away from the reference anyway and this speeds up things enormously. The optional parameter`-ctf_affected_refs` indicates that the reference map was NOT CTF-amplitude corrected. (This will often be the case if the map did not come from the mlf_refine3d program itself.)<br><br>
1. perform the actual[[MLF3D]]-classification:<br>`selfile_create "split?_it00001.vol" > three_seeds.sel` <br>`mlf_refine3d -i experimental_all.sel -vol three_seeds.sel -iter 25 -o mlf3d -ctfdat  all_images.ctfdat -high 25` <br> Here`-high 25` means we will ignore all frequencies above 25 Angstroms. This speeds things up quite a lot, although the optimal value clearly depends on your data.<br><br>



Note that many of the output files of the mlf_refine3d program are the same ones as described for the [[mlf_align2d]] program (selfiles with classified particles, logfiles, images for the refined reference library, etc.) and for the[[Art]] program (hist-files, volumes in voxels and basis funstions).

--[[Main.SjorsScheres]] - 10 Sep 2007
