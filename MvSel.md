

## selfile_move
### Purpose

`selfile_move` allows the moving of the subset of images listed in the selection file. This command is very similar in syntax to the unix`mv` command, however, the operation is restricted to the images contained in the sel file.

Theoretically, there is no restriction in the amount of images to be moved at a time.
### Usage


```

$ selfile_move ...


```

__Parameters__

* `` The selection file name
* `` Destination path where the images listed in the sel file are going to be moved.


### Examples and notes

In this example, the set of images listed in`x0u.sel` is going to be moved to the`New_Images` directory. After finishing moving, the sel file`x0u.sel` is also moved.


```

$ selfile_move x0u.sel New_Images/


```

In Unix, if we use`mv` in the following way:


```

$ mv file.ext dir/


```

The file`file.ext` is moved to the`dir` directory, however, if`dir` does not exist and the`/` at the end is omitted in the command, the file is going to be renamed to`dir` e.g.:


```

$ mv file.ext dir


```

In order to avoid such a problem in the case of a sel file, the integrity of the directory name is always going to be checked, so the`/` at the end of the directory name is compulsory.

Example:


```

$ selfile_move x0u.sel New_Xmipp


```

will raise the following error:


```

Error, destination path is not a valid directory name


```

--[[Main.AlfredoSolano]] - 16 Jan 2007
