# Dashboard.Modal

It is super easy to create your own Dashboard modals for your plugin. Just extend the Modal class exposed on the Dashboard object.

```js
class MyModal extends Dashboard.Modal {
    render() {
        return <Dashboard.GUI.Title text="Look at my Modal, my Modal is amazing" />
    }
```

Your should not initialize the modal class by yourself. Instead pass it as the parameter to the [openModal](https://github.com/Infomaker/Dashboard-Plugin/wiki/Application#openmodal) function in your application.