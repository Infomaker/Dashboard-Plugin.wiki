## Get a reference to the GUI object
The Dashboard object exposes a GUI class. You can access it like this:

```
const GUI = Dashboard.components().GUI
```

## Available GUI components

### Button
```
<GUI.Button text="My button" onClick={() => {}} />
```

### Title
```
<GUI.Title text="My h1 title" />
```

### Heading
```
<GUI.Heading level="3" text="My h3 title" />
```

Specify what kind of heading you want by declaring level property 2-6 (h2-h6).

### Icon
```
<GUI.Icon iconClass="star" onClick={() => {}} text="My icon text" />
```

Dashboard leverage the awesome font set Dripicons by [Amit Jakhu](http://www.amitjakhu.com/). View all available icons [here](http://demo.amitjakhu.com/dripicons/).

### Input
```
<GUI.Input placeholder="My input placeholder text" onChange={() => {}} />
```

### List
```
GUI.List({
    items: [] // Array of list items
})
```

### ListItem
```
GUI.ListItem({
    headline: "My headline",
    leading: "My Leadin",
    image: "my-image.png
})
```

### Full List example
```
const listItems = [{
    headline: "Headline 1",
    leadin: "Leading 2,
    image: "my-image.png"
}, {
    headline: "Headline 2",
    leadin: "Leading 3,
    image: "my-image.png"
}]

const myList = GUI.List({
    items: listItems.map(item => GUI.ListItem(item))
})
```