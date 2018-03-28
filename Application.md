# Dashboard.Application

### seeksAttentionOnWorkspaceLeave()

Should not be called in the application constructor.

```js
this.seeksAttentionOnWorkspaceLeave()
```
Call seeksAttentionOnWorkspaceLeave to prompt the user if it really wants to change workspace.
The user can then cancel and stay in the current workspace, or choose ignore and change anyway.

seeksAttentionOnWorkspaceLeave should only be called when the application needs to prompt the user. Therefore call it and pass false when the application do not need to prompt the user anymore. *An application that always seeks attention can be seen as annoying for the user.*
```js
this.seeksAttentionOnWorkspaceLeave(false)
```

### openModal()
```js
this.openModal(YourModalClass, () => {
    // This callback is called when the modal has rendered.
    // Therefore this is a good place to start sending data to the modal.
})
```

### closeModal()
```js
this.closeModal()
```

### openApplicationInModal()
```js
const modalParams = {
    title: 'Writer Plugin',
    modalSize: Dashboard.MODALSIZE.WIDE,
    onApplicationRendered: () => this.send({
        target: 'se.infomaker.Writer',
        name: 'se.infomaker.Writer:internal:setUrl',
        userData: {
            url: 'https://writer.demo.imit.infomaker.io',
            tabs: true
        }
    }),
    callback: data => {
        if (data.err) {
            console.warn(data.message)
            console.warn(data.error)
        }
    }
}

this.openApplicationInModal('se.infomaker.Writer', modalParams)
```

**openApplicationInModal takes two params:**
the **first param** is a string for application bundle that you want to open it inside a modal.
Dashboard will go through all installed plugins and look for the bundle that has been passed and if it's matched and that plugin can be run in modal will return a success message with callback function if it's passed with the second param
> learn more about allow plugin to run inside modal: [manifest allowRunInModal](https://github.com/Infomaker/Dashboard-Plugin/wiki/The-anatomy-of-a-plugin#manifestjson)

the **second param** is an object contain modal config

| Attr | Type | Default | Description | 
| --- | --- | --- | --- | 
| `title` | string | application name | Custom modal title | 
| `modalSize` | Dashboard.MODALSIZE | NORMAL | Spicfy the modal size see [Dashboard.MODALSIZE](https://github.com/Infomaker/Dashboard-Plugin/wiki/Modal#simple-modal-without-state) | 
| `onApplicationRendered` | function | null | On application rendered callback, will be called when the application `DID MOUNT` | 
| `callback` | function | null | A callback function will be called with an info object | 

> callback object contain tow properties: `{message, err}` the message will tell if it's success to run the application inside a modal or not, and the err will tell why if it failed to run the application inside a modal