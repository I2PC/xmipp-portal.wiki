

# Protocols


## Image processing workflow

Figure 1 summarizes a generalized image processing work flow in Xmipp and how each of the developed protocols fits in there. CPU-intesive protocols that allow parallel execution (via MPI) are indicated in orange, the rest in yellow. Note that the output from one protocol can often be used as the input for the next, such that the protocols may guide the user through the entire image processing workflow.

<table>
  <tr>
    <td>
      /protocol_diagram.jpg
    </td>
  </tr>
  <tr>
    <td>
      Figure 1: 3DEM work flow diagram
    </td>
  </tr>
</table>

## Detailed protocol descriptions

The table below provides links to more extensive documentation, providing for each protocol:

* a brief description
* test input data
* corresponding output data
* screen shoots



<table>
  <tr>
  <th>
protocol name  </th>
  <th>
description  </th>
  </tr>
  <tr>
    <td>
       [[PreprocessMicrographs]]
    </td>
    <td>
      Starting from digitized micrographs in TIFF format, the user may pre-process these (convert them to RAW format, down-sample, estimate contrast transfer function (CTF)  parameters, and correct CTF phases in the micrographs)
    </td>
  </tr>
  <tr>
    <td>
       [[ManualParticleSelection]]
    </td>
    <td>
      Launch a graphical program for manual particle picking (both for single micrographs and tilt pairs)
    </td>
  </tr>
  <tr>
    <td>
       [[PreprocessParticles]]
    </td>
    <td>
      Pre-process the individual particles (windowing, background normalization and particle sorting)
    </td>
  </tr>
  <tr>
    <td>
       [[RotationalSpectraClassification]]
    </td>
    <td>
      2D Image classification  based on differences in rotational symmetry
    </td>
  </tr>
  <tr>
    <td>
       [[ML2DClassification]]
    </td>
    <td>
      Reference-free 2D image alignment and classification using maximum-likelihood multi-reference refinemen
    </td>
  </tr>
  <tr>
    <td>
       [[KerdenSOMClassification]]
    </td>
    <td>
      2D image classification based on kerdenSOM
    </td>
  </tr>
  <tr>
    <td>
       [[RandomConicalTilt]]
    </td>
    <td>
      3D reconstruction using random conical tilt
    </td>
  </tr>
  <tr>
    <td>
       [[ML3DClassification]]
    </td>
    <td>
      3D  angular refinement and reconstruction using multi-reference maximum likelihood refinement
    </td>
  </tr>
  <tr>
    <td>
       [[ProjectionMatchingRefinement]]
    </td>
    <td>
      3D  angular refinement and reconstruction using projection matching complemented with a re-alignment of each of the classes at every iteration. It can handle defocus groups
    </td>
  </tr>
  <tr>
    <td>
       [[Multi-resolutionRefinement]]
    </td>
    <td>
      3D  angular refinement and reconstruction based on a combination of multi-resolution wavelet refinement  and continuous angular assignments, and allows correction of CTF amplitudes through iterative data refinement
    </td>
  </tr>
</table>

## Download the test data



*  [G40P.tar.gz](http://xmipp.cnb.csic.es/test_data/G40P.tar.gz)- test data for 3D reconstruction by random conical tilt  (Nunez-Ramirez R, Robledo Y, Mesa P, Ayora S, Alonso JC, Carazo JM, Donate LE. _Quaternary polymorphism of replicative helicase[[G40P]]: structural mapping and domain rearrangement._, J Mol Biol. 2006 Apr 7;357(4):1063-76. )





*  [ribosome.tar.gz](http://xmipp.cnb.csic.es/test_data/ribosome.tar.gz)- test data 3D processing other than random conical tilt. This is synthetic data generated after the 3D reconstruction appeared in Scheres SH, Gao H, Valle M, Herman GT, Eggermont PP, Frank J, Carazo JM. _Disentangling conformational states of macromolecules in 3D-EM through likelihood optimization._ Nat Methods. 2007 Jan;4(1):27-9.


## USER's COMMENTS




