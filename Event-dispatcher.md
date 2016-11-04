## Event dispatcher

Agents, Widgets and Applications are very loose coupled in a Dashboard plugin, but it is still very easy to communicate between your classes, with the Dashboard and even other plugins.

### Usage
In following examples our plugin is called "plugin", this should be replaced with your own plugin name.


#### Send event
We will start in your agent class. Let's say that you want to send an event to your application based on if your api is up and running. We would then write the following code:

```js
this.send("plugin:apiStatus", {status: true})
```

We call the dispatch send function exposed on this. We define the full event name, best practise here is to use your plugin name, followed by : and then what type of event.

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