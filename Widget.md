# Dashboard.Widget

Widgets is often used in conjunction with agents or applications in plugin. A widget is a component that is only rendered once in the Dashboard header upper right, even if you have multiple instances of the same application.

### Screenshot of an example widget 
![Screenshot of a example widget](https://s3-eu-west-1.amazonaws.com/dashboard-hello-world/widget-screenshot.png)

### Simple Widget
```
js
class MyWidget extends Dashboard.Widget {
    render() {
        return <Dashboard.GUI.WidgetButton text="My widget" onClick={() => console.log("Clicked on My widget")} />
    }
}
```

In this example we create a simple widget that renders a [WidgetButton](https://github.com/Infomaker/Dashboard-Plugin/wiki/GUI-Library#widgetbutton-wrapped). A WidgetButton returns a button that will fit nicely in the header of the Dashboard.