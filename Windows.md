If you use a Windows computer, you will need to follow some additional steps to make use of the command line tools. For this case, it is highly recommended that you use Visual Studio Code as your main editor.

Windows Subsystem for Linux
---------------------------

The Windows Subsystem for Linux allows you to run a full Linux distribution on your Windows computer and thereby access the UNIX command tools we use in our projects.

1. Install [Windows Subsystem for Linux (WSL)](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
1. Install Ubuntu (instructions in previous link)
1. Install [Git on Ubuntu](https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-git)
1. Install [Anaconda on Ubuntu](https://gist.github.com/kauffmanes/5e74916617f9993bc3479f401dfec7da). Note during the setup of Anaconda, you will be asked if you want to install the Windows Visual Studio Code text editor. Do not install this on Ubuntu. 
1. Install [Windows Visual Studio Code text editor on Windows](https://code.visualstudio.com/docs/?dv=win). When you boot up it should ask you if you want to install the Windows Studio Code Remote-WSL extension (if not you can do it directly [here](https://code.visualstudio.com/docs/remote/wsl)). This extension allows you to run Windows Visual Studio on Windows, but your code will run on Linux.

WSL file system
---------------
You need to clone Git repository into the Linux subdirectory. The WSL file system is different than the windows one (even though both are on your computer). Its fastest to have all of the code directly in the Linux subsystem. This is easiest to do if you install the [Git Extension pack on Windows Visual Studio Code](https://code.visualstudio.com/docs/editor/versioncontrol).

Software
--------
The software we use to execute our code (e.g., Stata) must also be installed on Linux. Follow the instructions in [Set-Up](https://github.com/johanneswieland/RA-Manual/wiki/Set-Up). In particular, make sure that the software is added to the Linux `PATH`.