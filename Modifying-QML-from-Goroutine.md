Sometime we need to do long or recurring tasks in the background of the app. In Go, this can be easily done using `goroutine`. In this tutorial, we will create a simple digital clock. This clock works by running `goroutine` in the Go code, which sending `signal` to QML at every second :

![Simple clock with QML + Goroutine](https://raw.githubusercontent.com/RadhiFadlillah/qamel/master/examples/qml-goroutine/screencast.gif)

First create a project directory for your application. If you use Go modules, you can put it wherever you want. If you are not using Go modules yet, you need to put it in your `GOPATH`, for example in `$GOPATH/src/qml-goroutine`.

Next, create a back end as a bridge between QML and Go. To do it, create `backend.go` and write following codes :

```go
package main

import (
	"time"

	"github.com/RadhiFadlillah/qamel"
)

// BackEnd is the bridge for communicating between QML and Go
type BackEnd struct {
	qamel.QmlObject
	_ func()       `constructor:"init"`
	_ func(string) `signal:"timeChanged"`
}

func (b *BackEnd) init() {
	go func() {
		for {
			now := time.Now().Format("15:04:05")
			b.timeChanged(now)
			time.Sleep(time.Second)
		}
	}()
}
```

Next create `main.go`, then write following codes :

```go
package main

import (
	"os"

	"github.com/RadhiFadlillah/qamel"
)

func init() {
	// Register the BackEnd as QML component
	RegisterQmlBackEnd("BackEnd", 1, 0, "BackEnd")
}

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

Finally, create our QML view in `res/main.qml` :

```qml
import QtQuick 2.12
import BackEnd 1.0

Rectangle {
    color: "white"

    BackEnd {
        id: backEnd
        onTimeChanged: (time) => txt.text = time
    }

    Text {
        id: txt
        anchors.fill: parent
        font.pixelSize: 32
        font.weight: Font.Bold
        verticalAlignment: Text.AlignVCenter
        horizontalAlignment: Text.AlignHCenter
    }
}
```

At this point, your directory should look like this :

```
path/to/qml-goroutine/
├── backend.go
├── main.go
└── res/
    └── main.qml
```

Once finished, all you need to do is [build the app](https://github.com/RadhiFadlillah/qamel/wiki/Building-Application) and run it.