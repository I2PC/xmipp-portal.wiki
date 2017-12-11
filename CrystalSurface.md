

#  crystal_create_surface


#### Objective

crystal_create_surface is an auxiliary program used to create 2D crystal phantoms. Its output relates the center of each unit cell in an ideal 2D crystal (flat crystal)  with the corresponding positions  in a crystal which surface resembles either a parabole or a cosine.
#### Notes

In the current version of the crystal_create_surface program we are able to map a . Fortunately, the architecture of the Create_surface program allows the inclusion of new shapes very easily.
#### Usage

<PRE>    create_surface           -i  textfile              : Input file with parameters defining the 2D crystal"           -o  docfile             : Output file with the auxiliary data to create the crystal new surface" 	  -f parabole/cosine  : Name of the surface to map either a parabole or a cosine";</PRE>

An example of the command line, along with examples of the input and output files are shown below:
##### Command line

<PRE> $ crystal_create_surface -i</PRE>
##### Input file

In the input file we indicate the lattice vectors and the maximum variation for the indexes h and k<PRE></PRE>
##### Output file

<table>
  <tr>
  <th>
Index h  </th>
  <th>
Index k  </th>
  <th>
Ideal_x_coord  </th>
  <th>
Ideal_y_coord  </th>
  <th>
Diff_x_coord  </th>
  <th>
Diff_y_coord  </th>
  <th>
Diff_z_coord  </th>
  <th>
Normal_x_dim  </th>
  <th>
Normal_y_dim  </th>
  <th>
Normal_z_dim  </th>
  </tr>
  <tr>
    <td>
      -4
    </td>
    <td>
      -4
    </td>
    <td>
      -256
    </td>
    <td>
      -256
    </td>
    <td>
      17.17
    </td>
    <td>
      17.17
    </td>
    <td>
      114
    </td>
    <td>
      -0.39
    </td>
    <td>
      -0.39
    </td>
    <td>
      -0.82
    </td>
  </tr>
</table>
The output file contains the indexes of the lattice point (Index h and Index k), the cartesian coordinates of this point in the plane surface (Ideal_x_coord, Ideal_y_coord), the differences between the coordinates of the point in the plane surface and in the mapped surface (Diff_x_coord, Diff_x_coord, Diff_x_coord) and the dimensions of the normal vector in this point (Normal_x_dim, Normal_y_dim, Normal_z_dim)

-- [[Main.JavierRodriguez]] - 22 Mar 2007
