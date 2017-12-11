

## foms_evaluate ()
### Purpose

This program allows you to evaluate reconstructions against its phantom. Up to 27 different FOMs are calculated. You can evaluate a volume series, at the end this program also shows you all FOMs in all volumes and returns the mean and standard deviation of the FOMs. See Are_different for comparing different FOMs. In the case of a density valued phantom very few FOMs can be computed, the rest are set to -1.
### Usage


```

$ foms_evaluate ...


```

 __Parameters__

* ``__OR__`` The phantom can be either a Xmipp voxel volume or a mathemathical description, the reconstruction must be a Xmipp voxel volume. In case a selfile is given it must contain all reconstructions which are to be evaluated. The phantoms are automatically computed by substituting the last extension of the reconstruction filename by`.descr`
* `mass`99] = Leave out this percentage of mass in the slice histograms. This is used to avoid the background to dominate each slice histogram
* ` -R [r`0] = Voxels outside a sphere of this radius and centered in the middle of the volume will not be taken into account in any measure. If the radius is 0 then no mask is applied
* `` If a surface mask has been applied during the reconstruction, you can use this option to evaluate the reconstructed volume without taking into account those voxels outside the mask. It must be binary volumetric mask
* ``__OR__``__OR__``__OR__```` Directional FOMs are measured along this direction which is specified by two Euler angles (remember that`Z` axis is`[rot`0, tilt=0]=,`X` axis is`[rot`0, tilt=90]= and`Y` axis is`[rot`90, tilt=90]=) or the corresponding letter to that axis (`X` or`Y` or`Z`). By default`Z` axis is taken
* ``__OR__` -back_factor [factor`1.25] = If this option is not given the background of the features is supposed to be the same feature enlarged by 1.25. With this option the background will be a sphere of the given radius, or the enlarging factor may be changed
* `` -save_maps = Save different volume maps:
  * `[fn_root]_eval_blurring_map.vol` volume used by scblFOM
  * `[fn_root]_eval_appearing_map.vol` volume used by scapFOM
  * `[fn_root]_eval_absolute_map.vol` absolute difference map
  * `[fn_root]_eval_difference_map.vol` difference map
  * `[fn_root]_eval_distance_map.vol` distance to border map
  * `[fn_root]_eval_label.vol` labels of each voxel
  * `[fn_root]_eval_phantom.vol` phantom used for the evaluation
  * `[fn_root]_eval_quadratic_map.vol` squared difference map
* `` Show values in the features
* `` Show more information during calculations. Some files are generated:
  * `[fn_root]_eval_radon.plot` Radon Transform along the selected direction
  * `[fn_root]_eval_shape.plot` density profile versus distance to border plot
* `` Save involved histograms:
  * `[fn_root]_eval_histog.plot` histogram of inside and outside the feature. Used by hsdtFOM
  * `[fn_root]_eval_slice_histog.img` image with the histograms by slices
* ``  Only compute the structural consistency FOMs excluding those related with Radon Transforms or distance maps. This option is much quicker than the normal evaluation


### Examples and notes

Compare two volumes, showing as much information as possible


```

$ foms_evaluate -p g0ta.descr -r g0ta.vol -R 24 -show_process -save_histograms -save_maps


```

and the output would be something of the like


```

Evaluating parameters ----------------------
Phantom        : g0taexp01.descr
Reconstruction : g0taexp01.vol
Percent mass   : 99
RSrot          : 0
RStilt         : 0
Global radius  : 24
Back mode      : 1
Back radius    : 0
Back factor    : 1.5
Tell           : 13
Be careful!!!, volumes with different sizes
Phantom:        64 x 64 x 64
Reconstruction: 65 x 65 x 65
Cutting to common size 64 x 64 x 64
   Selected feature: whole volume
   L2_error:         0.00429297
   L1_error:         0.0861911
   phantom average:  0.0324935
   recons average:   0.0827968
   phantom stddev:   0.172186
   recons stddev:    0.0800923
   phantom range:    [0,1]
   recons range:     [0.0212273,0.597497]

   Selected feature: background
   L2_error:         0.00185233
   L1_error:         0.0708095
   phantom average:  0
   recons average:   0.0708095
   phantom stddev:   0
   recons stddev:    0.0489422
   phantom range:    [0,1.17549e-38]
   recons range:     [0.0212273,0.519163]

   Selected feature: 1
   L2_error:         0.0833394
   L1_error:         0.571492
   phantom average:  1
   recons average:   0.428508
   phantom stddev:   0
   recons stddev:    0.0821844
   phantom range:    [1,1]
   recons range:     [0.248263,0.597497]

Foreground Feature --------
   Type:        dcy
   Add_Assign:  +
   Density:     1
   Center:           -1.28 0.43000001       1.34 
   Radius: 7.22
   Height: 5.6
   Separ.: 4.1
   Rot:    0
   Tilt:   0
   Psi:    0
Background Feature --------
   Type:        dcy
   Add_Assign:  +
   Density:     1
   Center:           -1.28 0.43000001       1.34 
   Radius: 10.83
   Height: 8.4
   Separ.: -1.5
   Rot:    0
   Tilt:   0
   Psi:    0
Inner  foreground Feature --------
   Type:        dcy
   Add_Assign:  +
   Density:     1
   Center:           -1.28 0.43000001       1.34 
   Radius: 2.40667
   Height: 1.86667
   Separ.: 11.5667
   Rot:    0
   Tilt:   0
   Psi:    0
Middle foreground Feature --------
   Type:        dcy
   Add_Assign:  +
   Density:     1
   Center:           -1.28 0.43000001       1.34 
   Radius: 4.81333
   Height: 3.73333
   Separ.: 7.83333
   Rot:    0
   Tilt:   0
   Psi:    0
   Selected feature: 1
      Inner Foreground
         phantom avg():  1.00000   var():  0.00000
         recons  avg():  0.50958   var():  0.00122
         Number of voxels: 92
      Outer Foreground
         phantom avg():  1.00000   var():  0.00000
         recons  avg():  0.40057   var():  0.00532
         Number of voxels: 1227
      Background
         phantom avg():  0.00000   var():  0.00000
         recons  avg():  0.20335   var():  0.00934
         Number of voxels: 3213
      Inner-Background Separability
         z(phantom):     -1.00000 confidence: 1.0000000
         z(recons) :     76.03617 confidence: 1.0000000
      Border Separability
         z(phantom):     -1.00000 confidence: 1.0000000
         z(recons) :     73.30195 confidence: 0.0000000
      Old Hot spot detectability
         z(phantom):       inf
         z(recons):  30.33877
      Vertical resoulution
         p1.avg():  1.00000   r1.avg():  0.45476
         p2.avg():  1.00000   r2.avg():  0.46197
         p3.avg():  0.00000   r3.avg():  0.36157
         p1.var():  0.00000   r1.var():  0.00663
         p2.var():  0.00000   r2.var():  0.00714
         p3.var():  0.00000   r3.var():  0.00382
      Detectability error
         phantom dt error: 0.00000000
         recons  dt error: 0.00188930
 

PHANTOM FILE      : g0taexp01.descr
RECONSTRUCTED FILE: g0taexp01.vol
Direction for dFOM: (rot=0,tilt=0)
Slice histograms  : ignoring initial 99% mass
Global FOMs measured over a sphere of radius 24
Background mode: ENLARGE by 1.5
Phantom description ----------------------------------------
Phantom ---------------------------------------
Dimensions: 64 x 64 x 64
Background density: 0
Feature --------
   Type:        dcy
   Add_Assign:  +
   Density:     1
   Center:           -1.28 0.43000001       1.34 
   Radius: 7.22
   Height: 5.6
   Separ.: 4.1
   Rot:    0
   Tilt:   0
   Psi:    0
Structural consistency -------------------------------------
Phantom Stats: 
    min=  0.000000 max=  1.000000 avg= 0.007161617 dev= 0.08195090
    range=1.00000
Recons  Stats: 
    min= -0.02327729 max= 0.5974968 avg= 0.07686607 dev= 0.05042090
    range=0.620774

scL2        FOM:0.995707
scL1        FOM:0.956904
scmu        FOM:0.974848
scdev       FOM:0.907906
scrange     FOM:0.788135
 FEATURE   scL2     scL1     scmu     scdev   scrange
 ------- -------- -------- -------- -------- --------
    0     0.9981   0.9646   0.9646   0.9511   0.7298
    1     0.9167   0.7143   0.7143   0.9178   0.4229

Histogram based --------------------------------------------
hsin        FOM:76.036171
hsbr        FOM:73.301949
hsdt        FOM:0.998111
hsvr        FOM:1.135948
 FEATURE    hsmu       hsbr       hsdt       hsvr
 ------- ---------- ---------- ---------- ----------
    0       -1.00      -1.00      -1.00      -1.00
    1       76.04      73.30       1.00       1.14

Directional ------------------------------------------------
scrt        FOM:0.970925
Distance based ---------------------------------------------
scbl        FOM:0.999166
scad        FOM:0.990033


```

Evaluate a volume series with the corresponding mathematical phantoms


```

$ foms_evaluate -sel art.sel -R 24


```

Where`art.sel` contains


```

ART1/g0taexp01.vol 1
ART1/g0taexp02.vol 1
ART1/g0taexp03.vol 1
ART1/g0taexp04.vol 1
ART1/g0taexp05.vol 1
ART1/g0taexp06.vol 1
ART1/g0taexp07.vol 1
ART1/g0taexp08.vol 1
ART1/g0taexp09.vol 1
ART1/g0taexp10.vol 1


```

Mathematical phantoms are automatically sought as`ART1/g0taexp01.descr` ... At the end a summary of the FOMs (mean and standard deviation) is shown in the fashion of Recons_Test.

If a volume series is to be evaluated against a single density volume, then the following command is the apropriate


```

$ foms_evaluate -sel art.sel -R 24 -p density_volume.vol 


```

--[[Main.AlfredoSolano]] - 29 Jan 2007
