# Writer UA-Tracker (UAT)
<img src="https://plugins-stage.s3.amazonaws.com/se-infomaker-dashboard-ua-tracker/v1/icon.png" width="100">

>`Version: 1.0.0`

## Description
Track opened/locked Writer Articles with UA-Tracker Agent

## Installation & Configuration
### Install
Install Path		
- Stage: `https://plugins-stage.s3.amazonaws.com/se-infomaker-dashboard-ua-tracker/v1`
- Prod: `https://plugins-prod.s3.amazonaws.com/se-infomaker-dashboard-ua-tracker/v1`

### Configure
The plugin needs to be configured in the plugin settings with streams providers.
- go to Plugins > UA-tracker Agent > settings
- add your own config inside the configEditor field

#### config example
```js 
{
    "streamProviders": {
        "test": {
            "host": "https://uatracker.dev.writer.infomaker.io",
            "customerKey": "im-demo-writer"
        }
    }
}
```
> 'host' & 'customerKey' can be found in:
https://WRITER_ENDPOINT/api/config > plugins[id: se.infomaker.uatracker].data

![dashboard-dna-confirm-notification](https://s3-eu-west-1.amazonaws.com/dashboard-graphics/uatracker.gif)

## How to use
In your plugin you need to send an event to UA-Tracker agent in with provider name to get your stream

### create a stream 
```js
this.ready('se-infomaker-dashboard-ua-tracker', () => {
    this.send('se-infomaker-dashboard-ua-tracker:get:stream', {
        provider: 'im-demo-writer'  //Same provider name that was configured in UA-Tracker config
    })
})
```

> to listen to your stream you can send a listener callback function with your create event or listen on stream events

### Callback listener functions
```js
this.send('se-infomaker-dashboard-ua-tracker:get:stream', {
    provider: 'im-demo-writer',  //Same provider name that was configured in UA-Tracker config
    onReadyStateChange: connected => this.connected = connected,    //When the stream is started this callback will be called and pass the connection status "true || false"
    onStream: uatArticle => console.log(uatArticle),    //onStream callback will be called for each Writer article is opened/closed/locked/unlocked
    onError: error => console.log(erorr),   // onError callback will be called when something wrong happened with the connection
})
```

### Event listener
```js
this.send('se-infomaker-dashboard-ua-tracker:get:stream', {
    provider: 'im-demo-writer'  //Same provider name that was configured in UA-Tracker config
})
...
this.on('se-infomaker-dashboard-ua-tracker:isReady', connected => {
    // This event will be fired everytime when UA-Tracker connected || disconnected
    this.connected = connected  //true || false
})
...
this.on('se-infomaker-dashboard-ua-tracker:on:stream', uatArticle => {
    // This event will be fired for each Writer article is opened/closed/locked/unlocked
    // Do stuff with uatArticle .... 
})
...
this.on('se-infomaker-dashboard-ua-tracker:on:error', error => {
    // This event will be fired if something went wrong with connection
    console.log(error)
})
```

#### uatArticle item
```js
{
    "uuid": "952efed7-05cb-4ba2-afd1-65dwf1158383",
    "customerKey": "im-demo-writer",
    "lockedBy": "jqZC5Ies2vq_15K0BGDS",
    "users": [
        {
            "uuid": "952efed7-05cb-4ba2-afd1-65dwf1158383",
            "timestamp": "1518422596915",
            "socketId": "jqZC5Ies2vq_15K0BGDS",
            "customerKey": "im-demo-writer",
            "name": "Hamzah Al Hariri",
            "email": "hamzah.alhariri@infomaker.se"
        }
    ]
}
```

### Send a notify event
You can send a notify event to all users who has the artcile opened in Writer.
example:
will notify users who has article opened with articleUUID property, and wil passed Dashboard username as an identifier 
```js
this.send('se-infomaker-dashboard-ua-tracker:send:notify', {
    articleUUID: "952efed7-05cb-4ba2-afd1-65dwf1158383"
})
```

### Cleanup
To delete a stream just send an event with an empty object:
```js
this.send('se-infomaker-dashboard-ua-tracker:delete:stream', {})
```


### When a stream is no longer needed, delete it. Please don't forget to send delete event

