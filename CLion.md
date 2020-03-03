# CLion

CLion is an C++ oriented IDE created by JetBrains that offer most of the capabilities included in other popular IDEs develped by the company like Pycharm.

## How to install

CLion can be downloaded from the webpage of [JetBrains](https://www.jetbrains.com/es-es/clion/download/#section=linux) (CLion is not a free software. The user needs a valid license to access the IDE). After following the instructions of the wizard, CLion should be appropiately installed in your machine. 

### Git

CLion supports Git integration by default, so it is not needed to add any extra configuration to the IDE.

### Debugging a program

Although CLion mainly supports projects structured around a `CMake` file, it is also possible to configure it to build and debug other custom softwares.

In the case of Xmipp, it will be needed to add several configurations to specify CLion how to handle the software.

The first step is to specify to CLion where is the file used by Xmipp to build its binaries. The following image summarizes how to set up this configuration.

![Screenshot from 2020-03-03 13-14-02](https://user-images.githubusercontent.com/40200657/75775034-754df980-5d51-11ea-87ed-6bd85aa8358d.png)

Once the tool needed to compile Xmipp inside CLion is configured, it will be needed to create a new run configuration to debug the executable of interest. The following image shows an example on how to set up the run configuration for Xmipp.