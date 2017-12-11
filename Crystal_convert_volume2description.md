

## crystal_convert_volume2description


### Purpose

This utility allows you to convert a volume file (phantom.vol) into a document file (phantom.descr).

The idea is to divide the input volume into a large amount of voxels so that each of them is modelled using the feature "blob". The sizes and positions of these blobs are stored in a document file (phantom.descr)

Although the program is relatively fast, very large input volumes may still require significant amounts of CPU.
### Usage


```

$ crystal_convert_volume2description ...


```

 __Paramters__

* `` Volume that we want to convert into a description file
* `` Description file that contains a blob for each voxel of the input volume.


### Examples and notes

A typical use of this program would be:


```

crystal_convert_volume2description -i phantom.vol -o phantom.descr


```

which would produce the  document file which contains a blob for each voxel of the input volume.
## USER's COMMENTS

 --[[Main.JavierRodriguez]] - 25 Sep 2007
