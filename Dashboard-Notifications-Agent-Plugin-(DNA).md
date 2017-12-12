# Dashboard-Notifications Agent Plugin (DNA)
<img src="https://plugins-stage.s3.amazonaws.com/se-infomaker-dna-agent/icon.png" width="100">

The DNA Plugin is an Agent to deliver all the Notifications from the Plugins to Dashboard. You communicate with the plugin using events on the namespace `Dashboard:`. There is prebuilt events to `addNotification` and `removeNotification`.

## Getting started

### Installing
in your dashboard go to > plugins > install plugin >
>`https://plugins-stage.s3.amazonaws.com/se-infomaker-dna-agent`

- go to DNA plugin > settings
- and then activeate show notification slider.

![dashboard-dna-agent](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/dna-agent.gif)

The plugin needs to be configured in the plugin settings with an slide the switch button to Show Notifications. When installed, activate it and configure it and then its ready to use from other plugins.


## Using DNA Agent

### Waiting for the DNA Agent
The plugins load in different order so if you want to start talking to DNA directly the best practice is to use the `ready`method on the dispatcher.
```js
this.ready("se.infomaker.DNA-Agent", () => {
    // Now the DNA Agent is loaded and ready
})
```

## Send Notification
To send a notification in DNA use the event name `Dashboard:addNotification`

### Examples
```js
<GUI.Button size='large' text='Success' primary onClick={() => this.send('Dashboard:addNotification', {
	notification: {
		message: 'My first success notification 🙃',
		level: 'success',
		uid: 'my-success-notification-id'
	}
})}/>

<GUI.Button size='large' text='Error' warning onClick={() => this.send('Dashboard:addNotification', {
	notification: {
		message: 'My first error notification 😕',
		level: 'error',
		uid: 'my-error-notification-id'
	}
})}/>

<GUI.Button size='large' text='Info' onClick={() => this.send('Dashboard:addNotification', {
	notification: {
		message: 'My first info notification 🤓',
		level: 'info',
		uid: 'my-info-notification-id'
	}
})}/>
```
> ![Dashboard:addNotification](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Dashboard.addNotification.gif)

#### Confirm Notifications
You can display a confirm notifiaction with a GUI.Button or with a Dashboard:addNotification event:
```js
<GUI.Button style={{margin: '5px auto'}} size='large' text='Button Confirm' confirm={{
	uid: 'my-button-confirm-notification-id',
	message: 'My first Button confirm notification 😎',
	onConfirm: () => console.log('Confirmed 😄'),
	onCancel: () => console.log('Canceled 😐'),
	buttonTexts: ['Deny', 'Confirm']
}}/>

<GUI.Button style={{margin: '5px auto'}} size='large' text='Event Confirm' onClick={() => this.send('Dashboard:addNotification', {
	notification: {
		message: 'My first Event confirm notification 😎',
		level: 'warning',
		uid: 'my-event-confirm-notification-id',
		confirm: {
			onConfirm: () => console.log('Confirmed 😄'),
			onCancel: () => console.log('Canceled 😐')
		}
	}
})}/>
```
> ![Dashboard:addNotification](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Dashboard.addNotification.Confirm.gif)

### Parameters to `Dashboard:addNotification`

an object named "notification" with these props:

| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `message` | string | null | Message of the notification, won't be displayed with out a message. |  
| `level` | string | "info" | Level of the notification. Available: success, error, warning and info |   
| `autoDismiss ` | int | 0 | Delay in seconds for the notification go away. 0 for not auto-dismiss the notification |
| `uid ` | int/string | null | Notification won't be display without  the uid. Notifications with same uid won't be displayed. |  
| `confirm ` | object | null | An confirm object includes onConfirm and onCancel callbak functions and buttonTexts array  |  

### Parameters to `Dashboard:removeNotification`
same "notification" object that you want to remove it.
Be sure you pass the same "Notification" object with the same "uid" 

### Example
```js
this.send('Dashboard:removeNotification', {
	notification: {
           message: 'My custom message !',
           level: 'success',
           uid: 'my-notification-id'
        }
})
```