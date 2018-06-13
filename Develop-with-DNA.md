## How to use
### Send Notification		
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