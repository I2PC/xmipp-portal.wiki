# Introduction

Scipion was allocating wrappers for the different packages (Xmipp, Relion, Eman...) until the v1.2.1 (included). From the ¿v2.0? (or v1.3) all this wrappers become external plugins allocated in independent repositories and they will be installed as pip modules.
Thus, in this new version, the directory `<scipionHome>/pyworkflow/em/packages` disappears and the installed plugins will be added to the python's site-packages folder as the other python modules.

On the other hand, the XMIPP software (C++ and Java sources) was also allocated in the Scipion repository. Now, we have split the XMIPP software in three repositories independent from Scipion (XmippCore, XmippViz and Xmipp).


# Getting ready in the new structure

## Scipion

This is the easiest part. You just needs to checkout the `devel-pluginization` branch. However, in order to keep a Scipion/Xmipp backup, we strongly recommend to make a fresh installation of Scipion in a new directory
```
cd [where-you-want-to-install-scipion-usually-home]
git clone https://github.com/I2PC/scipion [new-folder-if-scipion-dir-already-exists]
git checkout devel-pluginization
```

As it is a fresh installation, Scipion needs to be reinstalled from top
```
./scipion config
./scipion install -j N=8
```
where N is the number of the processors. Then, after a while Scipion should be installed.

## Xmipp

We will deal with four repositories. Thus, in order to have all together we will create a directory where to work
```
mkdir xmipp_bundle
cd xmipp_bundle
```
In order to get all the repositories automatically, we can copy the main xmipp script from [here](https://raw.githubusercontent.com/I2PC/xmipp/master/xmipp) to a new file called xmipp
```
gedit xmipp
```
and save after copy the code.

Then we are ready to download, compile and install Xmipp in the system
```
./xmipp all [N=8]
```
where N is the number of the processors.

Now Xmipp takes the usual libraries (scons, fftw3, openmpi, hdf5, opencv...) from the system. Thus, they need to be installed and declared in the PATH. The installer will provide hints if something needed is not found.

After a while it should be installed. Therefore, the installed have created the _src_ and _build_ directories. 
    <pre>
    xmipp_bundle
      ├── xmipp  # Main xmipp script
      ├── src # Sources directory
      │    ├── xmippCore  # Core of the xmipp **git repo**
      │    │     │
      │    │   [ . . . ] _some-coding-files-and-dirs_
      │    │
      │    ├── xmippViz  # Vizualization programs (showJ...) **git repo**
      │    │     │
      │    │   [ . . . ] _some-coding-files-and-dirs_
      │    │
      │    ├── xmipp  # EM-reconstruction code of xmipp **git repo**
      │    │     │
      │    │   [ . . . ] _some-coding-files-and-dirs_
      │    │ 
      │    ├── scipion-em-xmipp  # xmipp plugin to scipion **git repo**
      │    │     │
      │    │   [ . . . ] _some-coding-files-and-dirs_
      │
      ├── build  # Compile files directory
           ├── bin  # Binaries
           │    │
           │   [ . . . ] _xmipp-programs_
           │
       [ . . . ] _some-lib-dirs_
           │   
           ├── xmipp.bashrc  # bash script to configure the environ
    </pre>