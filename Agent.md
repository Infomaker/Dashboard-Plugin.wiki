# Dashboard.Agent

The Agent class is not a React Component. Both of the Application and Widget class extends React. Therefore none of the [React Component Lifecycle functions](https://facebook.github.io/react/docs/react-component.html#the-component-lifecycle) is available.

### What do I use it for
The Agent class is where you handle all the communication with backends and other data logic. It's like the M in MV*