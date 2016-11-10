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