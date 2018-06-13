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

### Develop with DNA
## [Use DNA Agent with your Plugin](https://github.com/Infomaker/Dashboard-Plugin/wiki/Develop-with-DNA)