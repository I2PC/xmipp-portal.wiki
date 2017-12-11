

## selfile_delete
### Purpose

`selfile_delete` will delete all the files listed in the selection file. This command is very similar in syntax to the unix`rm` command, however, the operation is restricted to the images contained in the sel file.

Theoretically, there is no restriction in the amount of images to be removed at a time.
### Usage


```

$ selfile_delete ...


```

__Parameters__

* `` Selection file name


### Examples and notes

In this example, the set of images listed in`x0u.sel` is going to be deleted. After that, the sel file`x0u.sel` is also deleted.


```

$ selfile_delete x0u.sel


```

--[[Main.AlfredoSolano]] - 16 Jan 2007
