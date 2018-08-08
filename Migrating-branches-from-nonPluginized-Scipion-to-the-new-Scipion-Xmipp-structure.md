# Introduction

Scipion was allocating wrappers for the different packages (Xmipp, Relion, Eman...) until the v1.2.1 (included). From the ¿v2.0? (or v1.3) all this wrappers become external plugins allocated in independent repositories and they will be installed as pip modules.
Thus, in this new version, the directory `<scipionHome>/pyworkflow/em/packages` disappears and the installed plugins will be added to the python's site-packages folder as the other python modules.

On the other hand, the XMIPP software (C++ and Java sources) was also allocated in the Scipion repository, so far. Now, we have split the XMIPP software in three repositories independent from Scipion (XmippCore, XmippViz and Xmipp).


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

The new version of Xmipp takes the common libraries (scons, fftw3, openmpi, hdf5, opencv...) from the system. Thus, they need to be installed and declared in the PATH.
The installer will provide hints if something needed is not found.

After a while, it should be installed. Therefore, the installer have created the _src_ and _build_ directories as follow 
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
      ├── build  # Compiled files directory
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
xmipp_reconstruct_significant [some-arguments]  # (or any other)
```

### Xmipp plugin

`src/scipion-em-xmipp` contains the Xmipp plugin for Scipion. Therefore, Scipion needs to discover it in some way. At this point there are two options:
1.  Making a link from the plugin to the python's site-package in scipion
    ```
    ln -s ~/xmipp_bundle/src/scipion-em-xmipp/xmipp3 <pluginized-scipion>/software/lib/python/site-packages/
    ```
2.  Adding the path where is the plugin to the PYTHONPATH environ variable. In order to have it in all the sessions, we add the following line to the user's `.bashrc`
    ```
    gedit ~/.basrc
               \-> export PYTHONPATH=$PYTHONPATH:~/xmipp_bundle/src/scipion-em-xmipp/xmipp3
    ```

Let's have a look inside the plugin
```
    xmipp_bundle
      ├── xmipp
      ├── src
      │    ├── xmippCore 
      │    ├── xmippViz
      │    ├── xmipp
      │    │ 
      │    ├── scipion-em-xmipp  > > > XMIPP PLUGIN < < <  **git repo**
      │          │
      │          ├── convert  # dir with convertings
      │          │
      │          ├── protocols  # dir with all the protocols
      │          │
      │          ├── tests  # dir with all the tests
      │          │
      │          ├── viewers  # dir with all the viewers
      │          │
      │      [ . . . ]  # general code files
      │
      ├── build

 ```
Notice that now all protocols are inside a dedicated directory, as well as the viewers.

> We can set a pyCharm project with the Xmipp as a Scipion plugin. Therefore, open pyCharm and click on `File -> New project` and choose the location `~/xmipp_bundle/src/scipion-em-xmipp`. It's preferable (but not necessary) to choose the python from scipion as interpreter navigating to `<pluginized_scipion>/software/bin/python2.7` in the interpreter section. Finally, `Create`.

> It's very useful to include the scipion as a python library to detect the imports from Scipion. To do that, `File -> Settings` and click on the wheel at right of the interpreter field and `show all`. With the python from scipion selected, we click on the last icon at right (something like a folders tree) and, there, we add the `<pluginized_scipion>` directory by the **+** simbol.

### Xmipp software

Scipion needs to find where the XMIPP software is, thus we have two option again:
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
cd <pluginized_scipion>
./scipion
```
Some test can be run to check that all work fine. For instance,
```
./scipion test xmipp3.tests.test_protocols_xmipp_mics.TestXmippExtractParticles
```

# Code migration

If we have code in some branches based on the _devel_ branch of the non-pluginized Scipion, we need to migrate it to the new structure. At this point the old scipion dir that we kept in the system becomes very useful. 

The goal is to bring all the changes from our working branch (in comparison with _devel_). To clearly see these changes, it is useful to simulate a pull request in GitHub against the _devel_ branch. Thus, go to `www.github.com/<your-user>/scipion` (if you forked, if not from I2PC) and search the branch that you want to migrate. Then, click on `New pull request` and change the base to **devel**. Now, a list of changed files has to be shown.

This files may belong to scipion, xmipp, xmippCore or xmippViz in the new structure. Thus, we need to identify where to migrate it.

First of all you need a **new branch in all the repositories** where add your changes. We strongly recommend to use the same name in all the repositories! Look at the simulated pull request and evaluate if your changes affect the four repositories or just one or two. Then navigate to the repositories that must be updated and create a new branch with an appropriated name and starting with your initials. In the case of the xmipp bundle, you can do it in one step by
```
cd ~/xmipp_bundle
./xmipp git checkout -b xx_new-classifying-protocol
```
and then in the scipion
```
cd <pluginized_scipion>
git checkout devel-pluginization  # to make sure that your new branch is base on that
git checkout -b xx_new-classifying-protocol
```

Returning to the simulated pull request in GitHub, let's suppose that we have this 5 files to migrate:

**It's very important to merge the files instead of copy/paste it**
1.  **`config/templates/protocols.template`**: This file is genuine from Scipion. Then the change has to be migrated to the **scipion repository**. At this point you can use pyCharm (recomended) or meld (or any merging tool). With pyCharm, we open the _pluginized scipion_ project and, at the _project window_ (the directorys tree at left), we find the `config/templates/protocol.templete` and `right-click -> compare with -> <OLD_scipion>/config/templates/protocol.templete` to compare the two files and take the changes. Be careful to that!

2.  **`pyworkflow/em/packages/xmipp3/protocol_blablabla.py`**: This file is the wrapper of the protocol, thus it belongs to the **xmipp plugin**. This file can be new or can be an improvement of an existing one. If it is **completely new**, just
    ```
    cp <OLD_scipion>/pyworkflow/em/packages/xmipp3/protocol_blablabla.py ~/xmipp_bundle/src/scipion-em-xmipp/protocols/protocol_blablabla.py
    ```
    but if it is an improvement of something existing **do not copy/paste, but COMPARE**. Open the _xmipp plugin_ project on pyCharm, search the `protocols/protocol_blablabla.py` at the files tree and `right-click -> compare with -> <OLD_scipion>/pyworkflow/em/packages/xmipp3/protocol_blablabla.py` and take your changes. Be careful to that, you can use the `Annotate` tool to check when that lines were included.

    **The new structure can change the importing statements, thus take it into account.**

3.  **`pyworkflow/em/packages/xmipp3/viewer.py`**: Probably you have included a new behavior of the viewer for your protocol. Notice that for the viewers is a similar operation that for the protocols, but taking into account that now we have a dedicated `viewers` directory.

    In this case, the new structure issues can be more evident because maybe you imports your new protocol in the viewer and in the old structure the import was relative since was at the same directory, whereas now we must import the protocol `from xmipp3.protocols import XmippProtBlaBlaBla`.

4.  **`software/em/xmipp/libraries/reconstruction/classification_blablabla.cpp`**: This belongs to the **xmipp repository** as it is a EM method. Again, if it is something **completely new**
    ```
    cp <OLD_scipion>/software/em/xmipp/libraries/reconstruction/classification_blablabla.cpp ~/xmipp_bundle/src/xmipp/libraries/reconstruction/classification_blablabla.cpp
    ```

    If it is an improvement of an existing file **it must be merge**. Using pyCharm (even being a C++) or using the meld program
    ```
    meld <OLD_scipion>/software/em/xmipp/libraries/reconstruction/classification_blablabla.cpp ~/xmipp_bundle/src/xmipp/libraries/reconstruction/classification_blablabla.cpp
    ```
    
5.  **`software/em/xmipp/libraries/data/metadata_label.cpp`**: If you have added a new metadata label you must to included in the **xmippCore repository**. Thus, merge it
    ```
    meld <OLD_scipion>/software/em/xmipp/libraries/data/metadata_label.cpp ~/xmipp_bundle/src/xmippCore/core/metadata_label.cpp
    ```

After that, check that all works fine by running the test 
```
cd <pluginized_scipion>
./scipion test xmipp3.tests.test_protocols_conteining_file.MyTest
```
and/or
```
./scipion [project MyTest]
```

If it is correct and you are happy with your updates, you can push it by
```
cd <pluginized_scipion>
git status
git add red-file-above-1 red-file-above-2 ...
git commit -m 'some message'
git push

cd ~/xmipp_bundle
./xmipp git status    # look if some file is untracked! For instance: classification_blablabla.cpp
cd src/xmipp          # if its belong to another repo change this
git add ..../classification_blablabla.cpp
cd ~/xmipp_bundle
./xmipp git commit -am 'some message'    # this will commit all the TRACKED files in red
./xmipp push
```


### Xmipp developers hints

The main xmipp script is an static file, it can be linked to the version controlled one by
```
ln -s ~/xmipp_bundle/src/xmipp/xmipp .
```
This script has several functions, `./xmipp --help` to show it.