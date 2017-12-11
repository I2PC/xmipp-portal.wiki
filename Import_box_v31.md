

# !xmipp_import_box (v3.1)


## Usage

Import an EMAN picking .box file into Xmipp coordinates    This program take the left-upper coner coordinates of the EMAN boxer    And convert to particle center coordinate in Xmipp metadata file    The input is the EMAN coordinate file and the output the Xmipp metadata file

 __Parameters__

$``:            Input should be the micrographs metadata and the EMAN .box folder      $``:            Output folder where to generate output .pos files      $`--family &lt;family`[[DefaultFamily]]&gt;     $``:            box size of particles, by default use the one on EMAN
## Examples and notes

Import .box files from folder Input/BoxFiles/ to particle picking run_001<pre>
xmipp_import_box -i[[ParticlePicking]]/Manual/run_001/micrographs.xmd Input/BoxFiles/ -o ParticlePicking/Manual/run_001/
</pre>
## User's comments


