

# !xmipp_angular_project_library (v3.1)


## Usage

Create a gallery of projections from a volume    see [here](http://xmipp.cnb.csic.es/twiki/bin/view/Xmipp/Angular_project_library_v3) for further information about this program.

 __Parameters__

$``:            Input Volume      $``:            stack with output files      $`--sym &lt;symmetry`c1&gt;     $`--sampling_rate &lt;Ts`5&gt;

_Extra parameters_    $``:            symmetry used to define neighbors, by default   same as sym      $`--psi_sampling &lt;psi`360&gt;     $`--max_tilt_angle &lt;tmax`180&gt;     $`--min_tilt_angle &lt;tmin`0&gt;     $`--experimental_images &lt;docfile`&gt;     $`--angular_distance &lt;ang`20&gt;     $`` ( requires --experimental_images ):            create doc file with closest sampling points      $`` ( requires --experimental_images ):            remove points far away from experimental data      $`` ( requires --angular_distance ):            create doc file with sampling point neighbors      $`--method &lt;method`fourier&gt;        where &lt;method&gt; can be:

* 
  * 
  *  $`--perturb &lt;sigma`0.0&gt;  $`--groups &lt;selfile`&gt;  $``:            if set each experimental   point will have a unique neighbor


## Examples and notes

Sample at 2 degrees and use c6 symmetry:<pre>
xmipp_angular_project_library -i in.vol -o out.stk --sym c6 --sampling_rate 2
</pre>
## User's comments


