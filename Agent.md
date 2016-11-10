# Dashboard.Agent

The Agent class is not a Dashboard Component. Both of the Application and Widget class extends Dashboard Component. Therefore none of the [Component Lifecycle functions](https://facebook.github.io/react/docs/react-component.html#the-component-lifecycle) is available.

### close()

```js
close() {
    // This is where you should for example close connections or clear intervals.
}
```
Function that is called before agent is unregistered. 