

## align_volumes
### Purpose

This utility allows you to rotate, translate, scale and density scale a volume so that their correlation is maximum (in fact what is printed on the screen is the minus correlation). The best position of V2 can be stored in that volume, ie, the best correlation can be applied.
### Usage


```

$ align_volumes ...


```

 __Parameters__

* `` The second volume is moved until it fits into the first one
* `` Second volume
* `` Rotation angle range
* `` Tilt angle range
* `` Psi angle range
* `` Size scale range
* `` Grey scale factor range. Used when the two volumes have very different density values
* `` Translation along Z range
* `` Translation along Y range
* `` Translation along X range
* `` Show fitness for each combination
* `` Apply the best combination of factors to the second volume. The result is overwritten on the second file
* `` Use the means within a mask in the covariance formula. This is useful sometimes for scaling alignment
* `` Use the covariance criterion for fitness
* `` Use the Least Squares criterion for fitness
* `` Use Powell's conjugate gradient optimization algorithm to perform a local optimization. The starting point is the average of all the parameters provided (-rot, -tilt, -psi, -scale, -grey_scale, -z, -y, -x). If this option is not used, then an exhaustive search is performed.
* `` Optimize only the shift parameters. This option only works with -local


### Examples and notes



* By default any not given range is understood to be_from 0 to 0 step 1_. Never provide a null step (`step`0=) as it makes the program fall into an infinite loop. Instead if you want a parameter to have a fixed value,`k`, provide_from k to k step 1_
* Rotational alignments should be done after translational ones
* An extensive search with many parameters may be very expensive in computational time, instead divide the parameters in categories (rotational, density, translational, scale). A coarse search and a finer one can be used
* Grey scale fit must be done with a least squares criterion
* Covariance criterion:`sum(V1(i)-mean(V1))*(V2(i)-mean(V2))`
* Least squares criterion:`sum (V1(i)-V2(i))^2`



Find coarse translational alignment


```

$ align_volumes -i1 vol1.vol -i2 vol2.vol -z -10 10 3 -y -10 10 3 -x -10 10 3


```

Suppose that the best correlation is found at`(x,y,z)`(5,0,0)=

Find a finer alignment


```

$ align_volumes -i1 vol1.vol -i2 vol2.vol -z -3 3 1 -y -3 3 1 -x 2 8 1


```

Assume that the result is`(x,y,z)`(6,1,-1)=. Apply it


```

$ align_volumes -i1 vol1.vol -i2 vol2.vol -z -1 -1 1 -y 1 1 1 -x 6 6 1 -apply 


```

--[[Main.AlfredoSolano]] - 22 Jan 2007
