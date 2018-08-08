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
### Xmipp installation
We will deal with four repositories. Thus, in order to have all together we create a directory where to work (outside of scipion directory, usual in home)
```
cd
mkdir xmipp_bundle
cd xmipp_bundle
```
In order to get all the repositories automatically, we can copy the main xmipp script from [here](https://raw.githubusercontent.com/I2PC/xmipp/master/xmipp) to a new file called xmipp
```
gedit xmipp
```
and save it after copy/paste the code.

Then we are ready to download, compile and install Xmipp in the system by
```
./xmipp all [N=8]
```
where N is the number of the processors.

The new version of Xmipp takes the common libraries (scons, fftw3, openmpi, hdf5, opencv...) from the system. Thus, they need to be installed and declared in the PATH. The installer will provide hints if something needed is not found.

After a while it should be installed. Therefore, the installed have created the _src_ and _build_ directories as follow 
```
    xmipp_bundle
      ├── xmipp  # Main xmipp script
      ├── src # Sources directory
      │    ├── xmippCore  # Core of the xmipp **git repo**
      │    │     │
      │    │   [ . . . ]  # some coding files and dirs
      │    │
      │    ├── xmippViz  # Vizualization programs (showJ...) **git repo**
      │    │     │
      │    │   [ . . . ]  # some coding files and dirs
      │    │
      │    ├── xmipp  # EM-reconstruction code of xmipp **git repo**
      │    │     │
      │    │   [ . . . ]  # some coding files and dirs
      │    │ 
      │    ├── scipion-em-xmipp  # xmipp plugin to scipion **git repo**
      │          │
      │        [ . . . ]  # some coding files and dirs
      │
      ├── build  # Compile files directory
           ├── bin  # Binaries
           │    │
           │  [ . . . ]  # xmipp programs
           │
       [ . . . ]  # some libs and dirs
           │
           ├── xmipp.bashrc  # bash script to configure the environ
 ```

As Xmipp is installed, we can run any program after setting the environ variables by
```
source build/xmipp.bashrc
xmipp_reconstruct_significant (or any other)
```

### Xmipp plugin

`src/scipion-em-xmipp` contains the xmipp plugin for scipion. Therefore, scipion needs to discover it in some way. At this point there are two options:
1.  Making a link from the plugin to the python's site-package in scipion
    ```
    ln -s ~/xmipp_bundle/src/scipion-em-xmipp/xmipp3 <pluginized-scipion>/software/lib/python/site-packages/
    ```
2.  Adding the path where is the plugin to the PYTHONPATH environ variable. In order to have it in all the sessions, we add the following line to the user's `.bashrc`
    ```
    gedit ~/.basrc
               \-> export PYTHONPATH=$PYTHONPATH:~/xmipp_bundle/src/scipion-em-xmipp/xmipp3
    ```

> We can set a pyCharm project with the Xmipp as a Scipion plugin. Therefore, open pyCharm and click on `File -> New project`. Then choose the location. It's preferable (but not necessary) to choose the python from scipion as interpreter navigating to `<pluginized_scipion>/software/bin/python2.7` in the interpreter section and, finally, `Create`. It's very useful to include the scipion as a python library to detect the imports. To do that, `File -> Settings`and click on the wheel at right of the interpreter field and `show all`. With the python from scipion selected, we click on the last icon at right (something like a folders tree) and, there, we add the `<pluginized_scipion>` directory by the **+** simbol.

### Xmipp software

Scipion needs to find where the software is, thus we have two option again:
1.  Making a link of the _build_ (recomended)
    ```
    ln -s ~/scipion_bundle/build <pluginized_scipion>/software/em/xmipp
    ```
    Notice that the final directory of the link has to coincide to the XMIPP_HOME variable in `~/.config/scipion/scipion.conf`
2.  Editing the `~/.config/scipion/scipion.conf` to point to the Xmipp build
    ```
    gedit ~/.config/scipion/scipion.conf
              \-> XMIPP_HOME = ~/xmipp_bundle/build
    ```
***

After that Scipion should normally launch. We can check it by
```
cd ~/<pluginized_scipion>
./scipion
```
Some test can be run to check that all work fine. For instance,
```
./scipion test xmipp3.tests.test_protocols_xmipp_mics.TestXmippExtractParticles
```

## Code migration

If we have code in some branches based on the _devel_ branch of the non pluginized Scipion, we need to migrate to the new structure. At this point the old scipion dir that we kept in the system becomes very useful. 

The goal is to bring all the changes from our old branch in comparison with devel. To clearly see that changes is useful to simulate a pull request in GitHub against the _devel_ branch. Thus, go to `www.github.com/<your-user>/scipion` and search the branch that you want to migrate. Then, click on `New pull request` and change the base to **devel**. Now, a list of changed files has to be shown.

This files may belong to scipion, xmipp, xmippCore or xmippViz. Thus, we need to identify where to migrate. Let's see some examples.

Let's suppose that we have 6 changed files
1.  **`config/templates/protocols.template`**: This file is genuine from Scipion. Then the change has to be migrated to the scipion repository. At this point you can use pyCharm (recomended) or meld (or any merging tool). With pyCharm


### Xmipp developers hints

The main xmipp script is an static file, it can be linked to the version controlled one by
```
ln -s ~/xmipp_bundle/src/xmipp/xmipp .
```
This script has several functions, `./xmipp --help` to show it.