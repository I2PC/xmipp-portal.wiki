

# !xmipp_angular_project_library (v3.0)


## Usage

Create a gallery of projections from a volume

 __Parameters__

$``:            Input Volume      $``:            stack with output files      $`--sym &lt;symmetry`c1&gt;     $`--sampling_rate &lt;Ts`5&gt;

_Extra parameters_    $``:            symmetry used to define neighbors, by default   same as sym      $`--psi_sampling &lt;psi`360&gt;     $`--max_tilt_angle &lt;tmax`91&gt;     $`--min_tilt_angle &lt;tmin`-91&gt;     $`--experimental_images &lt;docfile`&gt;     $`--angular_distance &lt;ang`20&gt;     $`` ( requires --experimental_images ):            create doc file with closest sampling points      $`` ( requires --experimental_images ):            remove points far away from experimental data      $`` ( requires --angular_distance ):            create doc file with sampling point neighbors      $``:            use projection shears to generate projections      $`--perturb &lt;sigma`0.0&gt;     $`--groups &lt;selfile`&gt;     $``:            if set each experimental   point will have a unique neighbor
## Examples

Sample at 2 degrees and use c6 symmetry:<pre>
   xmipp_angular_project_library -i in.vol -o out.stk --sym c6 --sampling_rate 2
</pre>
## About --sampling_rate

<table>
  <tr>
  <th>
sampling_rate  </th>
  <th>
recommended value for perturb  </th>
  </tr>
  <tr>
    <td>
      20
    </td>
    <td>
      0.09
    </td>
  </tr>
  <tr>
    <td>
      10
    </td>
    <td>
      0.043
    </td>
  </tr>
  <tr>
    <td>
      5
    </td>
    <td>
      0.02
    </td>
  </tr>
  <tr>
    <td>
      2.5
    </td>
    <td>
      0.01
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      0.0044
    </td>
  </tr>
  <tr>
    <td>
      0.5
    </td>
    <td>
      0.0022
    </td>
  </tr>
</table>
The sampling is made using a  triangular grid based on an icosahedron. The approach implementation used here is based on the work of Baumgardner (1995). http://www.wmo.ch/pages/prog/www/WMOCodes/Operational/GRIB2/IcosahedronGrid.doc A local copy of this paper is available:[[/IcosahedronGrid.doc]]

More or less we map an hexagonal (2D) onto the  surface of the angular sphere.
## About --compute_neighbors

Since search for neighboring sampling points is very expensive, neighbors of all the valid sampling points are computed and stored in a file when`--compute_neighbors` is enabled. This values only depend on the sampling (if`--perturb` is not used). The format of this file is (projection_matching is able to read it):

<pre>
      [vnum]
      [size1]
      [vec1_neighbors]
      [vec1_psi]
      [size2]
      [vec2_neighbors]
      [vec2_psi]
      ...
      [sizen]
      [vecn_neighbors]
      [vecn_psi]

for the neighbors and       X1_angle  Y1_angle  Z1_angle       X1_vector Y1_vector Z1_vector       X2_angle  Y2_angle  Z2_angle       X2_vector Y2_vector Z2_vector       ...       Xn_angle  Yn_angle  Zn_angle       Xn_vector Yn_vector Zn_vector       for the sampling points </pre>       where vnum is the number of vectors, sizen is the number of elements (sampling points)  and vecn is the number of neighbors of that particular sampling point.  An example of this file is as follow: <pre>
266   <-- number of vector (projection directions)
63     <-- number of neighbors for sampling point 0 
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 <-- sampling point 0 has 1,2,....,n as neighbors (total number 63)
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0   <-- psi value
63 <-- number of neighbors for sampling point 1
0 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 1 <-- sampling point 1 has 0,2,....,n as neighbors (total number 63)
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 <-- psi value
...
...
0.858477 -0.512792 0.00781575 <-- sampling point 0 as vector
-30.851 89.5522 0 <-- sampling point 0 as euler angles
0.868546 -0.495547 0.00780013 <-- sampling point 1 as vector
-29.7068 89.5531 0 <-- sampling point 1 as Euler angles
...

</pre>
## User's comments



* [[/IcosahedronGrid.doc]]: How to create the grid




