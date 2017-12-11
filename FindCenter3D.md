

## find_center3d
### Purpose

This utility helps you compute the center of mass and symmetry elements of a volume. You may use a binary mask to concentrate the region of interest. The center of mass is returned in logical coordinates.
### Usage


```

$ find_center3d -i [volume] ...


```

 __Parameters__

* `` Input data
* `` Rewrite the input volume with its centered version
* ` -rot_sym [n`0] = Order of a rotational symmetry axis passing through the center of mass
* ` -rot [rot0`0] [rotF=355] [step rot=5] =
* ` -tilt [tilt0`0] [tiltF=90] [step_tilt=5] = Restricts the minimum and maximum orientation of the rotational symmetry axis
* `` Use cubic B-splines for all interpolations
* `` Refine locally around the rot0 and tilt0 supplied in -rot and -tilt (in this option -rot and -tilt have the syntax -rot rot0 -tilt tilt0.
* `` Write the best rotational axis in this file





* `` Generates a binary mask with the given specifications. The center and symmetry is evaluated only inside this mask


### Examples and Notes

Compute the center of mass of a volume


```

$ find_center3d -i volume.vol


```

Compute the center of mass of a volume within a mask


```

$ find_center3d -i volume.vol -mask mask.vol


```

Compute the center of mass of a volume within a mask and compute the best 3-fold rotational axis


```

$ find_center3d -i volume.vol -mask mask.vol -rot_sym 3


```

Compute the center of mass of a volume within a mask and compute the best 3-fold rotational axis around the Z axis


```

$ find_center3d -i volume.vol -mask mask.vol -rot_sym 3 -rot 0 -tilt 0 -local -useSplines


```

The output format for the symmetry axis is:


```

Symmetry axis (rot,tilt)= 10 20 -->    0.33682   0.059391    0.93969


```

The angles represent the rot and tilt angles of the symmetry axis (see the note on Euler angles in xmipp_project to learn more about the angles convention in Xmipp). The rest of the numbers is the axis itself in`X`,`Y`,`Z` coordinates. In this way, the symmetry axis is a line that passes through the center of mass and whose direction is this vector.

If you want to align the symmetry axis with the vertical axis, then run


```

$ rotate -i volume.vol -o corrected_volume.vol -euler 10 20 0


```

--[[Main.AlfredoSolano]] - 22 Jan 2007
