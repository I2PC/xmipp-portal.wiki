

# !xmipp_phantom_create (v3.1)


## Usage

Create phantom volume from a feature description file with two Metadatas.    You may define a mathematical phantom from its geometrical features    (cubes, cylinders, ...) and translate it into a voxel volume with this program.     File format can be found in this [link](http://xmipp.cnb.csic.es/twiki/bin/view/Xmipp/FileFormats).

 __Parameters__

$``:            Input file with the mathematical features      $``:            Output volume in voxels
## Examples and notes

<pre>
xmipp_phantom_create -i phantom.descr -o phantom.vol
</pre> In the following link you can find an example of phantom description file:

&nbsp;<a href="http://newxmipp.svn.sourceforge.net/viewvc/newxmipp/trunk/testXmipp/input/phantom_descr.descr">http://newxmipp.svn.sourceforge.net/viewvc/newxmipp/trunk/testXmipp/input/phantom_descr.descr</a>
## User's comments


