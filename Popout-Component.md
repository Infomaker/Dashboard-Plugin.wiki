## Popout Component

A custom Dashboard Component give you the ability to pop out your components in a new window 

#### Render Popout

```js
render() {
    return (
        ...
            {
                this.state.popout && 
                <Dashboard.Popout>
                    <MyComponent />
                </Dashboar.Popout>
            }
        ...
    )
}
```

#### Props
| prop | Type | Default | Description |      
| --- | --- | --- | --- |    
| `url` | string | Dashboard URL | specific url for poppedout window will come after Dashboard URL | 
| `options` | object | {toolbar: false, location: false, directories: false, status: true, menubar: false, scrollbars: false, resizable: true, width: 600, height: 400} | Poppedout window options see: https://developer.mozilla.org/en-US/docs/Web/API/Window/open#Window_functionality_features | 
| `title` | string | Dashboard Popout | Poppedout Window title |   
| `id` | string | null | Specific id for Poppedout Window |  
| `onClosed` | function | callback | Callback function will called when Popedout Window has been closed, return Poppedout Window id if it has been passed |  
| `key` | string | null | Specific key if you are rendering more than one Popout |  
