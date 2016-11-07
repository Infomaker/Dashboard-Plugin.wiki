# Dashboard.Agent

The Agent class is not a React Component. Both of the Application and Widget class extends React. Therefore none of the [React Component Lifecycle functions](https://facebook.github.io/react/docs/react-component.html#the-component-lifecycle) is available.

### close()

```js
close() {
    // This is where you should for example close connections or clear intervals.
}
```
Function that is called before agent is unregistered. 