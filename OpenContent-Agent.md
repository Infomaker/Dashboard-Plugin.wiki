# OpenContent Agent Plugin

The OC Agent Plugin is a easy way to communicate with an OpenContent. You communicate with the plugin using events on the namespace `oc:`. There is prebuilt events to get `search`, `properties` and `relations`, its also possible to send raw queries to OC via oc:raw.

## Getting started

### Installing
Install Path
`https://dashboard-plugins.s3.amazonaws.com/se-infomaker-ocagent/`

The plugin needs to be configured in the plugin settings with an endpoint, username and password. The protocol and port should be included in the endpoint. When installed, activated and configured its ready to use from other plugins.

### Waiting for the OC Agent
The plugins load in different order so if you want to start talking to OC directly the best practice is to use the `ready`method on the dispatcher.
```js
this.ready("se.infomaker.OCAgent", () => {
    // Now the OC Agent is loaded and ready
})
```

## Searching
To search in OC use the event name `oc:search`

### Example
```js
this.send('oc:search', {
	query: 'min sökfråga'
})
```

### Parameters to `oc:search`
| Attr | Type | Default | Description |      
| --- | --- | --- | --- |    
| `query` | string | "" | The query to OC |  
| `start` | int | 0 | Start index |   
| `limit` | int | 20 | Number of items to retrieve |  
| `parameters` | object | null | Custom parameters to be added to the URL, key/value object |  
| `callback` | function | null | Callback on the request |  