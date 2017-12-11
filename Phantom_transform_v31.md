

# !xmipp_phantom_transform (v3.1)


## Usage

Apply a geometrical transformation to a phantom description or PDB.

 __See also__ [[Phantom_create_v3]] [[Volume_from_pdb_v3]]

 __Parameters__

$``:            Phantom description file (.descr) or PDB (.pdb)      $`-o &lt;file`&gt;     $``:            Operation to perform         where &lt;op&gt; can be:

* 
  * 
  * 
  * 
  * 
  *  $``:            Substract the center of mass from coordinates.  Only valid for PDB files


## Examples and notes

<pre>
xmipp_phantom_transform -i model.pdb -o shifted.pdb --operation shift 1 2 3
</pre>
## User's comments


