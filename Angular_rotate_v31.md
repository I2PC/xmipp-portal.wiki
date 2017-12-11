

# !xmipp_angular_rotate (v3.1)


## Usage

Calculate the Euler angles after applying a rotation to a geometry set from a metadata.

 __See also__ [[Transform_geometry_v3]]

 __Parameters__

$``:            Input metadata file      $``:            Output metadata file, if not provided result will overwrite input file      $``:            Rotate in plane      $ or``:            Rotate with these Euler angles      $ or``:            Align (x,y,z) with Z axis      $ or`--axis &lt;ang&gt; &lt;x`0&gt; &lt;y=0&gt; &lt;z=1&gt;     $``:            Print transformation matrix to screen
## Examples and notes

Modify the geometry of a selfile applying a rotation of 0.1 degrees around (x,y,z)=(1,1,1) direction:<pre>
xmipp_angular_rotate -i selfile.sel -o newselfile.sel --axis 0.1 1 1 1
</pre>
## User's comments


