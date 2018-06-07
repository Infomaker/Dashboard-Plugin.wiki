# Dashboard Notifications Agent (DNA)
<img src="https://plugins-stage.s3.amazonaws.com/se-infomaker-dna-agent/icon.png" width="100">

>`Version: 1.2.0`

The DNA Plugin is an Agent to deliver all the Notifications from the Plugins to Dashboard. You communicate with the plugin using events on the namespace `Dashboard:`. There is prebuilt events to `addNotification` and `removeNotification`.

## Getting started
### Installing
#### Install Path:
- Stage: `https://plugins-stage.s3.amazonaws.com/se-infomaker-dna-agent/1-2-0`
- Prod: `https://plugins-prod.s3.amazonaws.com/se-infomaker-dna-agent/1-2-0`

![dashboard-dna-confirm-notification](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/dna-agent.gif)
		
The plugin needs to be configured in the plugin settings with an slide the switch button to Show Notifications. When installed, activated and configured its ready to use from other plugins.		
		
### Waiting for the DNA Agent		
The plugins load in different order so if you want to start talking to DNA directly the best practice is to use the `ready`method on the dispatcher.		
```js		
this.ready("se.infomaker.DNA-Agent", () => {		
    // Now the DNA Agent is loaded and ready		
})		
```		
		
## Send Notification		
To send a notification in DNA use the event name `Dashboard:addNotification`		
		
### Example		
```js		
this.send('Dashboard:addNotification', {		
	notification: {		
       message: 'Your message',		
       level: 'success',		
       uid: 503392020		
    }		
})		
```
#### Basic Notifications
![dashboard-dna-add-notification](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Dashboard.addNotification.gif)
#### Confirm Notifications
you can send a confirm notification with an event notification or with a GUI.Button

#### Confirm item: 
```js
confirm: {
	message: `My confirm message,
    buttonTexts: [CANCEL_BUTTON_TEXT, CONFIRM_BUTTON_TEXT],
	onConfirm: () => {}
	onCancel: () => {}
}
```
| Attr | Type | Default | Description |      		
| --- | --- | --- | --- |    		
| `message` | string | null | Message of the notification |
| `buttonTexts` | array | `['cancel', 'ok']` | Confirm buttons texts, first item take the cancel text and the second takes the confirm text |
| `onConfirm` | function | null | callback function will be called on confirm |
| `onCancel` | function | null | callback function will be called on cancel |

##### Confirm - Event example:
```js
this.send('Dashboard:addNotification', {
	notification: {
		uid: 'my-confirm-notification-uid',
		confirm: {
			message: `My first event confirm notification 😎`,
			onConfirm: () => console.log('Confirmed 😄'),
			onCancel: () => console.log('Canceled 🙁')
		},
		level: 'warning'
	}
})
```
##### Confirm - GUI.Button example:
```js
const myConfirmObj = {
    message: `My first button confirm notification 😎`,
    buttonTexts: ['Deny', 'Confirm'],
	onConfirm: () => console.log('Confirmed 😄'),
	onCancel: () => console.log('Canceled 🙁')
}
<GUI.Button confirm={myConfirmObj}/>
```

> with GUI.Button if the confirm object doesn't include onConfirm callback function GUI.Button will takes the onClick callback as an onConfirm callback

![dashboard-dna-confirm-notification](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/Dashboard.addNotification.Confirm.gif)

### Parameters to `Dashboard:addNotification`		
		
an object named "notification" with these props:		
		
| Attr | Type | Default | Description |      		
| --- | --- | --- | --- |    		
| `message` | string | "" | Message of the notification |        		
| `level` | string | "info" | Level of the notification. Available: success, error, warning and info |   		
| `autoDismiss ` | int | 0 | Delay in seconds for the notification go away. 0 for not auto-dismiss the notification |		
| `uid ` | int/string | null | Notification won't be display without  the uid. Notifications with same uid won't be displayed. |  		
		
### Parameters to `Dashboard:removeNotification`		
same "notification" object that you want to remove it.		
Be sure you pass the same "Notification" object with the same "uid" 		
		
### Example		
```js		
this.send('Dashboard:removeNotification', {		
	notification: {		
       message: 'Your message',		
       level: 'success',		
       uid: 503392020		
    }		
})		
```