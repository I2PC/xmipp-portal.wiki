

## Assign angles
### Purpose

This program allows you to set up to three triplets of Euler angles in the image header(s). The angles can be given from the command line (in the case of a single image) or a document file (in the case of a set of images). The order of the angles in the document file (for each triplet) may be anyone you like and the angles can be changed in sign without changing the document file.

In case of using document and selection files, the first set of angles of the document file is assigned to the first active image in the selection file, the second set of angles to the second active image.  The first three angles of the line are stored as the first Euler angles triplet the second three as the second and so on.
### Usage


```

$ assign_angles ...


```

 __Parameter__

* ``
* `` Selection mode. the angles from a document file are applied to the selection file





* `` Image mode. the angles given in the command line are applied to the provided image
* ``
* ``
* ``
* ` -order [ang_descr1`"+rot"] [ang_descr2="+tilt"] [ang_descr3="+psi"] =



The angles either in the document file or in the command line are numbered as`ang1`,`ang2` and`ang3`, [=ang1'=,`ang2'`,`ang3'`,`ang1''`,`ang2'`',`ang3''`], and is the order parameter which gives sense to each angle, ie, if`ang_descr1` is`+rot`, it means that ang1 is the rotational angle, if`ang_descr2` is`+psi` it means that`ang2` is the`psi` angle, and so on.

As it is common to have to reverse the angles, the angle description also allows you to specify these sign changes. This is done with the prefixes`-` and`+`. If`ang_descr1` is`+rot`, it means that if`ang1`100=, then the rotational angle is`100`; and if the`ang_descr1`-rot= then the rotational angle is`-100`. The default order for the angles is`+rot`,b=+tilt= and`+psi`. The rest of valid angle descriptions are`-rot`,`-tilt` and`-psi`.
### Examples and notes



* `Selection and document files with different sizes` If the selection file is larger than the document file then an error is produced but the images for which it has been possible to assign the new angles keep these new angles. The reverse case, the angle file is larger than the number of images, no error is produced and you are not warned of this situation



Here you have several examples of use:


```

$ assign_angles -img g0ta00001.xmp -ang 10 20 30
$ assign_angles -img g0ta00001.xmp -ang 10 20 30 -ang1 33 44 55


```

Change the angles of`g1ta00001.xmp` to`rot`10=,`tilt`20= and`psi`30=.


```

$ assign_angles -img g0ta00001.xmp -ang 10 20 30 -order +psi +tilt +rot


```

Change the angles of`g1ta00001.xmp` to`rot`30=,`tilt`20= and`psi`10=.


```

$ assign_angles -img g0ta00001.xmp -ang 10 20 30 -order +psi -tilt +rot


```

Change the angles of`g1ta00001.xmp` to`rot`30=,`tilt`-20= and`psi`10=.


```

$ assign_angles -sel g0t.sel -ang angles.doc


```

Change the angles of all images according to`angles.doc`. The first column is taken as the rotational angle, the second one as the tilting one, and the third column is`psi`.


```

$ assign_angles -sel g0t.sel -ang angles.doc -order +psi -tilt +rot


```

Change the angles of all images according to`angles.doc`. The first column is taken as`psi`, the second one as the tilting one changed of sign, and the third column is the rotational angle.

--[[Main.AlfredoSolano]] - 31 Jan 2007
