

# !xmipp_angular_distribution_show (v3.0)


## Usage

Shows which is the angular distribution of a set of projections.    There are three kinds of outputs: a bild file (chimera understands this format), a distance histogram and a postscript file.     In postcript, each projection is represented by a small isosceles triangles (the longest part is pointing to Y in the projection plane).     In chimera, each projection direction has a sphere whose radius is proportional to the number of images assigned to it    The histogram output is the histogram of the minimum distance (in degrees) among projections. The distance is measured on the sphere surface. This gives an idea of how compact is the angular distribution.

 __Parameters__

$``:            Metadata file with the angles      $``:            Output file         where &lt;type&gt; can be:

* 
  * 
  *  R=sphere radius, rmax=maximum point radius, rot and tilt defines the point of view, solid_sphere=0 (`no) or 1 (`yes)   If the sphere is solid, projections in the back plane are not shown
  *  $``:            correct angles so that a semisphere is shown


## User's comments




