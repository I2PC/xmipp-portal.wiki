

## selfile_copy
### Purpose

`selfile_copy` allows the copy of the subset of images listed in the selection file. This command is very similar in syntax to the unix`cp` command, however, the operation is restricted to the images contained in the sel file.

Theoretically, there is no restriction in the amount of images to be copied at a time.
### Usage


```

$ selfile_copy ...


```

__Parameters__

* `` The selection file name
* `` Destination path where the images listed in the sel file are going to be copied


### Examples and notes

In this example, the set of images listed in`x0u.sel` is going to be copied to the`New_Images` directory. After finishing copying, the sel file`x0u.sel` is also copied.


```

$ selfile_copy x0u.sel New_Images/


```

In Unix, if we use`cp` in the following way:


```

$ cp file.ext dir/


```

The file`file.ext` is copied to the`dir` directory, however, if`dir` does not exist and the`/` at the end is omitted in the command, a new file named`dir` is going to be created instead. e.g.:


```

cp file.ext dir


```

In order to avoid such a problem in the case of a sel file, the integrity of the directory name is always going to be checked, so the`/` at the end of the directory name is compulsory.


```

$ selfile_copy x0u.sel New_Xmipp


```

will raise the following error:


```

Error, destination path is not a valid directory name


```

--[[Main.AlfredoSolano]] - 16 Jan 2007
