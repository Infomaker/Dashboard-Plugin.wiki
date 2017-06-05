# DEPRECATED: Use [LCC Agent](https://github.com/Infomaker/Dashboard-Plugin/wiki/LCC-Agent) instead

# Live Content API Agent Plugin

The LCA Agent Plugin is a easy way to listen to LCA and get push notifications via websockets.

## Getting started

### Installing
Install Path
`https://plugins-prod.s3.amazonaws.com/se-infomaker-lcaagent`

The plugin needs to be configured in the plugin settings with an endpoint. The protocol and port should be included in the endpoint. When installed, activated and configured its ready to use from other plugins.

### Waiting for the LCA Agent
The plugins load in different order so if you want to start talking to LCA directly the best practice is to use the `ready`method on the dispatcher.
```js
this.ready("se.infomaker.LCAAgent", () => {
    // Now the LCA Agent is loaded and ready
})
```

## Listening
To listen to LCA use the event name `lca:listen` and send the payload data via the event.

### Example
```js
this.send('lca:listen', {
	accessConf: {
		contentProvider: {
			id: 'yourContentProvider',
		},
		auth: {}
	},
	contenttype: "Document",
	query: {
		q: 'contenttype:Document AND Type:x-im/article',
		contenttype : ['Document'],
		property: ["uuid", "Headline", "Teaser", "Text", "Authors", "Published"],
		start : 0,
		limit : 25,
		'sort.indexfield' : ["updated"],
		'sort.updated.ascending' : false
	}
})
```

## Updates
When LCA sends an update is uses the event name `lca:update`.

### Example
```js
this.on('lca:update', userData => {
	console.log("LCA update", userData.data)
})
```

## Connection status
When the LCA Agent connects and disconnects it sends an event with the event name `lca:status` and a boolean `status` on the userData.

### Example
```js
this.on('lca:status', userData => {
	// userData.status
})
```