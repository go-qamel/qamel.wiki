In `qamel`, as explained in [getting started](https://github.com/RadhiFadlillah/qamel/wiki/Getting-Started), you can easily [build](https://github.com/RadhiFadlillah/qamel/wiki/CLI-Usage#build-command) your app by running `qamel build` inside your project's root directory. However, to deploy your application to another operating system, there might be additional steps that you have to take, depending on your OS and the target OS.

In theory, `qamel` supports Linux, MacOS and Windows. Unfortunately, since I only have Linux machine, I can only test it for building app on and from Linux. However, at its root, the build process in `qamel` only consists of three steps :

- Getting and installing the suitable Qt version.
- Setting up the profile for `qamel` build.
- Build the app using `qamel build -p <profileName>`.

From Linux
---

- [To Linux static](https://github.com/RadhiFadlillah/qamel/wiki/Build-from-Linux-to-Linux-Static).
- [To Windows 32-bit static](https://github.com/RadhiFadlillah/qamel/wiki/Build-from-Linux-to-Windows-32-bit-Static).
- [To Windows 64-bit static](https://github.com/RadhiFadlillah/qamel/wiki/Build-from-Linux-to-Windows-64-bit-Static).
