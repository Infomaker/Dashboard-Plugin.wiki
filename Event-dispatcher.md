## Event dispatcher

Agents, Widgets and Applications are very loose coupled in a Dashboard plugin, but it is still very easy to communicate between your classes, with the Dashboard and even other plugins.

### Usage
In following examples our plugin is called "plugin", this should be replaced with your own plugin name.


#### Send event (Simple)
We will start in your agent class. Let's say that you want to send an event to your application based on if your api is up and running. We would then write the following code:

```js
this.send("pluginName:eventName", {status: true})
```

#### Send event (Advance)
As default all events are broadcasted, to everyone listening to the event name. If you want to target a specific type of plugin or even an instance of an app, widget or agent you can send a extended event. For example when you want to respond to an previous event.

##### Target an plugin type (via bundle id)
```js
this.send({
	name: "pluginName:eventName", // Name of the event
	target: "se.infomaker.Example", // The bundle id of the target type
	userData: {
		status: true
	}
})
```

##### Target an app, widget or agent instance (via bundle id)
```js
this.send({
	name: "pluginName:eventName", // Name of the event
	targetUUID: "i23n4jhb4j5j23jhb42j3bh4", // The UUID of the target type (more info in **listen to events**)
	userData: {
		status: true
	}
})
```

We call the dispatch send function exposed on this. We define the full event name, best practice here is to use your plugin name, followed by : and then what type of event.

An object is also passed to the send function containing the api status, we set it to true in this case.


#### Listen to events
To listen to this event inside your application class simply write  

```js
this.on("plugin:apiStatus", userData => {
    console.log("Api is up and running", userData.status)
})
```

What is happening here is that we subscribe to the "plugin:apiStatus" event. And we then asynchronously recieve the data in the userData object.

#### Unregister dispatcher
When a component is unmounted from the DOM it is neccessary to unregister the dispatcher, otherwise callbacks can be called when your component is not mounted and this can cause your plugin to try to modify unmounted node elements. In other words, hell breaks loose.

But cheer up, this is taken care of the Dashboard 🎉 .  
 
The dispatch off function is under the hood called in the componentWillUnmount function of your Application class.  

❗️ **If your override componentWillUnmount, you have to call this.off() by yourself.**