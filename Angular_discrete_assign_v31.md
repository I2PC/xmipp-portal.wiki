

# !xmipp_angular_discrete_assign (v3.1)


## Usage

Make a projection assignment using wavelets on a discrete library of projections    This program assigns Euler angles to experimental projections by matching    with ideal projections. This matching is done via a DWT correlation. For    every experimental projection, different in-plane rotations and shifts are    tried (by exhaustive search). For each possible combination of these two    variables, the best correlating ideal projection is sought using a fast    multirresolution algorithm.    The method is fully described at [http://www.ncbi.nlm.nih.gov/pubmed/15099579](http://www.ncbi.nlm.nih.gov/pubmed/15099579)

 __Parameters__

$``:           List of images to align   Alignment parameters can be provided    Only the shifts are taken in consideration    in global searches; in local searches, all    parameters in the initial docfile are considered.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.   $``:            Metadata with the reference images and their angles  Must be created with [[Angular_project_library_v3]]   $`--sym &lt;symmetry_file`&gt; =:            Symmetry file if any  The definition of the symmetry is described at [[Transform_symmetrize_v3]]   $`--max_shift_change &lt;r`0&gt;  $`--psi_step &lt;ang`5&gt;  $`--shift_step &lt;r`1&gt;



_Extra parameters_    $``:            Perform a 5D search instead of 3D+2D      $`--max_proj_change &lt;ang`-1&gt;     $`--max_psi_change &lt;ang`-1&gt;     $`--keep &lt;th`50&gt;     $`--smin &lt;s`1&gt;     $`--smax &lt;s`-1&gt;     $`--pick &lt;mth`1&gt;     $``:            Show the rot-tilt process      $``:            Show the psi-shift process      $``:            Show final options among which   the angles are selected
## Examples and notes

Typical use:<pre>
xmipp_angular_project_library -i referenceVolume.vol -o reference.stk --sampling_rate 5
xmipp_angular_discrete_assign -i projections.sel -o discrete_assignment.xmd --ref reference.doc
</pre>
## User's comments


