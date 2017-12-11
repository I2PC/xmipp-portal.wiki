

# !xmipp_volume_to_pseudoatoms (v3.1)


## Usage

Creates a set of pseudoatoms representing the density of an EM volume.    This is useful for the vector quantization process needed in problems    like docking, approximation of structures by Alpha Shapes, Normal Mode    Analysis, etc.

The volume is approximated by Gaussians of a desired size. The user can    specify whether the Gaussians can have different intensities or not, as well    as the level of precision with which she desires to approximate the input    EM volume.

 __Parameters__

$``:            Input volume      $`-o &lt;rootname`&gt;     $`--sigma &lt;s`1.5&gt;     $`--initialSeeds &lt;N`300&gt;     $`--growSeeds &lt;percentage`30&gt;     $`--stop &lt;p`0.001&gt;     $`--targetError &lt;e`2&gt;     $``:            Don't allow pseudoatoms to move      $`--dontAllowIntensity &lt;f`0.01&gt;     $`--intensityColumn &lt;s`Bfactor&gt;        where &lt;s&gt; can be:

* 
  * 
  *  $`--Nclosest &lt;N`3&gt;  $`--minDistance &lt;d`0.001&gt;  $`--penalty &lt;p`10&gt;  $`--sampling_rate &lt;Ts`1&gt;  $``:            Don't scale atom weights in the PDB   $``:            Binarize the volume for a more uniform distribution   $`--thr &lt;n`1&gt;  $`--mask &lt;mask_type`circular&gt;  where &lt;mask_type&gt; can be:
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  *  $`--center &lt;x0`0&gt; &lt;y0=0&gt; &lt;z0=0&gt;


## Examples and notes

Convert volume to pseudoatoms, each pseudoatom with a different weight<pre>
xmipp_volume_to_pseudoatoms -i volume.vol -o pseudoatoms
</pre>Convert volume to pseudoatoms, all pseudoatoms with the same weight<pre>
xmipp_volume_to_pseudoatoms -i volume.vol -o pseudoatoms --dontAllowIntensity
</pre>
## User's comments


