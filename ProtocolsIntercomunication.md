

## Protocol Intercomunication


### For 2D protocols

Two files should be created in workingdir with names:



*  __`images.xmd`__
* __`classes.xmd`__

These files contain:



* __`images.xmd`__: contains two blocks named__`info`__ and__`images`__ respectively
  * __`info`__: a row block with parameters describing the executed protocol, number of images may be interesting although redundant
  * __`images`__: contains a list of images with some parameters: class (=-1 means it has not been assigned to any class), anglepsi,x,y, mirror, scale..etc.





* __`classes.xmd`__: contains two blocks named__`info`__ and__`classes`__ respectively, plus one block per class with images belonging to that class
  * __`info`__: a row block with parameters describing the executed protocol,
  * __`classes`__: a list of N classes with information related to each class(class id, number of elements, average image, etc..)
  * next will be N blocks, one per class (named__`classX_images`__ where X is 000001, 000002, etc using 6 digits) . Each line contains image info (image name, anglepsi, x, y..)


### For 3D protocols

Same files as in the 2D case plus,

* __`volumes.xmd`__: contains a blocks named__`info`__ (optional) and__`volumes`__ respectively with a list of the volume names in the last iteration.


### User's comments



--[[Main.RobertoMarabini]] - 09 Jun 2011
