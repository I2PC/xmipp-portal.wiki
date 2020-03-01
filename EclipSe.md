

# Eclipse IDE and CDT Project

The CDT (C/C++ Development Tools) Project provides a fully functional C and C++ Integrated Development Environment (IDE) for the Eclipse platform. The features include: support for project creation and managed build, standard make build, source navigation, various source knowledge tools, such as type hierarchy, call graph, include browser, macro definition browser, code editor with syntax highlighting, folding and hyperlink navigation, source code refactoring and code generation.


## How to install

The Eclipse installation process has four main steps:    1 Install the Java runtime environment (JRE 5.0 recommended)    1 Install the Eclipse software (It does not includes JRE).    1 Launch Eclipse.    1 Install a set of plugins for extend functionality. If you have the Java software installed, you only need to download the Eclipse package from [http://www.eclipse.org/downloads/](http://www.eclipse.org/downloads/) be sure of select __Eclipse IDE for C/C++ Developers__ and for the platform you want( ej: Windows, Linux, 32 or 64 bits).

After that, you only need to untar the package and launch Eclipse. Is also useful add a shortcut to the Desktop or Panel for launching.
### Installing plugins

The process of installing plugins has become simpler in Eclipse 3.5(named Galileo). There is an installation dialog under __Help__ -&gt; __Install New Software__

There are some Software Sites installed from Galileo by default. You can add your own for installing new plugins, test the connection, disable Sites and using Export&hellip; / Import&hellip; its easy to share sets of Software Sites between diffferent installations or with others.

After the new site is added some Features will appear and can be checked for install. There are some Options you can check to get only the latest versions, hide already installed software and so on.

If you don&rsquo;t find what you&rsquo;re looking for, try to uncheck __Group items by category__, not all available Plug-ins are categorized. There are some useful tips [here](http://eclipse.dzone.com/articles/ten-tips-installing-plugins) on installing plugins in Eclipse Galileo.
## Integration with other tools.

<!-- - - - + + + Subversion

The two more used Eclipse plugins for SVN are __Subversive__(recommended) from: [http://download.eclipse.org/technology/subversive/0.7/update-site/](http://download.eclipse.org/technology/subversive/0.7/update-site/) and __Subclipse__ which can be installed from: [http://subclipse.tigris.org/update_1.6.x](http://subclipse.tigris.org/update_1.6.x)

After installed, a new project can be created by checking out from an SVN repository, you can go __File__ -> __New__ -> __Project__ -> __Project from Repository__.

A Subversion Perpective became available for manage SVN repository locations. Also common tasks like Update, Commit can be done on Files or the whole Project by right-clicking -> __Team__ -> Commit/Update

It also posible compare a file with other files or with other version of the file in a previous revision. -->
### Git

With most of Eclipse distributions, a git client will be built-in but, otherwise, you can also install it using eclipse interface. The most used plugin that give git functionalities to eclipse is called __EGit__ (which can be installed from the eclipse marketplace, using the eclipse interface - menu "help" - or downloaded from [here](http://www.jgit.org/updates)).

After downloading EGit, or not, depending on the eclipse distribution you have, it will be necessary to create a project with the xmipp git repository. To do so, use git bash utility (you can download it from: http://git-scm.com/download). Once you have Xmipp repository properly cloned into your computer as explained [here](http://xmipp.cnb.csic.es/twiki/bin/view/Xmipp/HowToInstall) you can import the local repository into your eclipse project using the eclipse graphical interface. For that purpose, create an empty C++ project and then, click on __File__ -&gt; __Import__, then click to show the GIT submenu and select the __Projects from Git__ option. Click on __Next__ and select __Local__. Again, click on __Next__ and after that, on __Add__ to introduce the path where your xmipp repository has been cloned using the git bash utility (remember to select the .git folder, and not the parent folder).

Once everything explained above has been done, you will be able to work directly with Xmipp code and manage git repository using eclipse menus.

If you have already created the project right click on the project name, choose "Team->Share project->Git" and then choose the .git directory that is inside the Xmipp root directory.
### Gdb - Debugging a program

Before debugging Xmipp, it is needed to set the compilation of the software to debugging mode. This can be done by changing the flag __Debug__ from False (default) to True in the corresponding __xmipp.conf__ file. It is importante to note that, depending on the location of the source file to be debugged, a different __xmipp.conf__ file should be modified (e.g. if we want to debug the source files from XmippCore, it will be enough to change the configuration file of XmippCore and recompile).

Once Xmipp debugging mode is ready, it will be needed to setup the debugger in our corresponding IDE. In the case of Eclipse, the first step is to set up a new run configuration. To do so, the following steps can be followed:

1. In C/C++ Projects view, select a project.
2. Click __Run__ -&gt; __Debug Configurations__.
3. In the __Debug Configurations__ window, click __New__ to create a configuration profile.
4. In the __Name__ box, type a descriptive name for the debug configuration (i.e. "Xmipp Debug").
5. In the __Project__ box, type the name of the project containing the application you want to debug or select it clicking on __Browse__ button.
6. In the __C/C++ Application__ box, type the name of the executable that you want to run, or browse to select it (the executables are usually located in the folder bin inside build folder).
7. In __Arguments__ tab, specify the execution arguments your application uses and the working directory for a run configuration.
8. In __Debugger__ tab, select the __gdb debugger__ (gdb/mi also works).
9. Make sure that __Standard Create Process Launcher__ is selected as preferred launcher. At the bottom of the __Debug Configurations__ window.
10. Click __Apply__ to save the configuration

To use a debug configuration:

1. Click __Run__ -&gt; __Debug__.
2. In the Debug dialog box, select a debug configuration from the Configurations list.
3. Click __Debug__. You can reuse a previously created debug launch configuration to debug your program.

The debug perspective is opened and the application window opens on top. The C/C++ editor window is repositioned in the perspective.

It is also possible to configure other popular IDEs and code editors to work with Xmipp. The following links show the steps to be followed for other popular choices like [CLion](https://github.com/I2PC/xmipp-portal/wiki/CLion/) and [VSCode](https://github.com/I2PC/xmipp-portal/wiki/VSCode/).

### AStyle

 [Artistic Style](http://astyle.sourceforge.net/) is a source code indenter, formatter, and beautifier for the C, C++, C# and Java programming languages. The plugin for Eclipse could be installed from here: [http://astyleclipse.sourceforge.net/update](http://astyleclipse.sourceforge.net/update) (go to Eclipse-&gt;Help-&gt;Install new software). Quick start: In Preference choose Astyle Plugin in C++ Code Formatter, then right click in editor and choose Format to use. see screenshots for what the preference page looks like

Window-&gt;Preferences-&gt;astyle-&gt;Enable astyle option file -&gt; Choose xmipp/astyle.conf Window-&gt;Preferences-&gt;C/C++-&gt;Code Style-&gt;Code Formatter-&gt;Astyle Plugin
### ShellEd

 [ShellEd](http://sourceforge.net/projects/shelled/) A shell script editor for eclipse. Go to __install new software__, then __Add...__ and from __Archive...__ button select the downloaded zip file.
### Adding templates to the editor

windows-&gt;preference-&gt;C/C++-&gt;Editor-&gt;Templates and then import xmipp/external/eclipse_templates/xmippEditorTemplates.xml windows-&gt;preference-&gt;C/C++-&gt;Code Style-&gt; Code Templates and then import xmipp/external/eclipse_templates/xmippCodeTemplates.xml
### Python

General introduction for python and eclipse. [http://www.vogella.de/articles/Python/article](http://www.vogella.de/articles/Python/article)

There is a useful plugin for eclipse developmente, [[PyDev]], wich can be installed from [http://pydev.org/updates/](http://pydev.org/updates/)

* How to add mi python code to a PYTHONPATH?: project -&gt; properties -&gt; pydevPYTHONPATH


### Xmipp documentation

It is also possible to include the Xmipp documentation generated by doxygen into the Help Contents in Eclipse. Once the documentation is generated, a link to the folder __XMIPP_HOME/documentation/html__ must be done in the Eclipse plugins folder with the name __com.csic.xmipp__. After that, restart Eclipse and then the documentation can be found in __Help-&gt;Help Contents__.
## Xmipp Development

To start developing Xmipp with Eclipse we need to create an Eclipse project with the Xmipp source. If we already have a working copy we can import files into a new project or having the eGit plugin we can create the project just checking out directly from the Xmipp's repository.
### Creating project from Git working copy

If we have a working copy of Xmipp project in development from Git, we should import it and stablish as C++ project.

Go to __File__ -&gt; __Import__, in __Git__ section select __Projects from Git__. Now, as we have already cloned git repository, we have to select __Local__, then __Add__ and browse to Xmipp folder and click on __Ok__. Now select the repositoty placed in xmipp folder/.git, and finally select that repository in the __Select a Git repository__ window.

Next step is __Select a wizard to use for importing projects__ window, where we select __Use the New Project wizard__ and click on __Finish__. Now select C++ Project and click on __Next__. Type a name for the project, unmark __Use default location__ and select the folder you placed xmipp. In __Project type__ select __Empty Project__ and click on __Finish__.
### Creating project from Git repository

In this case the process is the same as above, but you have to select __URi__ instead of __Local__, being all this process equivalent to download from [[HowToInstall#Latest_version_from_Git_reposito]]. You have to use the URi link according to your permission as seen on [[HowToInstall#Latest_version_from_Git_reposito]], for example type directly __[http://git.code.sf.net/p/newxmipp/code](http://git.code.sf.net/p/newxmipp/code)__ in the URi field. The different fields should be fulfilled automatically. Click on __Next__. In __Branch Selection__ window mark the branches you want to download: at this moment there's a tag called __3.0-beta__ that is the most stable state of the code, while __master__ branch is for developers with latest features. Click on __Next__. Type the folder where the xmipp code is going to be downloaded, choose the initial branch in case you marked more than one and click on __Next__. After that, code is being downloaded and it may take a while. The next step is the second step described in above section.

<!--  THIS SECTION IS HIDE!!!!!
### Installing the Xmipp Scons Builder plugin

We have develop a simple but useful plugin for building the Xmipp project with Scons. It adds an Scons console and parse the output, generating links to the error file and line number. It also added some other Scons functionalities(building only some programs, clean, rebuild, configure) in a toolbar menu.

To install the plugin simply [download the jar](https://sourceforge.net/projects/eclismipp/files/XmippSconsBuilder_2.0.0.201008051255.jar/download) file or get it from xmipp/external/eclipse_templates, and copy to your Eclipse __dropins__ folder. After that restart Eclipse and you should have the plugin installed. You should have a new Scons menu in you toolbar like this:

<img src="/twiki/pub/Xmipp/EclipSe/sconsBuilder2.jpeg"/>

Then, right-click on the Xmipp project in Eclipse project explorer and select __Add/Remove Scons Nature__ to activate the builder for Xmipp. Now if you check in your project's builder you will see the new Scons Builder. If you were using the External tool scons builder you should deselect it.

<img src="/twiki/pub/Xmipp/EclipSe/sconsBuilder1.jpeg"/>

You will also have available a Preference Page for Scons, were you can select where is your __scons.compile__ script and other parameters.

<img src="/twiki/pub/Xmipp/EclipSe/sconsBuilder3.jpeg"/>

And the compiling command will be available to bind with some keys combinations.

<img src="/twiki/pub/Xmipp/EclipSe/sconsBuilder4.jpeg"/>
### Compiling with ./scons.compile(DEPRECATED)

To run ./scons.compile we need to add an external tool. __Run__ -> __External Tools__ -> __External Tools Configurations__. Then we need to add a new external tool as shown below:<img src="/twiki/pub/Xmipp/EclipSe/ExternalToolConfigurations.jpg"/>

Then we need to uncheck __Build before launch__ in the __Build__ tab since we will use this external tool as a builder. To do this go to __Project__ -> __Properties__ -> __Builders__ and click on the __Import__ button and import our created external tool (I named __Scons__). We must uncheck other C/C++ builder and use our Scons builder, should look like this:

<img src="/twiki/pub/Xmipp/EclipSe/Builders.jpg"/>

After that we will be able to build by __Ctr + B__ (Build all) or by running the __Scons__ external tool.

-->
## Bugs and fixes
### GTK 2.18 Problem

In version GTK 2.18, client side windows are introduced which brings nicer redrawing and resizing, but some applications &ndash; like Eclipse &ndash; assume that they can just operate on the X windows corresponding to their GDK windows without ever telling GDK, which causes some widgets to exhibit weird behaviour.

Fortunately, the GTK+ people provide a switch to turn off the client side windows. So to work around the bug with Eclipse pre-3.6, just make sure you set environment variable GDK_NATIVE_WINDOWS=1.

export GDK_NATIVE_WINDOWS=1
### Problem with search boxes

When running Eclipse under KDE 4.3 with the [[QtCurve]] GTK style ( which seems to be the default - even if not initially shown ) Eclipse text boxes with history ( e.g. fields in Find/Replace editor dialog, some of the fields in the search dialog, workspace location in the Workspace launcher ) are greyed out and do not accept input.

If the fields previously had any input - i.e. history is populated - then typing is possible. This does not happen when running under Gnome.

To fix: update the qtcurve related packages.
### LD_LIBRARY_PATH in Ubuntu 9.04 or higher

Programs directly launched from the graphical interface, as eclipse even if it is launched from a shell, take the value of LD_LIBRARY_PATH declared as environmental variable when it is set in $HOME/.profile, /etc/profile, or /etc/environment files. Since Ubuntu 9.04 it is not possible [anymore](https://help.ubuntu.com/community/EnvironmentVariables). As __root__, you must create the configuration file __xmipp.conf__ in __/etc/ld.so.conf.d/__ with the library path in a line (i.e., "/home/user/xmipp/lib"). Then, update the cache by typing __sudo ldconfig -v__.
## Macros

Just copy practiallymacro to your plug-in directory * [[/PracticallyMacro_0.3.3.jar]]: [[PracticallyMacro]] _0.3.3.jar

-- [[Main.JoaquinOton]] - 13 Jan 2011


