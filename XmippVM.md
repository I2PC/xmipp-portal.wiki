

# !Xmipp in Virtual Machine

To easily start developing software with Xmipp we propose you to use it in a virtual machine. We have created a virtual Linux machine with [Ubuntu](http://www.ubuntu.com/) 10.10 Maverick Meerkat, where we have installed [eclipse](http://www.eclipse.org/) as development environment, with the basic tools and some customizations for Xmipp.
## Installation

First of all, you need a virtualization software. We suggest [VirtualBox](http://www.virtualbox.org/), which has been used to generate XmippVM , but you can use any [other](http://en.wikipedia.org/wiki/Virtual_machine#List_of_virtual_machine_software).

Once installed the software, download our [XmippUbuntu](http://xmipp.cnb.csic.es/Downloads/XmippUbuntu.ova) virtualization package. Now, import the virtual machine: in Virtual Box go to __File__ -> __Import Appliance__, then choose __[[XmippUbuntu]].ova__ and click __Next__. Now you see the virtual machine parameters, which can be modified now or any time once imported. Finally, click __Finish__.
## First time run

By the first time, check the system starts correctly and you autologin as __xmippuser__. If the system asks the root password for updates, this is __xmipp__. Now, launch Eclipse and, if the virtual machine has internet access, let update xmipp to the most recent development version. Do right click onto "xmipp" project in the __Project Explorer__ (on the left) and go to __Team__ -> __Update__. If a password is required it is __xmipp__.

For more information about compiling and other stuffs, check the section [[EclipSe]].

Enjoy Xmipp!!

-- [[Main.JoaquinOton]] - 13 Jan 2011
