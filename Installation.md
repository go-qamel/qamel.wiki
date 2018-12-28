Before installing this binding, you have to [install Qt](#installing-qt) first. If Qt is already installed on your system, you can skip to [installing the binding](#installing-binding) to your system. Once the binding installed, you need to run the [setup](#setup-the-binding) for the binding.

Installing Qt
---

1. Right now, `qamel` only works with Qt that installed from the official installer, so download it from the [official website](https://www.qt.io/download/).
2. Run the installer. For this tutorial, I will install Qt on `/home/radhi/Qt5.12.0`.
3. Install g++ >= 5 and OpenGL dependencies. This might be varied depending on your operating system.

Once finished, you can start [installing this binding](#installing-binding) on your system.

Installing Binding
---

You can install this binding by running :

```
go get -u -v github.com/RadhiFadlillah/qamel/qamel
```

Setup the Binding
---

Before you can use the binding, you have to define the profile that will be used for building your QML app. To set up the default profile, run :

```
qamel profile setup
```

The command above will ask you to submit the information about your OS, build mode, and path to the Qt that you've installed before. Once finished, it should look like this :

```
Thanks for using qamel, QML's binding for Go.

Please specify the target OS for this profile. Possible values are "windows", "linux" and "darwin". 
Keep it empty to use your system OS.

Target OS (default linux) : linux

Please specify the target architecture for this profile. Possible values are "386" and "amd64".
Keep it empty to use your system architecture.

Target arch (default amd64) : amd64

Please specify whether this profile used to build static or shared app.

Use static mode (y/n, default n) : n

Please specify the *full path* to your Qt's tools directory.
This might be different depending on your platform or your target. 
For example, in Linux with Qt 5.11.1, the tools are located in $HOME/Qt5.11.1/5.11.1/gcc_64/bin/

Qt tools dir : /home/radhi/Qt5.12.0/5.12.0/gcc_64/bin/
qmake        : found
moc          : found
rcc          : found

Please specify the *full path* to your C and C++ compiler.
Keep it empty to use the default compiler on your system.

C compiler (default gcc)   : 
C++ compiler (default g++) : 

Generating some code for binding...done
Saving profile default...done

Setup finished.
Now you can get started on your own QML app.
```

To see the value of your default profile, you can run `qamel profile print` which will give you something like this :

```
Details of profile default
OS     : linux
Arch   : amd64
Static : false
Qmake  : /home/radhi/Qt5.12.0/5.12.0/gcc_64/bin/qmake
Moc    : /home/radhi/Qt5.12.0/5.12.0/gcc_64/bin/moc
Rcc    : /home/radhi/Qt5.12.0/5.12.0/gcc_64/bin/rcc
Gcc    : gcc
G++    : g++
```

Now, once the setup finished, you can get started on your own QML app. You can also check the documentation for CLI usage instructions.