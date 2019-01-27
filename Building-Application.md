In `qamel`, you can easily [build](https://github.com/RadhiFadlillah/qamel/wiki/CLI-Usage#build-command) your app by running `qamel build` inside your project's root directory. However, to deploy your application to another operating system, there might be additional steps that you have to take, depending on your OS and the target OS.

In theory, `qamel` supports Linux, MacOS and Windows. Unfortunately, since I don't have MacOS machine, I haven't test it there. However, at its root, the build process in `qamel` only consists of three steps :

- Getting and installing the suitable Qt version.
- Setting up the profile for `qamel` build.
- Build the app using `qamel build -p <profileName>`.

| To ↓ From →           | Linux                                             | Windows                                             | MacOS |
|:---------------------:|:-------------------------------------------------:|:---------------------------------------------------:|:-----:|
| Linux                 | [[✔\|Build from Linux to Linux]]                 |                                                     |       |
| Linux Static          | [[✔\|Build from Linux to Linux Static]]          |                                                     |       |
| Windows 32-bit        | [[✔\|Build from Linux to Windows 32 bit]]        | [[✔\|Build from Windows to Windows 32 bit]]        |       |
| Windows 32-bit Static | [[✔\|Build from Linux to Windows 32 bit Static]] | [[✔\|Build from Windows to Windows 32 bit Static]] |       |
| Windows 64-bit        | [[✔\|Build from Linux to Windows 64 bit]]        | [[✔\|Build from Windows to Windows 64 bit]]        |       |
| Windows 64-bit Static | [[✔\|Build from Linux to Windows 64 bit Static]] | [[✔\|Build from Windows to Windows 64 bit Static]] |       |
| MacOS                 |                                                   |                                                     |       |
