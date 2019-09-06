

# !xmipp_reconstruct_art (v3.1)


## Usage

Generate 3D reconstructions from projections using the ART algorithm (even with SIRT).    A history file with the information of the reconstruction process is created. You can    also give symmetry elements to specify different points of view reusing the projections    you have. The reconstruction is performed using some basis (blobs or voxels) in    different grids (BCC (by default), FCC or CC).

 __Parameters__

 _I/O Parameters_    $``:            Metadata file with input projections      $`-o &lt;volume_file`rec_art.vol&gt;`outputname.vol` 3D reconstruction in voxels`outputname.basis` 3D reconstruction in basis if the`--save_basis` option is enabled). The grid parameters are also stored in the same file`outputname.hist` History and information about the 3D reconstruction process     $`--ctf &lt;ctf_file`&gt;     $``:            Apply unmatched forward/backward projectors      $`--start &lt;basisvolume_file`&gt;     $`--max_tilt &lt;alpha`10.e+6&gt;     $`--ref_trans_after &lt;n`-1&gt;     $`--ref_trans_step &lt;v`-1&gt;     $`--sparse &lt;eps`-1&gt;     $`--diffusion &lt;eps`-1&gt;     $`--surface &lt;surf_mask_file`&gt;     $`--POCS_freq &lt;f`1&gt;     $`--known_volume &lt;value`-1&gt;     $``:            Force the resulting volume to be positive      $`--goldmask &lt;value`1.e+6&gt;     $``:            Remove external zero-valued border pixels created by alignment of tomograms      $``:            Do not apply shifts as stored in the 2D-image headers      $``:            Perform variability analysis      $``:            Refine input projection before backprojecting      $``:            Perform a companion noisy reconstruction.    If given, the algorithm will perform two reconstructions. One with the input    data, and another one with pure noise images applying exactly the same procedure    as to the signal projections. This reconstruction is further used by    the SSNR program in order to calculate the VSSNR or the SSNR itself.   The created files are as follows:`[fn_root]_noise.vol` Reconstruction of the pure noise`[fn_root]_noise_proj.sel` Selection file with the pure noise images`[fn_root]_signal_proj.sel` Selection file with the signal images (a reordered version of the input (-i) selfile)`[fn_root]_noise_proj.stk` Pure noise images used for the reconstruction     $`--ray_length &lt;r`-1&gt;

_Symmetry parameters_    $`--sym &lt;sym_file`&gt;     $`--sym_each &lt;n`0&gt;     $`--force_sym &lt;n`0&gt;     $``:            Do not generate symmetry subgroup      $``:            Do not use symmetrized projections

_Iteration parameters_    $``:            Relaxation factor, by default 0.01 (recommended range 0.0 - 0.1).    A list of lambda values is also accepted as "-l lambda0 lambda1 ..."      $`-n &lt;noit`1&gt;     $`--stop_at &lt;it_stop`0&gt;     $`--equation_mode &lt;mode`ARTK&gt;        where &lt;mode&gt; can be:

* 
  * 
  * 
  * 
  *  $`--sort_last &lt;N`2&gt;  $ or``:            Instead of orthogonal sort, projections are presented randomly to the algorithm   $ or``:            No sort must be applied   $``:            Perform weighted least squares ART   $``:            Relaxation factor for WLS residual, by default 0.5.    A list of kappa values is also accepted as "-k kappa0 kappa1 ..."



_Basis Parameters_    $`--basis &lt;basis_type`blobs&gt;        where &lt;basis_type&gt; can be:

* 
  * 
  * 
  *  $ or``:            blob parameters and grid relative size adjusted to use big blobs (r=2, m=2, alpha=2.26, g=2.26)   $ or``:            blobs optimal for direct visualization (r=2.4, m=2, alpha=13.3633, g=1.41)   $ or``:            blobs with high overlapping (r=3.469269, m=2, alpha=13.7385, g=1/sqrt(2))



_Grid parameters_    $`-g &lt;gridsz`1.41&gt;  <verbatim>   if gridsz`  -1 => gridsz`2^(1/2)   </verbatim> <verbatim>                 -2`> gridsz`2^(1/3)   </verbatim>       $`--grid_type &lt;type`BCC&gt;        where &lt;type&gt; can be:

* 
  * 
  * 
  *  $`-R &lt;interest_sphere`-1&gt;  $`--ext &lt;proj_ext`0&gt;  $`--output_size &lt;Xsize`0&gt; &lt;Ysize=0&gt; &lt;Zsize=0&gt;  $`--sampling_rate &lt;Ts`1&gt;



_Parallel parameters_    $`--thr &lt;N`1&gt;     $`--parallel_mode &lt;mode`ART&gt;        where &lt;mode&gt; can be:

* 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  *  $`--block_size &lt;n`1&gt; =:            Number of projections for each block (SART and[[BiCAV]])



_Debugging options_    $``:            Print the matrix of the system Ax=b. The format is:

```
   Equation system (Ax=b) ----------------------    
```
 <verbatim>    pixel=<p> --> <b>` <a1> <a2> ...    </verbatim>    I.e., for the pixel p (pixels are numbered lexicographically) with experimental    value b, the equation ax`b is set. a is the corresponding row of matrix A. The    coefficient a_i is equal to the contribution of the basis i to pixel p. x is the    number of basis      $`--show_iv &lt;n`10&gt;     $``:            Show error for each projection      $``:            Give some statistical information during the process,  they might be useful to see how the process is    going. The mean squared error for each projection is shown by default      $``:            Save intermediate projections. This option allows deep debugging as it save all projections and volumes    involved in the reconstruction process. After each step you are asked to press a key, so that you could    inspect carefully the results. The names for these files are:   PPPtheo, PPPread, PPPcorr, PPPdiff   PPPbasis.basis, PPPvol.vol[[PPPvolPOCS1]],[[PPPvolPOCS2]],[[PPPvolPOCS3]]      $`--save_intermediate &lt;n`0&gt;     $``:            Save also the 3D reconstruction in basis each time that you have to save the reconstructed volume      $``:            You are prompted to give the number of the following projection to be presented to the algorithm      $``:            Skip all those projections generated by symmetry (symmetries different from -1)

_Special Parameters for crystals_    $``:            Crystal mode activation      $``:            Magnitude of the first  lattice vector      $``:            Magnitude of the second lattice vector      $``:            Angle from vector a to vector b      $`--ang_x2a_deg &lt;angle`0&gt;     $``:            Repeat unit cell all over the space (pixels)
## Examples and notes

<table>
  <tr>
    <td>
      Simple Cubic Grid
    </td>
    <td>
      /image004.gif
    </td>
  </tr>
  <tr>
    <td>
      Face-centered cubic grid
    </td>
    <td>
      /image008.gif
    </td>
  </tr>
  <tr>
    <td>
      Body-centered cubic grid
    </td>
    <td>
      /image006.gif
    </td>
  </tr>
</table>
__ Basis volume definition: The basis volume is defined internally such that it should cover the space cube corresponding to`(-Xdim/2,-Xdim/2,-Xdim/2)` to`(X dim /2,Xdim/2,Xdim/2)` where Xdim is the X dimension of the projections. * Voxel volume definition: The final reconstructed volume is defined in such a way that it covers the whole basis volume. For these two definitions and the fact that the basis has got some radius (normally 2) the final reconstructions are a little wider than the original projections (usually =2__radius+1=) * Crystal reconstructions: Crystal projections must be the deformed projections of the deformed volume. I mean, the lattice vectors of the volume to reconstruct need not to lie on a grid point inside the BCC, FCC or CC grid. If we ant to force that they lie on a grid point we have to deform the volume. When he have this deformed volume and we project it, the two 3D lattice vectors project to two different 2D lattice vectors, that in principle there is no relationship between them. We must force this two 2D lattice vectors to align with`a`(Xdim,0)` and =b`(0,Ydim)` by deforming the projection. This is the second deformation. This complex projections are either generated from phantoms using the program Project or from lists of Fourier spots coming out from MRC as APH files by applying the program [[Spots2RealSpace2D]]. * Surface constraints: These constraints force the volume to be 0 at known places. This has got the beneficial consequence that mass tends to be compacted where it should be. * Grids: This program defines three grids for working with data. The typical simple cubic grid, the face-centered grid (fcc) and the body-centered cubic grid (bcc). We define these grids as follows: real number called sampling distance. See =Gabor H., Geometry of Digital Spaces, Birkhauser, 1998, Massachussets`[[Spots2RealSpace2D]]. /image013.gif ³. For defining the bcc grid two simple cubic grids are used, it can be seen from the definition for the bcc above that the valid positions for even values of`z`,`x` and`y` have to be also even, in the case of odd values of`z` ,`x` and`y` have to be odd. Consequently, the relative size used in the BCC grid is equivalent to 2 /image013.gif above. For defining the fcc grid four simple cubic grids are used, it can be seen from the definition for the fcc above that the valid positions for even values of`z`, the sum of`x` and`y` has to be even; in the case of odd values of`z` the sum of`x` and`y` has to be odd. Consequently, the relative size used in the FCC grid is equivalent to 2

Basic reconstructing commands:<pre>
reconstruct_art -i projections.sel -o artrec
</pre>Create the equivalent noisy reconstruction:<pre>
reconstruct_art -i projections.sel -o artrec --noisy_reconstruction
</pre>Save the basis information at each iteration:<pre>
reconstruct_art -i projections.sel -o artrec -n 3 --save_basis
</pre>
## User's comments


