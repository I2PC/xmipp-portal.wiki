

## crystal_unbend
### Purpose

This program unbends a 2D crystal image.  First it computes the displacements at the unit cell center from the experiemntal correlation peaks stored in`[cor_file]`. Only points with crosscorrelation coefficient above`[Th]*Maximum-Correlation` are considered. Second, extents the former experimental shifts to the whole image by bilinear interpolation. Finally, it applies the interpolated deformation field to unbend the image and store the result in`[image_out]`
### Usage


```

$ crystal_unbend ...


```

__Parameters__

* `` Input crystal image (SPIDER format)
* `` Output unbent crystal image (SPIDER format)
* `` Correlation peaks file (MRC quadsearch output)
* `` Crosscorrelation thershold (0-1) (as in MRC ccunbend)


### Examples and notes

Unbending of input image`g0ta00001.spi` using peaks in correlation file`0001PASS1.cor` with correlation above`0.13*Maximum-Correlation`. The unbent image is stored in`unbent0001.spi`


```

$ crystal_unbend -i g0ta00001.spi -o unbent0001.spi -cor 0001PASS1.cor -cc_peak_factor 0.12


```

--[[Main.AlfredoSolano]] - 30 Jan 2007
