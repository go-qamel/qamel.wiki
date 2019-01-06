There are three steps for building QML app with shared binding from Linux for Windows 32-bit :

- [Build shared Qt for Windows using MXE.](#build-shared-qt-for-windows-using-mxe)
- [Set up new profile.](#set-up-new-profile)
- [Build the app.](#build-the-app)

Build shared Qt for Windows using MXE
---

[MXE](https://mxe.cc/) (M cross environment) is a Makefile that compiles a cross compiler and cross compiles many free libraries such as SDL and Qt.

1. Download the latest version of MXE and save it to your preferred directory. In this tutorial, I'll save it to `/home/radhi/MXE` :

    ```
    git clone https://github.com/mxe/mxe.git /home/radhi/MXE
    ```


2. From terminal, enter the MXE directory :

    ```
    cd /home/radhi/MXE
    ```

3. Inside the MXE directory, build shared Qt for Windows 32-bit. It might take a long time, depending on your system. Fortunately, `qamel` only uses some Qt modules, i.e. module `qml`, `quick`, `widgets` and `svg`, so we don't have to build all Qt modules :

    ```
    make MXE_TARGETS="i686-w64-mingw32.shared" qtbase qtsvg qtquickcontrols qtquickcontrols2
    ```

4. Once build process finished, add `<MXE dir>/usr/bin` to your `$PATH`. This can be done by adding your `.profile` file with following line :

    ```
    export PATH=<MXE dir>/usr/bin:$PATH
    ```

5. Now shared Qt5 for Windows 32-bit has been installed and ready to use.

Set up new profile
---

Once Qt installed, we need to create a new profile for `qamel`. In this tutorial, we will create a profile named `win_32_shared` by running :

```
qamel profile setup win_32_shared
```

The command above will ask you to submit the information about your OS, build mode, and path to the Qt that you've installed before. Once finished, it should look like this :

```
Thanks for using qamel, QML's binding for Go.

Please specify the target OS for this profile. Possible values are "windows", "linux" and "darwin". 
Keep it empty to use your system OS.

Target OS (default linux) : windows

Please specify the target architecture for this profile. Possible values are "386" and "amd64".
Keep it empty to use your system architecture.

Target arch (default amd64) : 386

Please specify whether this profile used to build static or shared app.

Use static mode (y/n, default n) : y

Please specify the *full path* to your Qt's tools directory.
This might be different depending on your platform or your target. For example, in Linux with Qt 5.11.1, the tools are located in $HOME/Qt5.11.1/5.11.1/gcc_64/bin/

Qt tools dir : /home/radhi/MXE/usr/i686-w64-mingw32.shared/qt5/bin/
qmake        : found
moc          : found
rcc          : found

Please specify the *full path* to your C and C++ compiler.
Keep it empty to use the default compiler on your system.

C compiler (default gcc)   : /home/radhi/MXE/usr/bin/i686-w64-mingw32.shared-gcc
C++ compiler (default g++) : /home/radhi/MXE/usr/bin/i686-w64-mingw32.shared-g++

Generating some code for binding...done
Saving profile win_32_shared...done

Setup finished.
Now you can get started on your own QML app.
```

Build the app
---

Once shared Qt installed and the profile created, the last thing to do is to build our `qamel` app using the shared Qt. To do that, run `qamel build` using profile that we've created before :

```
qamel build -p win_32_shared
```
