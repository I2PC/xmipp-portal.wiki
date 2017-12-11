

## !Projection Real Shears


### Purpose

This program allows you to generate projections from a 3D volume of Xmipp or Spider. The objective of this program is about the same as [[Project]], but there are not as many options flags as Project.However note that Projection Real Shears uses a different algorithm which is more efficient and accurate than Project (see notes).<br>The projection parameters file which is specified must include :

* a volume file
* the projection seed, first projection number, extension
* the dimension of the volume
* an angle file

Every projection is computed with 3 angles and 2 shifts extracted from the angle file. One line of the angle file equals one projection. The angle definition is fully compatible with Spider. By default, the 2 shifts parameters are 0. This program produces one Xmipp image per projection, and one Selection File regrouping all projections. The name of this Selection File could be specified but is automatically generated else.
### Usage


```

$ projection_real_shears ...


```

 __Parameters__

* ``
* ``
* `` Add this flag if you don't want any display during the execution of the program.



<br>The structure of projection description file :


```
# Volume description file from Xmipp or Spider

```

``


```
# Projection seed, first projection number and extension

```

``


```
# Projection dimension (cubic dimension). Could be the same as the input volume

```

``


```
# Angle file with 3 angles and 2 optionals shifts for each line (angle order :rot, tilt, psi).

```

``

<br>The structure of angle file :


```
; A line corresponding to one projection

```

``
### Example

Let's start with a little example of a ribosome projection. Here is a projection description file called_param_ribosome_forDoc.txt_ :


```

./1JQM_filtered.vol
prj_ribosome_forDoc 1 spi
86
./angles_for_doc.spi


```

The volume_1JQM_filtered.vol_ has the dimension 86, it means the dimensions are 86 x 86 x 86. <br>As a consequence, the projections will have the dimensions 86 x 86.

Here is 2 view of this volume (displayed with Chimera [1]): <br> /ribosome3D_2view_Chimera.png

And here is the angle file called_angles_for_doc.spi_ :


```

;spi/spi   25-JUNE-2009 AT 22:01:25   angles_for_doc.spi
    1 3   23.4000      0.0000       0.0000     
    2 3   71.980       15.000       17.000


```

Note that the 2 shifts are not specified.

Next use the command :


```
xmipp_projection_real_shears -i param_ribosome_forDoc.txt

```

Without the flag``, it will display this :


```

        Projection 1...
        Projection 2...

        Output file : selprj_ribosome_foDoc.sel

        **************
        SelFile save :
              OK
        **************


```

If the output file`` is not specified, it will compose one from seed indicated in the projection description file. Here, the output file name is_selprj_ribosome_foDoc.sel_ <br>Now it's possible to see the result with the command :


```
xmipp_show -sel selprj_ribosome_foDoc.sel

```

/Screenshot-selprj_ribosome_forDoc.png
### Notes

There are two mains advantages to use this program compared to the Project program :

* The projections are computed a little bit faster (about 6% faster with 107 projections)
* The interpolation algorithm is more accurate :

/Screenshot-interpolation_shearsAndProject.png <br>These two projections of a cube show the differences between the projection_real_shears interpolation (left) and the project interpolation (right). It appears the projection_real_shears interpolation has a better smoothing [2] than project interpolation.
## USER's COMMENTS


---
[1] : Pettersen, E.F., Goddard, T.D., Huang, C.C., Couch, G.S., Greenblatt, D.M., Meng, E.C., and Ferrin, T.E. (2004) UCSF Chimera - A Visualization System for Exploratory Research and Analysis, J. Comput. Chem. 25(13):1605-1612 <br> [2] : Jonic, S., Thevenaz, P., Zheng, G., Nolte, L.-P. & Unser, M. (2006) An optimized spline-based registration of a 3D CT to a set of C-arm images. International Journal of Biomedical Imaging, 2006, Article ID 47197
---
--[[Main.JeanNoelPIOCHE]] - 25 May 2009


