

# !xmipp_pdb_nma_deform (v3.1)


## Usage

Deform a PDB according to a list of NMA modes    It is assumed that there is a deformation value per mode, and that the number of vectors in the mode is the same as the number of atoms in the PDB

 __Parameters__

$``:            PDB to deform      $``:            List of modes, the metadata must use the label NMAModefile      $``:            Deformation amplitudes in each direction      $``:            Deformed PDB
## Examples and notes

<pre>
xmipp_pdb_nma_deform --pdb 2tbv.pdb -o 2tbv_deformed.pdb --nma modelist.xmd --deformations 15
</pre>
## User's comments


