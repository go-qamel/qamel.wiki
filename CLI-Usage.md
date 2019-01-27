This binding comes with its CLI tools that used to manage profile and building the QML app. Before using it, make sure it has been installed on your system and added to your `PATH`.

Main Command
---

The main command can be used by running `qamel` in terminal :

```
$ qamel -h
qamel is tools and binding for creating GUI app in Go using Qt + QML

Usage:
  qamel [command]

Available Commands:
  build       Build QML app
  help        Help about any command
  profile     Manage profiles for QML's binding

Flags:
  -h, --help   help for qamel

Use "qamel [command] --help" for more information about a command.
```

Build Command
---

The build command can be used by running `qamel build`. As the name implies, it's used to build your QML app.

```
$ qamel build -h
Build QML app

Usage:
  qamel build [flags]

Flags:
      --copy-deps        copy dependencies for app with dynamic linking
  -h, --help             help for build
  -o, --output string    location for executable file
  -p, --profile string   profile that used for building app
  -t, --tags strings     space-separated list of build tags to satisfied during the build
```

Profile Command
---

This command is used to manage the profile for QML's binding, e.g. setting up a new profile, deleting or printing the available profiles. It can be accessed by running `qamel profile`.

```
$ qamel profile -h
Manage profiles for QML's binding

Usage:
  qamel profile [command]

Available Commands:
  delete      Delete an existing profile
  list        List all existing profile
  print       Print data of specified profile
  setup       Set up a new or existing profile

Flags:
  -h, --help   help for profile

Use "qamel profile [command] --help" for more information about a command.
```