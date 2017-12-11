

## convert_stacks22images
### Purpose

This program allows you to convert a Spider stack of images, a volume or a selfile in any of the other two.
### Usage


```

$ convert_stacks22images ...


```

 __Parameters__ Values

* `` Input or output file (see examples below)
* `` Input or output file (see examples below)
* `` Input or output file (see examples below)
* `` Reverse the endianness of the input stack.
* `` Some programs outside Xmipp build Spider stacks where the individual headers are not consistent. Only the stack header is well formed. Use this option to skip the individual headers.


### Examples

Convert a stack into a set of images


```

$ convert_stacks22images -stack inputStack.stk -sel image.sel


```

The basename of the output selfile is taken as the rootname for the images which in this case are called image00001.xmp, image00002.xmp, etc.

Convert a stack into a volume


```

$ convert_stacks22images -stack inputStack.stk -vol outputVolume.vol


```

Convert a set of images into a stack


```

$ convert_stacks22images -sel image.sel -stack outputStack.stk


```

Convert a volume into a stack


```

$ convert_stacks22images -vol inputVolume.vol -stack outputStack.stk


```

Convert a volume into a selfile


```

$ convert_stacks22images -vol inputVolume.vol -sel outputSelfile.sel


```

Convert a selfile into a volume


```

$ convert_stacks22images -sel inputSelfile.sel -vol outputVolume.vol


```

--[[Main.CoSS]] - 04 Oct 2007
