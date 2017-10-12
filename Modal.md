# Dashboard.Modal

It is super easy to create your own Dashboard modals for your plugin. Just extend the Modal class exposed on the Dashboard object.

### Simple Modal without state
```js
class MyModal extends Dashboard.Modal {
    render() {
        return <Dashboard.GUI.Title text="Look at my Modal, my Modal is amazing" />
    }
}
```

### Advanced event Modal with state
```js

// Your Modal Class
class MyModal extends Dashboard.Modal {
    constructor() {
        super()

        this.state = {
           title: null
        }
    }
    render() {
        return <Dashboard.GUI.Title text={this.state.title} />
    }

    componentWillMount() {
        this.on('myPlugin:setModalTitle', title => this.setState({title}))
    }
}

// Your Application Class
class MyApplication extends Dashboard.Application {
    render() {
        return <Dashboard.GUI.Button text="Open modal" onClick={() => {
            this.openModal(MyModal, () => {
                // This callback is called when the modal has rendered.
                // Therefore we know that the modal is listening to "myPlugin:setModalTitle".
                this.send("myPlugin:setModalTitle", "Look at my Modal, my Modal is amazing")
            })
        }} />
    }
}

```

It is also possible to inject props (object) into an modal when you open it. This props will be added to the component native props.

### Injected props
```js
this.openModal(MyModal, injectedProps)
```

Pass the injected props as the second or third parameter. The Dashboard will figure out by itself which of the parameters is injected props or on render callback.

```js
this.openModal(MyModal, injectedProps, () => {})
```

**Good to know:** Your should not initialize the modal class by yourself. Instead pass it as the parameter to the [openModal](https://github.com/Infomaker/Dashboard-Plugin/wiki/Application#openmodal) function in your application.