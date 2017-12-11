

# !xmipp_angular_projection_matching (v3.0)


## Usage

Perform a discrete angular assignment using projection matching in real space.    This program is relatively fast, using polar coordinates for the in-plane     angular searches and the 5-dimensional search of rotation angles and origin     offsets is broken in two: first the angles are search in a 3D-search; then,     for the optimal orientation the origin offsets are searched (2D).

The output of the program consists of a document file with all assigned angles    and rotations. This file also contains a column for the maximum cross-correlation     coefficient. Note that the program does not alter the image headers.     The recommended use of this program is within the python script of the     xmipp_protocol_projmatch.py

 __See also__ [[Angular_discrete_assign_v3]] [[Angular_continuous_assign_v3]] [[Angular_project_library_v3]]

 __Parameters__

$``:            Docfile with input images      $``:            Output filename      $``:            Reference projections      $`--search5d_shift &lt;s5dshift`0&gt;     $`--search5d_step &lt;s5dstep`2&gt;     $`--Ri &lt;ri`1&gt;     $`--Ro &lt;ro`-1&gt; =:            Outer radius to limit rotational search   ro` -1 -> dim/2-1  -s, --scale &lt;step`1&gt; &lt;n_steps=3&gt;

_Extra parameters_    $`--mem &lt;mem`1&gt;     $`--max_shift &lt;max_shift`-1&gt;     $``:            CTF to apply to the reference projections, either a   CTF parameter file or a 2D image with the CTF amplitudes      $`--pad &lt;pad`1&gt;     $``:            Use this if the experimental images have been phase flipped      $`--thr &lt;threads`1&gt;     $``:            Append (versus overwrite) data to the output file
## Examples and notes

Example of use: Sample at 2 pixel step size for 5D shift search<pre>
xmipp_angular_projection_matching -i experimental.doc -o assigned_angles.doc --ref reference.stk --search5d_step 2
</pre>
## User's comments


