

# tomo_extract_subvolume


## Purpose

This program works closely together with the [[Ml_tomo]] program, which is used to align (and classify) a series of subtomograms. Now, if each subtomogram contains some sort of (pseudo-) symmetry,`tomo_extract_subvolume` can be used to extract subvolumes of the asymmetric parts of each subtomogram. The docfile that is output by this program orients each subvolume and its missing wedge in the correct orientation, so that it can be fed directly back into[[Ml_tomo]]. There, the sub-subtomograms can be further aligned and/or classified.
## Usage


```

$ ml_tomo ...


```

__Parameters__

* `` Input docfile with the aligned subtomograms
* `` X,Y,Z coordinates (in pixels) of the sub-subtomogram in the subtomogram average
* `` Size (in pixels) of the sub-subtomogram boxes.
* ` -o <rootname`subvolume> = Output rootname
* ` -sym <symmetry`c1> = (Pseudo-) Symmetry of the subtomograms
* ` -mindist <dist`1.> = Minimum distance (in pixels) to consider sub-subtomograms unique.


## Example

Perhaps an example make this clearer. Imagine we have N subtomograms of a virus particle and we have aligned them with respect to a reference structure (or we have aligned them in a reference-free manner). Then, suppose we are interested in the vertices of the virus: perhaps because we suspect that one of them is "special": e.g. it is a portal. All we have to do is:



1. Pass the docfile of the aligned subtomograms of the ml_tomo prgram
1. Find the x,y,z coordinates of one of the vertices in the average (reference) map
1. Pass the (pseudo) symmetry description of the virus (icosahedral, see[[Symmetries]])



The program will then extract all symmetry-related vertices in each of the N aligned subtomograms. Each icosahedral has 12 vertices, so if the x,y,z coordinates coincided with a vertex (with an accuracy given by the`-mindist` option, see below), then we will end up with 12*N sub-subtomograms. The sub-subtomograms are not rotated to avoid interpolation. Instead, the output docfile holds the correct orientations and translation for each of them to subsequently superimpose them in the[[Ml_tomo]]Program.AlsoTheMissingWedgesOfAllSub-subtomogramsWillBeTreatedCorrectlyInThisWay.Then,InThe[[ml_tomo]] program one could attempt to classify the 12*N vertices, in an attempt to "fish out" the N supposed portal structures.

The format of the input and output files is as described for the[[Ml_tomo]] program.

First, lets align our set of virus subtomograms (`images.sel`, with missing wedges defined in`images.doc` and`wedges.doc`, see[[Ml_tomo]] for details). We will use a known virus structure (`myreference.vol`) as reference and will use maximum cross-correlation (rather than maximum likelihood) to avoid problems with absolute greyscales and the standard deviation in the noise.


```

ml_tomo -i images.sel -doc images.doc -ref myreference.vol -o align/mltomo_10deg -missing wedges.doc -iter 1 -ang 10
ml_tomo -i images.sel -doc align/mltomo_10deg_it000001.doc -ref myreference.vol -o align/mltomo_5deg -missing wedges.doc -iter 1 -ang 5 -ang_search 20
ml_tomo -i images.sel -doc align/mltomo_5deg_it000001.doc -ref myreference.vol -o align/mltomo_2deg -missing wedges.doc -iter 1 -ang 2 -ang_search 8
ml_tomo -i images.sel -doc align/mltomo_2deg_it000001.doc -ref myreference.vol -o align/mltomo_1deg -missing wedges.doc -iter 1 -ang 1 -ang_search 3


```

Now, we will identify the x,y,z coordinates of the vertex in the reference structure (which has symmetry[[Symmetry#I3]]):`-center 0 0 59`. And we will extract 12 vertices (subvolumes) in boxes of size 12x12x12 pixels from each subtomogram in the data set:


```

 xmipp_extract_subvolume -doc align/mltomo_1deg_it000001.doc -center 0 0 59 -size 21 -sym i3 -o vertices


```

This has generated subvolumes in the same directory as the original subtomograms. For each subtomogram 12 subvolumes, which are named in the same way as the original subtomograms, but ending in =_sub000001.vol= etc. The orientations and translations are in a file called`vertices.doc`, the selection file is called`vertices.sel`. These files are already in the correct format for the[[Ml_tomo]]Program.Therefore,ClassifyingTheVerticesInto4ClassesUsingMLIsNowStraightforward(see[[ml_tomo]] for details again):


```

ml_tomo -i vertices.sel -doc vertices.doc -dont_align -keep_angles -missing wedges.doc -nref 4 -reg0 5 -iter 25


```

Note that the whole functionality of[[Ml_tomo]] can be employed on the sub-subtomograms: alignment, classification, local angular searches, symmetry, etc. For example, in case of the vertices, on could apply`-sym c5`, and/or one could allow the vertices to re-orient slightly (with respect to the i3 symmetry) by using`-ang 5 ang_search 15`.
## USER's COMMENTS



--[[Main.SjorsScheres]] - 30 Apr 2010
