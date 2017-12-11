

# Issues to Think of when Integrating with TomoJ
## Reconstruction



* Masks in [[TomoJ]] are defined with [[NaNs]]
* In tomography, volumes should be non-cubic
* In ART for tomography it is important to correct for long objects (divide by a ray length that actually reflects the true width of the sample)


## Alignment



* Access the different steps of the alignment in separate functions
* Possibility of not applying the transformation at the end
* Integration of the improvements of [[TomoJ]] into Xmipp


