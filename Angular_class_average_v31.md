

# !xmipp_mpi_angular_class_average (v3.1)


## Usage

Make class average images and corresponding selfiles from angular_projection_matching docfiles.

 __See also__ [[Angular_project_library_v3]] [[Angular_projection_matching_v3]]

 __Parameters__

$``:            Docfile with assigned angles for all experimental particles      $``:            Docfile with angles used to generate the projection matching library      $``:            Output rootname for class averages and selfiles      $``:            Also output averages of random halves of the data      $`--wien &lt;img`&gt;     $`--pad &lt;factor`1.&gt;     $``:            Save images assigned te each class in output metadatas

_IMAGE SELECTION BASED ON INPUT DOCFILE (select one between: limit 0, F and R_    $`--select &lt;col`maxCC&gt;     $``:            Discard images below <l0>      $``:            Discard images above <lF>      $``:            if (lRc>0 && lRc< 100): discard lowest  <lRc>     $``:            if (lRp>0 && lRp< 100): discard lowest  <lRa>     $``:            Perform PCA sorting to obtain the average classes

_REALIGNMENT OF CLASSES_    $`--iter &lt;nr_iter`0&gt;     $`--Ri &lt;ri`1&gt;     $`--Ro &lt;r0`-1&gt; =:            Outer radius to limit rotational search   ro` -1 -> dim/2-1  --mpi_job_size &lt;size`10&gt;
## Examples and notes

Sample at default values and calculating output averages of random halves of the data<pre>
xmipp_angular_class_average -i proj_match.doc --lib ref_angles.doc -o out_dir --split
</pre>
## User's comments


