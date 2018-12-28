As usual, we will create a simple "Hello World" app. First create a directory in `GOPATH` for your application. For example `$GOPATH/src/hello-world`. After that, create `main.go` within the directory, then write following codes :

```go
package main

import (
	"os"

	"github.com/RadhiFadlillah/qamel"
)

func main() {
	// Create application
	app := qamel.NewApplication(len(os.Args), os.Args)
	app.SetApplicationDisplayName("Qamel Example")

	// Create a QML viewer
	view := qamel.NewViewerWithSource("qrc:/res/main.qml")
	view.SetResizeMode(qamel.SizeRootObjectToView)
	view.SetHeight(300)
	view.SetWidth(400)
	view.Show()

	// Exec app
	app.Exec()
}
```

Next create `res/main.qml` within the directory then write following codes :

```qml
import QtQuick 2.12

Rectangle {
    color: "cyan"

    Text {
        anchors.fill: parent
        text: "Hello World"
        font.pixelSize: 32
        font.weight: Font.Bold
        verticalAlignment: Text.AlignVCenter
        horizontalAlignment: Text.AlignHCenter
    }
}
```

At this point, your directory should look like this :

```
$GOPATH/src/hello-world/
├── main.go
└── res/
    └── main.qml
```

Once finished, all you need to do is build it. To do that, open terminal in the project directory, then run :

```
qamel build
```

Wait a moment until the build finished. Once finished, you can run the executable file, and it should shows something like this :

![Hello world screenshot](https://raw.githubusercontent.com/RadhiFadlillah/qamel/master/example/hello-world/screenshot.png)