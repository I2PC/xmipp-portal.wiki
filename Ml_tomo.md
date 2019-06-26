

# ml_tomo


## Purpose

This utility allows to align and classify 3D images with missing data regions in Fourier space, e.g. subtomograms or RCT reconstructions, by a 3D multi-reference refinement based on a maximum-likelihood (ML) target function. For several cases, this method has been shown to be able to both align and classify in a completely __reference-free__ manner, by starting from random assignments of the orientations and classes. The mathematical details behind this approach are explained in detail in


```

Scheres et al. (2009) Structure, 17, 1563-1572


```

 __Please cite this paper if this program is of use to you!__

There also exists a standardized python script &nbsp;<a href="http://newxmipp.svn.sourceforge.net/viewvc/newxmipp/trunk/xmipp/applications/scripts/protocols/protocol__mltomo.py">xmipp_protocol__mltomo.py</a> for this program. Thereby, rather than executing the command line options explained below, the user can submit his jobs through a convenient GUI in the [[GettingStartedWithProtocols]], although we still recommend reading this page carefully in order to fully understand the options given in the protocol. Note that this protocol is available from the main xmipp_protocols setup window by pressing the "Additional protocols" button.)
## Usage


```

$ ml_tomo ...


```

 __Parameters__

* `-i` Selfile with input images
* `-ref <selfile/image>` __OR__ `-nref [init]` Selfile with initial reference images / single reference image OR number of reference images. The latter will automatically generate`nref` references by averaging over`nref` equally-sized random subsets of the input selfile in random orientations.
* ` -o <rootname=mltomo>` Rootname for all output files
* `-doc`  Docfile with orientations and missing data regions for all particles (see[[#ImageDocFileFormat]])
* `-missing` Docfile with missing data region definitions (see[[#MissingDocFileFormat]])
* `-maxCC` Use constrained cross-correlation and weighted averaging instead of ML (This is useful for external references)
* `-ang <float=10>` Angular sampling rate (in degrees)
* `-ang_search` Angular search range around orientations from docfile (by default, exhaustive searches are performed)
* `-dont_limit_rotrange` Keep rot angle searches exhaustive (when using -ang_search)
* `-limit_trans <float=-1>` Maximum allowed shifts (negative value means no restriction)
* `-reg0 <float=0.>` Initial regularization parameters (in N/K^2)
* `-regF <float=0.>` Final regularization parameters (in N/K^2)
* `-reg_steps <int=5>` Number of iterations in which the regularization is changed from reg0 to regF
* `-dont_rotate` Keep rotations from docfile fixed, only translate and classify
* `-dont_align` Keep rotations and translations from docfile fixed, only classify
* `-only_average` Keep rotations, translations and classes from docfile fixed, only output weighted averages
* `-sym <symgroup=c1>` Symmetry group
* `-iter <N=25>` Number of iterations to perform
* `-keep_angles` Keep transformations from docfile (otherwise start from random)
* `-perturb` Apply random perturbations to angular sampling in each iteration
* `-dim` Use downscaled (in fourier space) images of this size
* `-maxres <float=0.5>` Maximum resolution (in pixel^-1) to use
* `-thr <int=1>` Number of shared-memory threads to use in parallel
* `-more_options` Show all possible input parameters

Additional options:

* `-impute_iter <int=1>` Number of iterations for inner imputation loop
* `-iter <int=100>` Maximum number of iterations to perform
* `-istart` Number of initial iteration
* `-noise <float=1>` Expected standard deviation for pixel noise
* `-offset <float=3>` Expected standard deviation for origin offset [pix]
* `-frac <docfile="">` Docfile with expected model fractions (defaulteven distr.)
* `-restart` Restart a run with all parameters as in the logfile
* `-fix_sigma_noise` Do not re-estimate the standard deviation in the pixel noise
* `-fix_sigma_offset` Do not re-estimate the standard deviation in the origin offsets
* `-fix_fractions` Do not re-estimate the model fractions
* `-eps <float=5e-5>` Stopping criterium
* `-pixel_size <float=1>` Pixel size (in Anstrom) for resolution in FSC plots
* `-tilt0 <float=-91.>` Limit tilt angle search from tilt0 to tiltF (in degrees)
* `-tiltF <float=91.>` Limit tilt angle search from tilt0 to tiltF (in degrees)
* `-mask` Mask particles; only valid in combination with -dont_align
* `-dont_impute` Use weighted averaging, rather than imputation
* `-noimp_threshold <float=1>` Threshold to avoid division by zero for weighted averaging
* `-adjust_spectra` Experimental: equalize power spectra of all tilt-series


## Input file formats


### 

The same type of document file with parameters for every experimental image is used for input and for output of the program. Note that the imput docfile may contain more images than the input selfile, but every image in the input selfile should be present in the input docfile. The format of these files is as follows:


```

 ; IMAGENAME
 1 10 rot tilt psi xoff yoff zoff class missingregion Pmax dLL
 ; IMAGENAME
 2 10 rot tilt psi xoff yoff zoff class missingregion Pmax dLL
; IMAGENAME
 3 10 rot tilt psi xoff yoff zoff class missingregion Pmax dLL
etc


```

where:

* `IMAGENAME` is the filename of the image whose parameters are on the dataline below
* `rot`,`tilt`,`psi` are the Euler angles according to[[Conventions]], also see the[[#ConVention]].
* `xoff`,`yoff`,`zoff` are the translations according to[[Conventions]], also see the[[#ConVention]].
* `class` is the number of the corresponding class (from 1 to K)
* `missingregion` is the number of the corresponding missing region entry in the[[#MissingDocFileFormat]].
* `Pmax` is the height of the maximum of the (normalized) probability distribution. (Pmax=1 means delta functions, small Pmax values mean broad distributions)
* `dLL` is the contribution to the log-likelihood function for this image. The larger this value the better the image fits to the model.

If one has images with missing data regions, the use of the`-doc` option is obligatory to define which data region corresponds to each image. The input angles, translations and classes are usually not known. As one often starts from random angular assignments and/or one uses exhaustive searches, in the input docfile these parameters can be put to zero. A fast shell command to make such an initial "empty" docfile (starting from the selfile) could be:


```

cat images.sel |awk '{i++; print " ;", $1; print i,"10  0 0 0 0 0 0 0 1 0 0"}'> images.doc


```

Note that this command puts a 1 for all missing region numbers. Edit the resulting docfile, or use similar commands on several selfiles if more than one different missing data region is present in the data set.


### 

The format of the docfile to define missing data regions is as follows:


```

 ; Wedgeinfo
 ; DATAREGIONNAME
1 DATALINE
 ; DATAREGIONNAME
2 DATALINE
 ; DATAREGIONNAME
3 DATALINE
etc


```

Here`DATAREGIONNAME` can be one of the following:

* `wedge_y` for a missing wedge where the tilt axis is along Y,
* `wedge_x` for a missing wedge where the tilt axis is along X,
* `pyramid` for a missing pyramid where the tilt axes are along Y and X,
* `cone` for a missing cone (pointing along Z)



Each type of missing data region has its own possible`DATALINE`

* For`wedge_y` and`wedge_x` use:`i 2 min_tilt_angle max_tilt_angle`
* For`pyramid` use:`i 4 min_tilt_angle_Y max_tilt_angle_Y min_tilt_angle_X max_tilt_angle_X`
* For`cone` use:`i 1 max_tilt_angle`



Note that the first number on each data line is a counter that goes from 1 to the number of entries in the docfile. The second number is the number of entries that are present on that data line (2 for`wedge_y` and`wedge_x`; 4 for`pyramid`; and 1 for`cone`).
#### Examples of possible document files with parameters for missing data regions are as follows:



* For subtomogram averaging from micrographs with different missing wedges and pyramids, one would use something like:




```

 ; Wedgeinfo
 ; wedge_y
1 2 -65. 65.
 ; wedge_y
2 2 -65. 60.
 ; pyramid
3 4 -65. 60. -60. 65.


```



* A docfile for a typical random conical tilt expertiment would only have one entry:




```

 ; Wedgeinfo
 ; cone
1 1 55.


```
## Output files

The program will output reference maps called`rootname_it??????_ref??????.vol` for every iteration and every reference, along with the sum of the missing wedges for the references in files called`rootname_it??????_wedge??????.vol`. Selfiles called`rootname_it??????_ref??????.sel` will contain the subsets of particles (i.e. the classes) that have their highest probability to belong to that particular reference. Furthermore, for every iteration a logfile called`rootname_it??????.log` and a document file called`rootname_it??????.doc` are written. The format of the latter two files is described below.
### Logfile format

The logfiles are actually Xmipp-style document files, with the following fixed format:


```

 ; ml_tomo-logfile: Number of images=       19 LL=     -2576891.25 <Pmax/sumP>=    0.96534
 ; -noise   1.26967811584 -offset   8.70217609406 -istart 2
 ; -i a2v.sel -doc images.doc -o MLtomo/run1_align/nref1_5.0deg -iter 3 -maxres 0.45 -missing wedges.doc -dim 64 -ang 5 -nref 2 -reg0 5 -reg_steps 5
 ; columns: model fraction (1); 1000x signal change (2);
 ; MLtomo/run1_align/nref1_5.0deg_it000001_ref000001.vol
    1 2     0.51000  477.32580
 ; MLtomo/run1_align/nref1_5.0deg_it000001_ref000002.vol
    2 2     0.49000  372.15630


```

In the first line,`LL` is the total log-likelihood. This value should increase during the optimization process.`<Pmax/sumP>` is the average over all images of the Pmax/sumP-value (also output for each image seprarately in the docfile). The Pmax/sumP-value for each experimental image is the maximum probability divided by the sum of all probabilities (for all rotations, translations and references). If this value approaches 1, then almost all probability weights are assigned to a single transformation and reference, and thus the difference between the ML and LSQ target functions disappears.

In the second line,`noise`is the re-estimated value for the std.dev. in the noise in the pixel values,`offset` the re-estimated std.dev. in the origin offsets, and`istart` the next iteration number.

The third line of the logfile contains all command line arguments that were given to run this program.

The fourth line is a comment explaining the structure of the rest of the file: For each reference image (filename as a comment on the line above), a document line with the re-estimated model fraction and 1000x the relative signal change are given, respectively. If for all references the relative signal change drops below eps (default= 5e-5), then the calculation is stopped.

The specific structure of this logfile allows using it as`-frac` argument, OR for restarting a run that has ended too soon. The syntax for restarting a run would be:


```

xmipp_ml_tomo -restart mltomo_it00002.log


```

Any argument given on the second line will overrule arguments given on the third line of the logfile. So the maximum number of iterations to be performed could be increased by setting`-iter 200` on the second line.
### Docfile format

Also the docfiles are Xmipp-style document files. They have the following fixed format:


```

 ; Headerinfo columns: rot (1), tilt (2), psi (3), Xoff (4), Yoff (5), Zoff (6), Ref (7), Wedge (8), Pmax/sumP (9), LL (10)
 ; particle_1.nor
    1 10  179.55389   24.91311    2.71744   -8.81538  -11.75385   -8.81538    1.00000    1.00000    0.98952 -135354.60938
 ; particle_2.nor
    2 10  169.21544   27.18184  -62.48535   -2.93846   -2.93846   -0.00000    1.00000    1.00000    1.00000 -133668.50000
 ; particle_3.nor
    3 10  179.56200   20.03350   72.70996    2.93846   -5.87692  -11.75385    1.00000    1.00000    1.00000 -135411.54688


```

Apart from the first line, which is a header explaining the contents of the file, each particle has a comment line entry with its filename and a spider-like document dataline with the corresponding information for that particle. For every particle the 3 optimal Euler angles rot, tilt and psi are given, then the 3 translations in x, y and z, followed by the number of the optimal reference (i.e. the class assignment), the value of Pmax/sumP as described above and the contribution of this particle to the log-likelihood function. The latter value is comparable to the cross-correlation coefficient in maxCC approaches. Values closer to zero mean particles that fit better with the model.

This docfile allows to apply the optimal 3D orientations to each of the individual particles. For this, one should first apply the translation and then the rotation. The following automated csh script will do this for all particles in a docfile:


```
 
#!/bin/csh -f
set doc=$1
set oext=$2
set tot=`wc -l $doc | awk  '{print $1}'`
set cc=`grep eader $doc| wc -l | awk  '{print $1}'`
set nr = $cc
while ($nr < $tot)
  @ nr = $nr + 1
  set line=`head -${nr} ${doc}|tail -1`
  set name=`echo $line |awk -F";" '{print $NF}'`
  set out=`echo ${name}.${oext}`
  @ nr = $nr + 1
  set line=`head -${nr} ${doc}|tail -1`
  xmipp_shift -i ${name} -o ${out} -shift "[$line[6],$line[7],$line[8]]"
  xmipp_rotate -i ${out} -dont_wrap -euler $line[3] $line[4] $line[5]
end


```

This script should be run from the same directory as from where the mltomo program was launched (so that the relative filenames in the docfile point to the correct files). If one saves this script as`apply_geo.csh` and makes it executable, the syntaxis for running it would be:


```

./apply_geo.csh MLtomo/run1/mltomo_it000010.doc app


```

This would create a copy of each aligned sub-tomogram with an additional extension`.app`.
## Examples and notes
### Reference-free alignment of a single class with increasingly fine angular samplings

In total 25 iterations will be performed. The run is started from a weighted average structure obtained from random orientations of all particles (i.e. probably some sort of blob). Initially, 15 iterations with an angular sampling of 15 degrees and exhaustive searches, then 5 iterations with an angular sampling of 10 degrees and search ranges of 50 degrees, and finally a sampling of 5 degrees and search ranges of 25 degrees. In the first run, small images (of size 32x32x32) are used to speed up the computationally expensive exhaustive searches. In the next runs the full-sized images are used, but the maximum resolution taken into account is limited to 0.35 pixel^-1. In all runs, the angular samplings will be perturbed by a different random rotation in each iteration.


```

mkdir run1_align
ml_tomo -i images.sel -o run1_align/nref1_15deg -nref 1 -doc images.doc -missing wedges.doc -iter 15 -ang 15 -dim 32 -perturb
ml_tomo -i images.sel -o run1_align/nref1_10deg -nref 1 -doc run1_align/nref1_15deg_it000015.doc -keep_angles -missing wedges.doc -iter 5 -ang 10 -ang_search 50 -maxres 0.35 -perturb
ml_tomo -i images.sel -o run1_align/nref1_5deg -nref 1 -doc run1_align/nref1_10deg_it000005.doc -keep_angles -missing wedges.doc -iter 5 -ang 5 -ang_search 25 -maxres 0.35 -perturb


```
### Classification into 3 classes after the images have already been aligned against a single reference

In this example, the aligned data set from the previous example is divided into three classes. The angles from the previous iteration are kept in the initial reference generation, so that the three initial references will be aligned. Then, local angular searches around these angles are performed, so that the particles may re-adjust their orientation as the references improve due to the classification into distinct classes. This is done in two stages, one with an initial coarser sampling and larger search range, and a second one with finer sampling and a more limited search range. To prevent getting stuck in local minima in the early stages of the classification, a regularization is applied in the first run that imposes similarity on the three references during the first five iterations.


```

ml_tomo -i images.sel -o run2_3classes/nref3_10deg  -nref 3 -doc run1_align/nref1_5deg_it000005.doc -keep_angles -missing wedges.doc -iter 20 -ang 10 -ang_search 50 -maxres 0.35 -perturb -reg0 5 -regF 0 -reg_steps 5
ml_tomo -i images.sel -o run2_3classes/nref3_5deg -nref 3 -doc run2_3classes/nref3_10deg_it000020.doc -keep_angles -missing wedges.doc -iter 5 -ang 5 -ang_search 25 -maxres 0.35 -perturb


```

Note that a MUCH faster classification may be obtained by keeping the angles completely fixed and only perform a separation into classes. This will only work if the orientations are not (much) affected by the alignment against the single consensus average. In this case, one also has the option to provide a mask (1=to be classified, 0=to be ignored) to focus the classification on an interesting area in the images (not tested extensively yet). The syntaxis would be:


```

ml_tomo -i images.sel -o run2_3classes/nref3_noalign  -nref 3 -doc run1_align/nref1_5deg_it000005.doc -keep_angles -missing wedges.doc -iter 20 -dont_align -maxres 0.35 -reg0 5 -regF 0 -reg_steps 5 -mask interesting.msk 


```
### Simultaneously align and classify a data set into 3 classes

In the two examples above, the images were first aligned in a reference-free manner using a single class and then classified into three classes. This process may be combined in a single run by using a three-reference refinement where both the initial class assignments and the initial orientation assignments are random. Again, to speed up the process, small images and relatively coarse angular samplings are used. As explained above, subsequent runs may be performed with finer angular samplings, bigger images etc.


```

ml_tomo -i images.sel -o run3_3classes/nref3_15deg -nref 3 -doc images.doc -missing wedges.doc -iter 25 -ang 15 -dim 32 -perturb -reg0 5 -regF 0 -reg_steps 5


```
### Alignment against an external reference with increasingly fine angular samplings

Because the Gaussian distributions inside the ML calculations use squared residuals as distance metric, they are highly sensitive to the absolute intensities in the reference. As long as your reference comes from the same data set you want to align (e.g. from the reference-free protocols mentioned above) this is not a problem. However, often we have an external reference structure that is not on the correct intensity (or grey) scale. In that case it is better to use a constrained cross-correlation coefficient (which is normalized and therefore invariant to the intensity scale). In the example below the same reference is used in three subsequent runs. This reference is assumed to be a nice one (e.g. from the EMDB or PDB) and only the angular sampling is gradually decreased.


```

ml_tomo -i images.sel -o run4_extref/15deg -ref myreference.vol -doc images.doc -missing wedges.doc -iter 1 -ang 15 
ml_tomo -i images.sel -o run4_extref/7deg -ref myreference.vol -doc run4_extref/15deg_it000001.doc -missing wedges.doc -iter 1 -ang 7 -ang_search 20
ml_tomo -i images.sel -o run4_extref/3deg -ref myreference.vol -doc run4_extref/7deg_it000001.doc -missing wedges.doc -iter 1 -ang 3 -ang_search 10


```
## F.A.Q.

__1. How should I prepare my data?__



* As with all Xmipp programs, your images should be in single-file Spider (3D) format. And you should have a Spider-like selection file with the names of all images. You can use the[[Spi22ccp4]] and[[Spi22em]] programs to convert to/from the commonly used CCP4 (MRC) and EM (TOM Toolbox) formats. Note that it is not necessary to downscale your images (to obtain faster results), as this can be done internally with`-dim` option of the program.





* Any density that is not related to the molecule you want to average will bother with your alignment, and probably even more with your classification. Therefore, try to avoid images with strong densities for gold particles, neighbouring molecules or other artifacts. Note that masking these densities out may lead to under-estimation in the standard deviation of the noise, which is usually a bad thing to do in ML-restimation. Therefore, windowing your particles more tightly may be a better option, although extensive testing on this issue has not yet been performed.





* The probability calculations (i.e. the similarity measures) are based on squared differences between the reference and the experimental images. This makes them highly sensitive to differences in grey-scale intensity of background mean. Therefore, normalization of your input data is important. One can use the[[Normalize]] program, with the`-vol` option to set the average to zero and the standard deviation to one for each image. Alternatively, one can do this within a binary mask (1=protein, 0=solvent) using the following script:




```

#!/bin/csh -f
#
#
set volin = $1
set mask = $2
set volout = $3
if ( $# == 3 ) then
 set avesig=`xmipp_statistics -i $volin -mask $mask | tail -1|awk '{print $6,$8}'`
 echo $avesig
 xmipp_operate -i $volin -minus $avesig[1] -o $volout
 xmipp_operate -i $volout -divide  $avesig[2] -o $volout
else
  echo "Usage: normalize_within_mask Vin mask Vout"
endif


```

__2. What is the convention of the Euler angles and translations?__

All input and output angles and translations are to transform the experimental images onto the reference structure(s). First the translations in x, y and z are applied, and then the rotation is applied (both according to[[Conventions]]).

Note that one can convert these transformations to other conventions. For example, Julio Ortiz (Martinsried) figured out the following convention to TOM Toolbox.


```

phi_tom = 90 - rot_xmipp
psi_tom = 270 - psi_xmipp
theta_tom = tilt_xmipp
xoff_tom = xoff_xmipp 
yoff_tom = yoff_xmipp 
zoff_tom = zoff_xmipp 


```

But then, the transformation in TOM is used to bring the reference onto the experimental images, so that the order of the angles must be changed and the origin offsets should be inverted:


```

phi_tom_b = -psi_tom
theta_tom_b = -theta_tom
psi_tom_b = -phi_tom
xoff_tom = -xoff_tom
yoff_tom = -yoff_tom
zoff_tom = -zoff_tom


```

--[[Main.SjorsScheres]] - 12 Aug 2009
